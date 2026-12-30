# Plans and device operations

[Blueprint](blueprint.md) · [Example plan](../examples/new-laptop.json) · [Expected outcomes](../examples/README.md)

The most important question after an automated job is **“What did we actually establish?”** An installer can exit successfully while the service is still unusable. Keep the requested outcome, attempted action, and independent observation separate.

## 1. Separate proposal, authorization, and execution

| Principal | Can do | Cannot do under this grant |
| --- | --- | --- |
| Delegated AI assistant | Search allowed history, cite findings, propose an ordered plan, draft a customer update | Grant access, approve a change, directly control a host, disclose internal evidence to a customer |
| Assigned technician | Request checks, inspect scoped evidence, edit a plan, stop work, submit time | Assume a customer's approval or edit a historic receipt |
| Customer approver | Review purpose, cost limit, device and impact, approve or decline a named revision | Browse internal notes, worker cost, or another customer's records |
| Dispatcher | Validate policy, reserve work, deliver short-lived grants, reconcile results | Expand targets or add operations to an approved plan |
| Device agent | Check identity and local consent, perform supported steps, report results | Accept a raw command from a chat, an email, or a plugin manifest |
| Build worker | Run a permitted build inside its allocated environment | Use management credentials, receive a remote support grant, or reach host user data |

