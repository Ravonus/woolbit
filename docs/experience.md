# People and workspaces

[Blueprint](blueprint.md) · [Walkthrough](walkthrough.html) · [Operations](operations.md)

**The first screen should answer one question. What needs my attention now?** A technician may have a laptop waiting on approval. The customer sees the decision they can make. The dispatcher sees a commitment at risk. All three refer to the same ticket.

## Start small and let people choose

Use one persistent workspace and account selector, one search field, and a short navigation list. Start with **Today**, **Work**, **Customers**, **Devices**, and **Knowledge**. Add **Projects**, **Builds**, **Team**, or **Billing** when enabled and permitted. A solo operator can keep an internal account, a work queue, personal projects, and time entries without configuring departments.

A team publishes a starting layout. Each person can pin, resize, reorder, hide, or reset widgets. Save layouts by role and form factor. Each widget declares a permitted query, its freshness indicator, and its destination. Saving or sharing a layout grants no data access. On permission loss, remove cached content and subscriptions immediately.

| Person | Useful starting view | What stays outside the view |
| --- | --- | --- |
| Solo operator | Today's visits, waiting tickets, device exceptions, unbilled time | Unused team administration |
| Dispatcher | Coverage, skill and travel requirements, response deadlines, unassigned work | Private notes and financial details outside their grant |
| Technician | Assigned queue, checks waiting on evidence, approvals, own timer | Other accounts and contractor cost |
| Freelancer | Engagement dates, accepted assignments, permitted runbooks, submitted hours and own payout status | Customer directory, unrelated tickets, internal rates |
| Customer contact | Own requests, shared devices, questions, progress and published guidance | Technician notes and raw diagnostics |
| Customer approver | Pending changes, price limits, affected assets, past decisions | Approvals outside their delegated account or limit |
| Engineer | Linked issues, failing builds, environment changes and release history | Support data beyond the shared issue summary |
| Finance reviewer | Approved time, allowances, disputed lines, invoice and payment status | Screens, credentials, device files and scan details |

## One ticket, several levels of detail

The ticket header keeps the account, affected asset, owner, state, and next decision visible. The main column shows a readable sequence of observations, decisions, work and results. Expand a row to inspect evidence. Keep one primary action for the current state. Preserve focus and scroll position while events arrive.

1. **Capture.** Start from a call note, an email, a portal request, or an alert. Show the matched account and agreement. Ask only for unresolved details. Repeated intake should return to the existing item.
2. **Review.** Show what will change, affected people, disruption, evidence age, cost ceiling, withdrawal option, and who must decide. Editing the plan shows the difference and invalidates prior approval when necessary.
3. **Follow.** Mark steps as waiting, running, verified, failed, or uncertain. Distinguish “waiting for the laptop” from “waiting for Jo.” Show time of last contact. Offer pause, cancellation or escalation only when meaningful.
4. **Close.** Show what was verified, what remains, a preview for each recipient, and editable time entries. Route exceptional charges separately. Preserve the history when a customer reopens the issue.

The [walkthrough](walkthrough.html) compares three views of a fictional case. All example data lives in that document. In production the server must filter every response before it leaves the service.

## Customer and device memory

| Kind of record | Example | Rule |
| --- | --- | --- |
| Report | “Maya starts Monday” from a call | Attribute it to the contact and note the date. |
| Observation | Version 4.2.1 read from a particular enrollment | Record source, check version, timestamp, visibility, and freshness. |
| Inference | “The laptop probably missed onboarding” | Label as a hypothesis and ask for evidence. |
| Verified fact | First backup completed at 09:16 UTC | Link the verifying receipt. Preserve superseded values and corrections. |
| Procedure | Alder onboarding checklist, revision 3 | Track author, reviewer, applicability, review date, and publication audience. |

For the next call, assemble a short account and asset history from current authorized facts, open commitments, recurring issues, and applicable procedures. Cite the source of every claim. Show contradictions side by side and request reconciliation. Stale facts remain historical. A successful past backup does not establish current health.

Private technician notes, account-wide guidance, and customer-published material have separate audiences. An editor reviews proposed wiki changes. Publishing a cross-customer procedure requires removing identifying details and approving the new scope. Retention and deletion rules apply to derived summaries, indexes, exports, and model caches as well as the original records.

## Workforce without hidden monitoring

Show work through assignments, opt-in work timers, on-call availability, service activity, and job receipts. Workers can inspect and correct their own entries before review. Preserve who changed an approved entry and why. Keep unattended device runtime separate from labor.

A contractor accepts a scoped engagement, sees only the necessary resources, hands work back with notes, and loses access when the engagement ends. Reassign unresolved work and retain permitted service records. Keep access to approved payout statements separate. Exclude hidden screen capture, keystroke logging, private browsing history, and activity scores.

## Web and native delivery

| Surface | First useful experience | Later coverage |
| --- | --- | --- |
| Web | Technician queue, service timeline, customer approvals, evidence and closeout | Layout editor, dispatch, finance and engineering |
| Windows, macOS, Linux | Native status, enrollment, consent, pause, active work and support stop | Native operator workspaces and platform-specific management adapters |
| iOS and Android | Native approvals, customer updates, field notes, visit time and notifications | Additional operations only where supported by the platform and enrollment |
| CLI and AI tools | List permitted operations, inspect a case, preview a revision, follow events | Scheduled reporting, fleet previews and supervised automation |

Share business rules, field definitions, state transitions, and conformance examples. Let each platform own input, navigation, accessibility, permissions, and notifications. Maintain a tested capability matrix by OS and version. Explicitly explain unavailable actions.

Use plain language and one clear reading order. Prefer a quiet list to a wall of charts. Collapse supporting details on small screens. Keep keyboard navigation, screen reader announcements, scalable text, visible focus, adequate contrast, and reduced motion in the first design. Use short transitions to preserve context, never to delay an approval or stop control. Mark stale data and disable actions that require current authorization when offline.
