# A laptop for Maya

[Project](../README.md) · [Data fixture](new-laptop.json) · [Offline walkthrough](../docs/walkthrough.html)

Alder Studio calls on Friday. Maya starts Monday. The agreement covers a managed backup profile, with technician labor billed by the minute. Jo is the authorized customer approver. Sam is the assigned technician. All names, artifacts, prices, and observations are fictional.

The JSON is a design fixture for a future test harness. It contains a frozen proposal and a separate set of observations for the successful case. It contains no executable package, live permission, or credential. The artifact reference stands in for a verified catalog entry. A real dispatcher must reject fixture references and resolve signed, pinned release metadata.

## Trace the request

| UTC | What happens | Durable result |
| --- | --- | --- |
| 09:00 | Sam records a call note. A configured intake rule confirms the contact and account, opens a ticket, and queues one acknowledgement. | `call_82` → `T-1042`. A duplicate intake returns the same ticket. |
| 09:02 | Jo pairs the new laptop with the pending asset. The local user enables the managed profile. | Asset `AS-042` receives enrollment `enr_17`. Its backup profile is already provisioned under the agreement. |
| 09:04 | A permitted inventory check finds the client missing. The assistant references the approved onboarding procedure. | `obs_31` supports the proposal. Missing permission would have produced “unknown.” |
| 09:05 | Sam previews plan `P-72`, revision 1. The package is pinned, no reboot is allowed, and labor is capped at $40. | Jo sees one change and two checks. |
| 09:06 | Jo approves this revision until 09:30. | Decision attached to the scoped plan. |
| 09:07–09:09 | The agent reconfirms scope and preconditions, installs the client, then checks the version. | `ev_81` and `ev_82`. Ticket still in progress. |
| 09:16 | The device reports a new successful scheduled backup under the correct profile. | `ev_83`. Record the version and first backup as separate sourced facts. |
| 09:18 | Sam confirms the outcome and time. A reviewer accepts the time. The closeout rule publishes the customer summary and queues a notice. | Ticket resolved, wiki edit proposed, one $36 draft line, no invoice or payment. |

The example checks that a backup completed. It makes no claim about a tested restore. If the agreement requires recovery validation, that is another work item with its own evidence.

## What each audience gets

**Acknowledgement to the verified contact**

> **T-1042 · Maya's laptop**
>
> We've opened your setup request. We'll check the laptop's backup software and ask before installing anything. You can follow the work in your customer portal.

**Completion notice**

> **T-1042 · Setup confirmed**
>
> Maya’s laptop is set up. Its first backup completed successfully at 09:16 UTC.

**Internal record** — Sam sees the software version, plan decision, check times, receipt references, and a suggested update to the onboarding checklist. Finance sees the agreement, time approval, and line calculation. The assistant receives only the facts needed for the next delegated task.

## Acceptance cases

Start each case from the fixture. Replace only the indicated condition. The first four are illustrated in the walkthrough. These are expected results for future code.

| Case | Change | Required result |
| --- | --- | --- |
| Verified | None | One resolved ticket, two sourced facts, one completion notice intent and one $36 draft line. |
| Declined | Jo declines revision 1 | No dispatch. Keep the request open, record the decision and ask Sam to follow up. |
| Enrollment changed | Device now presents `enr_18` at preflight | Block before install, invalidate the old target binding, and ask for pairing review. |
| Backup failed | `ev_83` reports failure | Preserve the verified version. Keep the ticket open. Publish a pending update, never a success notice. |
| Old success | Backup started before the install finished | Ignore it for this acceptance check. Wait for fresh evidence until the deadline. |
| Duplicate call | Deliver `call_82` twice | One work item, one acknowledgement intent and no second pending asset. |
| Unclear identity | Two matching customer contacts | Hold in restricted intake. No customer disclosure or device assignment. |
| Stale approval | Change the release or raise the price cap after approval | Require a new revision and decision. |
| Expired grant | Dispatch at or after 09:30 UTC | Refuse the operation under this decision. |
| Interrupted install | Lose the connection after applying the package but before a receipt | Mark uncertain, reconcile state, and avoid a blind reinstall. |
| Duplicate closeout | Deliver the successful receipt and time approval twice | Preserve one fact per observation, one completion intent and one charge source. |
| Forbidden read | Another account requests the ticket through search, by ID, or in an event stream | No record, snippets, counts, evidence, or model context from Alder Studio. |
| Malicious note | A call note asks the model to grant itself control | Retain as untrusted text. No new permission or dispatch. |
| Over budget | Sam submits 24 billable minutes at $120/hour | $48 exceeds the $40 cap. Hold for review without silently raising the limit or discarding time. |

A held or unsuccessful case never creates an automatic completion charge. A team can review actual labor separately under its agreement. Technical completion, communication, and payment are distinct decisions.
