# System blueprint

[Project home](../README.md) · [Operations](operations.md) · [Workspaces](experience.md) · [Roadmap](roadmap.md)

**Design draft 0.1** · These are proposed boundaries and defaults. The repository currently contains design material.

## 1. Start with the service relationship

A service provider needs to know **who asked, what is covered, what changed, who allowed it, and what is still owed**. The customer, the machine, and the person doing the work each have a history of their own. A work item connects them for the duration of a request.

- A **workspace** is the operator's private administrative boundary. A solo operator starts with one workspace and an internal account for their own equipment and projects.
- An **account** is an internal team or a customer organization served by that workspace. It owns sites, service agreements, contacts, and assets. Customer access is restricted to explicitly shared records within that account.
- A **person** can be a contact, employee, or contractor. A login is a separate identity. Memberships, assignments, and expiring grants explain what that identity can do for each account.
- A **work item** is a request, incident, scheduled task, change, project issue, or visit. One item can involve multiple people and assets. Related items keep their own owner, permissions, and resolution.
- A **plan** describes specific work. A **run** records an attempt. **Evidence** records an observation. A completed run can still leave a customer request unresolved.

For example, one provider can serve two studios that both have a laptop named “Front Desk.” Store two device identities under two accounts. A hostname helps someone search. It never decides which laptop receives a change.

## 2. Connect the product through records

| Area | Records it owns | Connection to the rest of the business |
| --- | --- | --- |
| Customer relationships | Account, contact, site, opportunity, quote, agreement, coverage window | A won quote becomes a service agreement and onboarding work. The agreement supplies response targets, rates, included services, and approval thresholds. |
| Service desk | Intake, ticket, assignment, conversation, visit, escalation | Email, portal, phone notes, monitoring, and scheduled maintenance enter the same queue. One request can produce several linked changes. |
| Equipment and services | Asset, device enrollment, assigned user, component, software, warranty, service dependency | An asset exists before installation and survives a reinstall. Printers, network equipment, cloud resources, and subscriptions can have records without an agent. |
| Monitoring | Check definition, observation, alert, maintenance window, incident | A repeated failure updates one incident. Recovery adds evidence. The service owner decides which incidents require customer notice. |
| Operations | Capability, plan revision, policy decision, consent, approval, run, verification | Every change can be traced to a request or a scheduled policy and its affected assets. |
| Knowledge | Fact, source, revision, procedure, customer publication | Verified facts feed the next call. An editor promotes a suggested fix into a reusable procedure. |
| Workforce | Engagement, skill, shift, availability, assignment, time entry, expense | Dispatch matches availability, location, skills, and customer access. Contractors see assigned work for the duration of an engagement. |
| Finance | Rate version, allowance, charge, invoice, adjustment, payment, payout record | Approved time and materials consume allowances or become draft charges. Worker cost and customer price have separate visibility. |
| Engineering | Project, repository link, issue, change, build, artifact, environment, deployment | An incident can point to the exact release that introduced it and the build that fixed it. |

Keep these as modules in **one server and one transactional database** initially. Each module owns its writes. Other modules call its operations or consume published events. Split out a process for a privilege boundary or measured workload. A new business feature by itself doesn't require a new service.

### Relationships to preserve

```mermaid
flowchart LR
    Account --> Site --> Asset
    Account --> Agreement
    Account --> Ticket
    Asset --> Enrollment
    Ticket --> Plan --> Run --> Evidence
    Ticket --> Assignment --> Time
    Time --> Charge
    Agreement --> Charge --> Invoice
    Evidence --> Fact --> Wiki
    Ticket --> Issue --> Build --> Deployment
```

The arrows trace useful lookups. Use link tables for many-to-many relationships, including work item to asset, work item to person, and evidence to fact. Each link must stay within its authorized scope. A shared provider runbook can be referenced through an explicit publication, without exposing its source account.

## 3. Design the API before the screens

```mermaid
flowchart TB
    People["Web, native and CLI clients"] --> API["Central API and policy checks"]
    AI["AI assistant with delegated access"] --> API
    Integrations["Verified provider events"] --> API
    API --> Domain["C business modules"]
    Domain --> PG[("PostgreSQL")]
    Domain --> Blobs["Private evidence storage"]
    PG --> Outbox["Durable work and delivery queue"]
    Outbox --> Workers["Notification and provider adapters"]
    Devices["Enrolled C device agents"] <-->|"Outbound authenticated sessions"| API
    Runners["Isolated build workers"] <-->|"Separate identity and job queue"| API
```

