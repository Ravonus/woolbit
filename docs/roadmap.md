# Build sequence

[Project](../README.md) · [Architecture](blueprint.md) · [Acceptance cases](../examples/README.md)

**Current state** — design documents, illustrative data and a local interactive walkthrough. All milestones below are proposed work. No device, platform, or integration is supported yet.

## First milestone · Replay one support request

Build a small C17 program that can answer whether Maya's laptop is ready, which evidence supports the answer, and what may be communicated or billed. Use synthetic observations, a fixed clock, and in-memory adapters. The same accepted inputs should yield the same decisions on a second run.

| First issues, in order | Deliverable | Acceptance test |
| --- | --- | --- |
| 1. Define the contract | Separate typed structures for scope, actor, proposal, decision, observation, and expected result. Version the fixture format. | Reject incomplete scope, unsupported versions, invalid times and duplicate step IDs before evaluating the plan. |
| 2. Build the decision function | Side-effect-free C function over explicit inputs. Validate dependencies and approval against the current revision. | Decline, expiry, changed enrollment, stale evidence and a changed price cap all block installation. |
| 3. Simulate the machine | Fake inventory, package and backup operations with an injected clock and a step journal. | Successful install plus failed backup leaves the ticket open. Repeated delivery produces no second install. |
| 4. Build the projections | Generate typed internal, customer, and assistant results plus separate notification and billing intents. | No internal fields appear in the customer result. The successful case produces 3,600 USD cents exactly once. |
| 5. Make it reproducible | A local build target, test target, example replay command, and expected-output comparison. | Run every [acceptance case](../examples/README.md) twice, compare stable outputs, and confirm that replay has no external effects. |

The test harness owns expected answers. The decision function must never receive `happy_path.expected`. Reads, timestamps, and approvals are test inputs. Email, charge, and device actions are captured intents only. No model, network, credentials, or administrator privileges are needed for this milestone.

### Proposed source layout

Create directories when their first implementation lands.

```text
include/woolbit/        public C types and small interfaces
src/core/               decisions, state transitions, business rules
src/server/             authenticated API, policy checks, subscriptions
src/modules/            customers, service, assets, knowledge, time, finance
src/agent/              enrollment, journal, local broker, built-in actions
src/platform/           Windows, macOS and Linux bindings
src/adapters/           database, email, model and payment boundaries
src/runner/             independent build worker
clients/                cli, web, desktop and mobile shells
db/                     migrations and scoped database policies
tests/                  replay, integration, platform and permission cases
examples/               fictional inputs and expected behavior
docs/                   architecture and design decisions
```

## Grow around that case

| Milestone | Add | Evidence needed to move on |
| --- | --- | --- |
| 2 · Service desk | One self-hosted server, PostgreSQL, identities, accounts, intake, tickets, assignments, typed API, customer timeline, and manual time | Two customers with overlapping contact names and hostnames stay isolated through queries, streams, exports, and failed requests. Restore a backup and resume queued notices without duplicates. |
| 3 · Read-only device | One desktop OS, explicit enrollment, local status, supported inventory checks, SQLite journal, freshness and a basic alert | Pair a test laptop, revoke it, disconnect and reconnect it, and prove a stale identity cannot submit current evidence. Validate unknown and unsupported states. |
| 4 · Assisted operations | Delegated model adapter, scoped memory, plan editor, approvals, one catalog install, independent verification, and notification adapter | Complete the laptop case on a disposable test device. Demonstrate refusal, interrupted install, reconciliation, failed check and customer-safe email in a test inbox. |
| 5 · Service business | Agreements, dispatch, contractors, quotes, allowances, rates, draft invoices, provider test payments, refunds and audit | Expire a contractor without losing service history. Reprocess duplicate and reordered provider events. Reconcile the invoice and payout independently. |
| 6 · Fleet and remote support | Additional desktop targets, scheduled checks, scan results, cleanup previews, reviewed plugins, fleet pauses, and attended sessions | Test on each claimed OS. Demonstrate a denied session, local stop, lost connection, plugin revocation, and partial fleet failure. |
| 7 · Engineering and clients | Project and repository links, isolated CI, staging and release approvals, native operator clients, mobile field work, and personal widgets | Trace a customer issue to a verified release. Demonstrate worker isolation, resource withdrawal, fresh environments, and consistent permissions across clients. |

## Release decisions

- **Before publication** — confirm the working name, set a private security reporting channel, and document maintainers and the review process.
- **Before handling real records** — define retention, access reviews, backup and restore, audit export, secret rotation, incident response, account export and deletion. Test a tenant boundary across all read paths.
- **Before distributing an agent** — review privilege boundaries, dependency provenance, signed updates, rollback, local consent, removal, and revocation. Publish the exact OS versions and capabilities tested.
- **Before charging money** — confirm supported currencies, taxes, rounding, invoice requirements, payment reconciliation, refund handling, and who can issue adjustments for the intended deployment.

## Where AI has to prove useful

Compare manual intake with assisted intake on a fixed set of fictional and properly approved cases. Track correctly matched accounts, unsupported claims, missed required checks, technician corrections, time to an approved plan, and cases reopened after claimed resolution. Count abstentions separately. Compare the final decisions when the same reviewed plan is replayed without the model.

A faster draft that points at the wrong machine is a failed case. Any unauthorized disclosure, unapproved action, or false claim of verified success blocks release of that workflow.
