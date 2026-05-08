---
description: "Salesforce official best practices — Admin, Developer, Architect"
applyTo: "**"
---
# Salesforce Official Best Practices
_Auto-installed by /sdd-init._

---

## 🔧 Admin

> Sources: [architect.salesforce.com/decision-guides](https://architect.salesforce.com/decision-guides), [help.salesforce.com — Flow Builder best practices](https://help.salesforce.com/s/articleView?id=sf.flow_builder_best_practices.htm), [trailhead.salesforce.com — Flow implementation best practices](https://trailhead.salesforce.com/content/learn/modules/flow-implementation-best-practices)

### Automation Selection

Choose the automation tool that matches the scenario's complexity. Escalate to the developer profile only when declarative tools are insufficient.

| Scenario characteristics | Recommended tool | Escalate when |
|--------------------------|-----------------|---------------|
| Simple field updates, no branching | Record-Triggered Flow (before-save) | Business logic exceeds 50 elements |
| Multi-object updates, approval routing | Record-Triggered Flow (after-save) + Subflows | Transactions require callouts |
| Scheduled mass operations ≤ 50k records | Scheduled Flow | Volume exceeds 50k or runtime > 5 min |
| UI-driven multi-step data collection | Screen Flow | Complex validation requiring Apex |
| Cross-platform message routing | Platform Event + Flow subscriber | Guaranteed delivery or complex routing needed |
| Complex algorithm, bulk processing | Apex (via Trigger Handler + Helper) | Always — this is the developer profile's domain |

**Escalation criteria**: if the Flow requires more than one `Loop` element, nested conditional branching deeper than three levels, or a DML operation inside a loop element, stop and raise a developer-profile task.

### Configuration Object Patterns

| Type | Use when | Avoid when |
|------|----------|------------|
| **Custom Metadata Type (`*__mdt`)** | Config must be deployable, packageable, version-controlled, or referenced in SOQL | Values change frequently at runtime without a deployment; list-type hierarchy per user/profile needed |
| **Custom Setting (Hierarchy)** | Per-user or per-profile value overrides are needed; legacy integration requires it | New greenfield development — prefer Custom Metadata Type |
| **Custom Label** | UI string localisation or environment-neutral static strings | Structured configuration data or values that drive logic branching |

Rules:
- Query Custom Metadata records in bulk, cache in a `static` map within the calling class.
- Never store endpoint URLs, API keys, or secrets in Custom Settings — use **Named Credentials** instead.
- Custom Metadata Types ship with the package; Custom Settings do NOT (data must be scripted separately after deployment).

### Permission Model

**Principle of least privilege is non-negotiable.** Grant only the access required to perform the job function.

- **Permission Sets over Profiles**: compose access by assigning multiple permission sets rather than creating profile variants. Profiles set the minimum baseline only.
- **Field-Level Security (FLS)**: every new field must have FLS explicitly set on at least one permission set. Never rely on the profile baseline to expose new fields.
- **Record-Level Access (OWD + Sharing Rules + Manual Sharing)**:
  - Set the most restrictive OWD that the business will tolerate.
  - Use Sharing Rules for rule-based record visibility; use Apex Managed Sharing only when sharing rules are insufficient.
  - Never grant `Modify All Data` or `View All Data` as a workaround for missing sharing configuration.
- **Permission Set Groups**: group related permission sets into a Permission Set Group for role-based assignment; reduces assignment sprawl.

### Change Management Discipline

Promotion sequence (MUST follow in order):

```
Developer Sandbox → [Partial/Full Sandbox] → UAT Sandbox → Production
```

- At least **two intermediate sandbox environments** before production.
- Automated validation (`sf project deploy validate`) MUST pass in the UAT sandbox before any production deployment is requested.

| Deployment method | Use when |
|-------------------|----------|
| **Source-based** (`sf project deploy start`) | All new development; version-controlled changes; CI/CD pipelines |
| **Change Set** | Emergency hotfixes in orgs without a connected source environment (legacy only; avoid for new work) |

Source-based deployment is **required** when:
- The change touches Apex classes, triggers, or LWC components.
- The change involves permission sets, custom objects, or flows that must be version-controlled.

---

## 💻 Developer

> Sources: [developer.salesforce.com — Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode), [developer.salesforce.com — Writing Apex](https://developer.salesforce.com/docs/apex/writing_apex)

### Governor Limit Reference

| Limit | Synchronous cap | Asynchronous cap | Mitigation pattern |
|-------|----------------|------------------|--------------------|
| SOQL query rows returned | 50,000 | 50,000 | Selective filters on indexed fields; `LIMIT` clause; cursor pagination |
| DML statements | 150 | 150 | Accumulate records in `List<SObject>`, flush once |
| CPU time | 10,000 ms | 60,000 ms | Move heavy computation to `Queueable`; avoid nested loops |
| Heap size | 6 MB | 12 MB | Use `Database.Stateful` sparingly; stream with `Database.QueryLocator` |
| Callouts | 100 | 100 | Batch callouts into composite requests; use Platform Events for fan-out |
| `@future` calls | 50 | — | Prefer `Queueable` (chainable); reserve `@future` for simple one-shot callouts |

### Query and Persistence Discipline

Rules:
- Target **one SOQL query per sObject type per execution context**. Combine field sets; avoid issuing the same object query twice.
- Use `WITH USER_MODE` on every SOQL statement or call `Database.query(query, AccessLevel.USER_MODE)` for dynamic SOQL.
- Use bind variables exclusively — NEVER concatenate user-controlled input into a SOQL string.

### Error Handling Contract

```apex
// GOOD — log then rethrow; never swallow
try {
    Database.insert(records, false, AccessLevel.USER_MODE);
} catch (DmlException e) {
    // Log via structured logger (e.g., custom Log__c, Platform Event, or logging framework)
    throw new AuraHandledException(e.getMessage()); // surface to caller
}

// BAD — silently swallows the failure
try {
    Database.insert(records, false, AccessLevel.USER_MODE);
} catch (Exception e) {
    System.debug(e); // the failure is invisible to operations
}
```

Rules:
- **MUST NOT** swallow exceptions silently. Every `catch` block either re-throws or logs via the project logger utility and re-throws.
- Log BEFORE rethrowing so that the original stack frame is preserved.
- Catch specific exception types (`DmlException`, `QueryException`, `CalloutException`) — avoid `catch (Exception e)` unless you need a last-resort boundary handler.
- Wrap `@AuraEnabled` method bodies in `try/catch` and throw `AuraHandledException` so LWC receives a user-readable error.

### Security Enforcement

Rules:

| Concern | Requirement |
|---------|-------------|
| **FLS / CRUD** | Enforce via `WITH USER_MODE` on every SOQL statement OR call `Security.stripInaccessible(AccessType.READABLE, records)` before returning data to callers. |
| **DML access** | Use `Database.insert/update/delete/upsert(records, false, AccessLevel.USER_MODE)` for all DML. |
| **Input sanitisation** | Validate and normalise all external input at system boundaries (REST endpoints, `@AuraEnabled` methods, Visualforce controllers) before it enters business logic. |

```apex
// GOOD — USER_MODE on query + DML, and input comes from a validated parameter
public with sharing class CaseService {
    public static List<Case> getCasesByStatus(String status) {
        if (String.isBlank(status)) throw new IllegalArgumentException('status is required');
        return [SELECT Id, Subject FROM Case WHERE Status = :status WITH USER_MODE LIMIT 200];
    }
}

// BAD — no sharing, no USER_MODE, dynamic SOQL with concatenated input
public without sharing class CaseService {
    public static List<Case> getCasesByStatus(String status) {
        return Database.query('SELECT Id FROM Case WHERE Status = \'' + status + '\''); // injection risk
    }
}
```

---

## 🏗️ Architect

> Sources: [architect.salesforce.com/well-architected](https://architect.salesforce.com/well-architected), [developer.salesforce.com — Integration Patterns Overview](https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_overview.meta/integration_patterns_overview), [architect.salesforce.com/fundamentals](https://architect.salesforce.com/fundamentals), [architect.salesforce.com/patterns](https://architect.salesforce.com/patterns)

### Integration Pattern Selection

| Pattern | Latency requirement | Volume | Reliability | Salesforce implementation |
|---------|--------------------|---------|-----------|-----------------------------|
| **Synchronous Request/Reply** | Low (< 30 s) | Low–medium (single record) | Required — caller blocks | REST/SOAP callout from Apex |
| **Asynchronous Fire-and-Forget** | Tolerant (minutes–hours) | Medium (up to 50k records) | Best-effort with retry | `Queueable` with retry logic |
| **Event-Driven Pub/Sub** | Near-real-time (seconds) | High (many subscribers) | At-least-once delivery | Platform Events; `EventBus.publish()`; subscriber Flow or Trigger |
| **Bulk / Batch Data Exchange** | Tolerant (hours) | Very high (> 50k records) | Idempotent + fault paths | `Database.Batchable` + Bulk API 2.0 |

Decision criteria:
- If the **caller cannot proceed** without the response → synchronous.
- If the operation involves **multiple external systems in sequence** → asynchronous or event-driven to decouple.
- If the data volume **exceeds 10k records** → batch/bulk; never synchronous.
- If **decoupled fan-out** to unknown or variable consumers → Platform Events.

### Well-Architected Pillars

> [architect.salesforce.com/well-architected](https://architect.salesforce.com/well-architected)

#### Trusted
- [ ] Every service entry point enforces sharing (`with sharing`) and FLS (`WITH USER_MODE` or `stripInaccessible`).
- [ ] All external endpoints use Named Credentials; no credentials stored in Apex code, Custom Settings, or environment-specific metadata.
- [ ] Least-privilege permission sets are attached; no `Modify All Data` granted unless architecture review approves.

#### Easy
- [ ] Automation is the simplest tool that solves the problem (Flow before Apex, declarative before custom); complexity is justified in an ADR.
- [ ] Every public API method has a descriptive name, typed parameters, and a single responsibility.
- [ ] Error messages surfaced to end users are actionable; stack traces are logged, not exposed.

#### Adaptable
- [ ] Configuration values (thresholds, type codes, endpoint paths) are stored in Custom Metadata Types, not hardcoded in Apex.
- [ ] Inter-system contracts use versioned API endpoints or Platform Event schema versioning; breaking changes require a deprecation plan.
- [ ] Batch scope size, retry counts, and scheduling cadence are configurable via Custom Metadata — no magic numbers in code.

### Anti-Pattern Catalogue

| Anti-pattern | Consequence |
|-------------|-------------|
| **Point-to-point integration spaghetti** | Every system knows about every other system; adding a new consumer requires modifying all producers, making the estate unmaintainable and brittle. |
| **Monolithic automation** | A single Flow or Apex class owns all logic for an object, growing to hundreds of elements; it cannot be unit-tested, parallelised, or handed to different teams without merge conflicts. |
| **Schema overloading** | Repurposing an existing field or object to hold semantically unrelated data to avoid a schema change; produces data inconsistency, breaks FLS assumptions, and makes queries non-selective. |
| **Hardcoded identifiers** | Embedding record IDs, user IDs, or environment-specific values directly in Apex or Flow; the org fails silently after a sandbox refresh or deployment to a new environment. |
| **Shared mutable static state** | Using `static` variables as cross-transaction caches or cross-execution flags; state is unpredictable in async contexts and causes intermittent, hard-to-reproduce failures. |
| **`without sharing` by default** | Disabling record-level security broadly to avoid sharing configuration work; exposes all records to all users and violates the principle of least privilege across the entire org. |
| **DML in trigger context without bulkification** | Performing per-record DML inside a trigger loop; hits DML governor limits at 150 records and causes transactional rollbacks in bulk data loads. |

### Architecture Decision Record (ADR) Template

When a decision has significant structural impact, record it in `docs/decisions/ADR-{number}-{slug}.md`:

```markdown
## ADR-{number} — {Short title}

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-{n}

### Context
_What situation or constraint forced this decision?_

### Decision
_What was decided and why? State the chosen option clearly._

### Consequences
_What becomes easier, harder, or newly possible as a result of this decision?_

### Alternatives Considered
| Option | Reason rejected |
|--------|----------------|
| {alt 1} | {reason} |
| {alt 2} | {reason} |
```

### Diagram Standards

All solution diagrams MUST conform to the Salesforce Diagram Framework:
> [architect.salesforce.com/diagrams](https://architect.salesforce.com/diagrams)

- Use the canonical Salesforce icon set (available at the diagram standards URL above).
- Separate concerns across diagram types: **Context** (C4 Level 1), **Container** (C4 Level 2), **Sequence** (interactions), **Data** (object model).
- Every diagram must include a title, author, date, and version number.
- Store diagram source files (`.drawio`, `.svg`, or equivalent) under `docs/diagrams/` in version control.

---

## Never

Across all roles and layers — these rules have no exceptions:

- **Never store secrets** (API keys, passwords, tokens, client secrets) in Apex code, Custom Settings, Custom Labels, or source-controlled metadata. Use Named Credentials and org-managed secrets.
- **Never deploy untested code to production.** Every Apex class must have ≥ 75 % coverage (project standard: ≥ 80 %). Every LWC component ships with a Jest test suite.
- **Never concatenate user input into SOQL strings.** Use bind variables unconditionally.
- **Never hardcode record IDs, user IDs, or org-specific identifiers** in Apex or Flow. Use Custom Metadata, Custom Labels, or dynamic lookup.