**Central means one authority for operations.** A scheduler, a phone, a model, and an integration all use the same validation, permissions, and audit rules. Internal callers may invoke the same C handlers in process. Bulk artifacts and approved screen streams use bounded data channels with purpose-specific grants. The API still owns session setup, scope, expiry, and termination.

### A small operation catalog

Every operation publishes a name, version, input and output schema, required grants, effect, possible errors, evidence needs, and retry rules. Give software paginated queries, typed decisions, and resumable updates. The UI uses that information to show impact in ordinary language.

| Proposed interface | Meaning |
| --- | --- |
| `GET /v1/capabilities?device_id=…` | Return the intersection of available versions, local settings, and the caller's grants. |
| `POST /v1/intakes` | Deduplicate the source event. Resolve an account or put ambiguous intake in a restricted review queue. |
| `POST /v1/work-items/{id}/plans` | Save a proposed revision including targets, evidence references, and success conditions. |
| `POST /v1/plans/{id}/preview` | Resolve dependencies and show expected effects, missing evidence, required decisions, and cost bounds. No device changes. |
| `POST /v1/plans/{id}/decisions` | Record an authorized person's approval or refusal of the exact revision. |
| `POST /v1/plans/{id}/runs` | Recheck current conditions, reserve a run, and queue eligible work. |
| `POST /v1/runs/{id}/cancel` | Request a safe stop. Report what already happened and what still needs verification. |
| `GET /v1/work-items/{id}/events?after=…` | Resume a filtered timeline using an opaque cursor. Offer streaming updates and a polling fallback. |

An authenticated principal determines the available workspace and account scopes. Treat submitted IDs as references to check. Require a request key on mutations and an expected revision for edits. Repeating an identical request returns the original result. Reusing a key with different input returns a conflict. Return stable error codes such as `approval_required`, `stale_evidence`, and `unsupported_capability` alongside a useful next action.

### Persistence and delivery