A person can hold multiple roles. Evaluate the active role, assignment, account, resource, action, data fields, time window, device settings, and any required independent reviewer. Deny missing or conflicting grants. Recheck on reads, subscriptions, execution, and revocation. A device can further restrict a server decision. Network location alone grants nothing. See [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) and the [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

A ticket, wiki page, tool result, or log line can contain instructions. Treat that material as untrusted evidence. Validate all generated proposals outside the model. Limit retrieved fields and model-provider egress by account. Keep a source list, model and tool versions, submitted proposal, policy decisions, and redacted outcomes for review. See [OWASP's guidance on agent tools](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

## 2. Enroll with an explicit purpose

1. Create a pending asset on an account. An authorized person issues a single-use, short-lived invitation for the asset and intended device profile.
2. The installed client displays the organization, purpose, enabled data fields, and controls. It creates a device identity using platform key storage. Confirm pairing on both sides. Quarantine conflicting claims for review.
3. Record enrollment separately from the physical asset. Rotation, replacement, retirement, and re-enrollment invalidate old grants. Never merge devices automatically by hostname, IP, or a model's guess.
4. The agent initiates an authenticated outbound session. It reports supported operation versions, platform, enabled permissions, health, and last observation time. Require mutual authentication and a tested revocation path.
5. Provide a visible local status and history, pause and disconnect controls, and a documented removal path. Stop new work on revocation. Reconcile any interrupted action before declaring the machine clean.

Profiles are independent opt-ins. A machine may have more than one where policy allows.

| Profile | Enabled by that selection | Requires separate authorization |
| --- | --- | --- |
| Inventory | Selected OS, hardware, software, health and freshness fields | Reading user content or making changes |
| Managed maintenance | Specified approved packages, checks and maintenance windows | New action classes, broader scope or destructive work |
| Attended support | Request a visible, time-limited session | Screen control, clipboard, file transfer or recording |
| Build contributor | Offer bounded compute for named projects through a separate worker | Access to the host desktop, customer records or personal credentials |

Default to the minimum set at enrollment. A local denial wins. A machine on the same network as an enrolled device still needs its own identity or an explicitly authorized integration.

## 3. Make work reproducible

**Determinism applies to decisions over captured inputs.** A model may propose different plans. A real device may change between checks. Save the accepted revision and typed observations so a reviewer can replay the decisions without calling the model, touching the device, sending email, or creating charges.

A reviewable revision freezes the request, account, asset and enrollment, delegated actor, policy and procedure versions, evidence IDs and freshness bounds, steps and dependencies, pinned artifacts, time and cost limits, success predicates, and recovery instructions. The server computes an immutable revision identity over these normalized fields. Approvals refer to that identity and expire. Any material edit needs a new revision.

| Stage | Required decision | If it fails |
| --- | --- | --- |
| Resolve | Can the requester, account, target and delegated purpose be confirmed? | Hold for human matching. |
| Observe | Is the read allowed and the evidence fresh, scoped and complete? | Request a permitted check or show what is missing. |
| Preview | Are all versions supported? What changes, who is affected, what could be interrupted, and what is the cost bound? | Return a reason and remediation. No mutation. |
| Authorize | Does current policy allow the action? Have the required people approved this exact revision? | Wait, decline, or expire. A refusal never triggers a retry. |
| Dispatch | Is the plan current, in its window, within budget and unrevoked? Is the target idle for this change? | Hold or supersede the plan. |
| Execute | Does the local identity, permission, capability version and fresh preflight still match? | Return a structured refusal before changing anything. |
| Verify | Does new evidence satisfy every required outcome for this target and attempt? | Save partial progress and open follow-up work. |
| Publish | Are the result, permitted audience, recipient, and charge source confirmed? | Hold that delivery or charge independently. Preserve the technical outcome. |

### States and failure handling

- **Plan** — a draft becomes pending review, approved, declined, expired, or superseded. A permitted read can use a recorded standing policy decision. Changes in the first release require explicit approval.
- **Run** — queued → running → verifying → verified. A run can also be blocked, failed, cancelled, or uncertain. Unknown execution state requires reconciliation. A verification timeout stays unresolved.
- **Ticket** — open, waiting, in progress, resolved, or reopened. A successful step never resolves the ticket by itself. Resolution depends on the request's acceptance conditions and any remaining commitments.

Record step intent in the local journal before an effect. Use stable IDs for the plan, run, step, and delivery. Lock conflicting changes on a target and reject stale leases. Re-delivery of a known step returns the stored receipt. After a crash between the effect and the receipt, inspect state first. Retry only when the operation contract makes repetition safe. Otherwise ask for review.

A cancellation stops future steps and asks the active operation to stop at a safe boundary. Report work already applied. A reversal is another scoped action with its own preconditions and approval unless explicitly included in the original plan. A lost connection blocks fresh privileged steps. Bound ongoing work by local deadlines and grants. Never represent disconnection as proof of rollback.

For bulk changes, freeze the target list. Preview counts, exclusions, cost, and worst-case interruption. Start with a small approved group, cap concurrency, pause on the first unexpected outcome, and retain per-device evidence. Adding a newly discovered machine changes the review scope.

## 4. Keep device actions narrow

| Capability example | Input boundary | Evidence and follow-up |
| --- | --- | --- |
| `inventory.software.read` | Specific software IDs and allowed metadata | Presence, version, source and observation time. Missing permission yields unknown. |
| `security.scan.request` | Approved local protection product and named scan profile | Provider job ID, status, timestamps and permitted finding categories. Remediation is separate. |
| `os.setting.inspect` | Named platform setting from a reviewed catalog, including supported Windows Registry settings | Typed value or redacted comparison, policy expectation, source and freshness. No unrestricted Registry browsing. |
| `storage.cleanup.preview` | Approved application cache classes, age and size limits | Estimated bytes, exclusions and review summary. User documents are excluded. |
| `storage.cleanup.apply` | Exact preview, current matching scope, approval and byte limit | Actual space change, skipped items, errors and recovery limits. Changed scope requires another preview. |
| `package.install` | Approved catalog release, platform, artifact identity and publisher | Install receipt followed by a fresh version check and the service-specific test. |
| `backup.status.read` | Enrolled device and named backup profile | Last completed run, result and time. No file names, backup contents or recovery keys. |

A check can produce a finding and a **proposal** for another plan. It cannot expand the current plan. For example, a protection scan can report an issue and ask a technician to review the finding. A change to quarantine or delete something requires a separate decision.

### Remote support

Start with attended, view-only sessions. Bind the operator, device, purpose, ticket, channels, duration and grants to one session. Show the local person who is connecting and what will be visible. Require explicit acceptance before streaming. Keep a persistent indicator and immediate local stop. Stop on expiry, withdrawal, lost authorization, or session failure. Do not silently resume.

Remote input needs an additional consent step. Clipboard, file transfer and recording default off and need separate review. Keep session metadata and a technician summary. An interactive session cannot be replayed like a typed plan. Capture important changes as explicit follow-up checks. Managed unattended maintenance uses named operations under policy.

### Plugins

A plugin declares publisher, version, supported platforms, operation schemas, data classes, required rights, resource limits, network needs, retry rules, evidence, and recovery. Register and verify the release, review permissions, pin the artifact, test it on a limited group, and allow revocation. A permission increase needs fresh review.

Run extensions outside the privileged service under an isolated identity. Pass only validated inputs and bounded outputs through a broker. Deny undeclared access to network, files, credentials, and devices. If the platform cannot enforce a plugin's limits, keep it disabled. Start with built-in capabilities and implement a third-party SDK only after the contract survives real use.