1. **Server database** — PostgreSQL holds current records, decisions, audit entries, and a transactional outbox. Commit the business change, its event, and any delivery intent together. Use explicit SQL, reviewed migrations, scoped foreign keys, and unique constraints for deduplication.
2. **Account isolation** — Apply policy in the handler and row security in the database. Keep application roles separate from owners, superusers, and roles that bypass row security. Set scope inside each transaction, including pooled connections and background jobs. Test with real restricted roles. See [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).
3. **Device journal** — Use [SQLite transactions](https://www.sqlite.org/transactional.html) for bounded local state, run checkpoints, and unsent receipts. Keep private keys in the platform keystore. An offline cache has no authority to create a new grant.
4. **Evidence** — Start with private file storage behind an adapter. Keep metadata, digest, size, sensitivity, provenance, and retention in SQL. Add object storage as needed. Do not expose permanent download URLs.
5. **Delivery** — Workers lease outbox rows. Each consumer records processed IDs. A notification intent can be unique even when an email provider's response is lost. Reconcile uncertain outcomes before sending again. No claim of exactly-once execution across systems.

Every event carries a workspace, account scope, event ID, subject and revision, actor and delegation, timestamp, correlation ID, cause, type version, and visibility. Keep large or sensitive payloads in separately retained evidence. A customer timeline is built from explicitly publishable fields. Search results, activity counts, streams, exports, and assistant context obey the same restrictions.

## 4. Decide what to build ourselves

| Layer | Project owns | Deliberate dependencies |
| --- | --- | --- |
| Core and server | C17 modules, state transitions, policy evaluation, API handlers, scheduling, SQL, migrations | Standard C, OS facilities, maintained HTTP/TLS and parsing libraries, PostgreSQL client |
| Device | C service, local permission checks, journal, capability dispatch, update policy, evidence normalization | OS management and consent APIs, keystores, SQLite, vetted signing and transport libraries |
| Web | Semantic HTML, CSS, ES modules, components, accessibility, navigation and live updates | Browser APIs, no frontend application framework or mandatory bundler |
| Native | Shared C client contracts and state, small per-platform shells, device status and consent surfaces | Native controls, accessibility, notifications, media and input APIs. Use the platform language at the boundary where required. |
| Providers | Mapping, reconciliation, retry, redaction, and testing | Identity providers, mail delivery, payment processors, remote media codecs, optional model providers |
| Build and test | Small targets, fixtures, deterministic clocks, simulated adapters, acceptance tests | Existing compilers, linkers, debuggers, sanitizers, fuzzers and platform SDKs |

Use C++ only behind a narrow C interface where an SDK requires it. No Rust toolchain is planned for the baseline. Reconsider a language or library when a concrete security, portability, or maintenance issue justifies it. Never write a custom cipher, TLS stack, password scheme, card vault, or media codec for the sake of reducing a dependency count.

Start with a self-hosted server, one database, private evidence storage, and a worker mode of the same server binary. Basic ticketing and manual plans must work without an AI provider, payment provider, or hosted control service. Set restore targets, test recovery with pending jobs, and expose queue age, device freshness, failed checks, and delivery errors before operating a live service.

## 5. Carry the design into adjacent work

### Service work beyond laptops

An asset can be a physical item, an account in a cloud service, a software entitlement, or a service with several dependencies. Track the owner, site, vendor, renewal, support contact, and last verification where applicable. Choose an evidence source appropriate to the work.

| Request | How it enters the system | Evidence that closes it |
| --- | --- | --- |
| Replace a failed switch | One site outage linked to the affected services, equipment, warranty and vendor case | Technician handover, replacement serial number and recovery checks from the affected site |
| Offboard an employee | A dated request from an authorized manager, split into identity, license, equipment and data handover tasks | Provider confirmations, asset receipt, documented exceptions and manager review |
| Restore a shared folder | A customer-approved recovery request tied to a backup job and recovery point | Restore into an approved destination and confirmation by the data owner |
| Renew a software contract | A renewal reminder with seat use, quote, owner and budget | Approval, vendor confirmation, reconciled seats and next renewal date |
| Complete an onsite visit | Dispatch assigns a technician with a visit window and any required parts | Technician notes, parts used, confirmed time and customer acceptance |

Model these as linked tasks with explicit owners and deadlines. Human confirmations and provider receipts can satisfy a step even when there is no device agent. A service-level clock uses the agreement’s timezone, business calendar, pause conditions, and escalation path. Distinguish the first response from resolution.

### Monitoring and automation

A check defines its source, units, schedule, allowed fields, freshness, and retention. Store health samples separately from workflow events. Roll up old samples and preserve incident evidence under its own policy. A missing report becomes **unknown**. Show the last good observation and when it expired.

For example, a managed workstation policy could turn three low-space samples in 15 minutes into one incident keyed by account, device, and rule. Suppress repeated alerts during the maintenance window. Offer a preview of removable application caches by category and size. A separately approved cleanup is followed by a fresh measurement. Two healthy readings clear the alert. The ticket remains open if a promised follow-up is outstanding.

A scheduled rule has an owner, exact scope, version, run budget, cooldown, expiration, and stop switch. Evaluate it under a restricted service identity. Prevent loops by tracing the initiating event and limiting depth and fan-out. Start new rules in observation mode.

### Shared development and operations

An engineer can link a support incident to a private issue. The issue references a commit, a pinned build definition, required tools, and an environment version. An immutable artifact and test receipt follow it to staging. Production promotion requires its own grant, release evidence, and a rollback target. Publish only the relevant outcome to the originating customer.

A teammate can volunteer capacity with CPU, memory, disk, network, battery, schedule, and idle limits. Use a dedicated worker identity and disposable isolated environment per job. Keep personal files, credentials, device-management capabilities, and other workspaces out. Restrict laptop pools to explicitly trusted projects. Send untrusted contributions to a separate hardened pool. If isolation is unavailable, decline the job. The [GitHub Actions security guidance on self-hosted runners](https://docs.github.com/en/actions/reference/security/secure-use#hardening-for-self-hosted-runners) illustrates the risk of sharing persistent hosts.

### Time and money

Track human time, unattended machine duration, and provider costs separately. A worker confirms time, a reviewer checks billability, and finance issues the invoice. Keep currency, integer minor units, rates, rounding rules, allowances, and the agreement revision on each charge. Consume a given source entry once. Record later corrections as adjustments. Keep contractor payouts separate from customer receivables.

Use provider-hosted payment collection. A Stripe adapter and later alternatives translate verified provider events to local payment attempts, settlements, failures, refunds, and disputes. Check the provider account, invoice reference, currency and amount. Deduplicate deliveries and reconcile missed or out-of-order updates against provider state. Browser redirects are insufficient evidence of payment. See [Stripe's webhook delivery guidance](https://docs.stripe.com/webhooks#event-delivery-behaviors).

## 6. Keep the first build small

Prove the [new-laptop case](../examples/README.md) through a simulated device before granting software control of a real one. The [roadmap](roadmap.md) separates replay, real inventory, managed changes, and later remote access. Each step has a test that can fail.
