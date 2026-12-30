# The Woolbit blueprint

[Vision](../README.md) · [Example plan](../examples/new-laptop.json) · [Offline walkthrough](walkthrough.html)

Woolbit should be useful the day one person starts taking support calls. Years later, the same system could be running a service desk, dispatching technicians, coordinating freelancers, and building the software those customers depend on.

The ideas here describe where we want to take it. The language choices, storage layout, interfaces, and order of development are starting recommendations.

## The record that connects the business

A customer has people, sites, equipment, services, agreements, and a history. A piece of work connects the right parts of that history for as long as the job needs them.

A laptop is a good example. It may exist as an order before it has a serial number. A technician receives it, an employee uses it, someone reinstalls the operating system, and two years later it goes to another employee. The physical laptop keeps its history. Each software enrollment and each assignment has its own dates and permissions.

```mermaid
flowchart LR
    Customer --> Site --> Device
    Device --> Enrollment
    Customer --> Ticket
    Ticket --> Device
    Ticket --> Plan --> Run --> Evidence
    Evidence --> History
    Ticket --> Assignment --> Time
    Customer --> Agreement
    Agreement --> Charge
    Time --> Charge --> Invoice
    Ticket --> Issue --> Build --> Release
```

The same idea works for a branch office outage, an employee leaving, a cloud migration, a license renewal, or a contractor replacing a failed switch. A vendor confirmation, an onsite handover, or a service health check can be just as useful as a device report.

## What the AI does and what the computer does

The **AI assistant** understands the request, looks up permitted history, compares observations with the customer's procedures, and proposes the next action. The **device agent** is a small installed program that knows exactly which operations this computer supports and which ones the owner has enabled.

Both talk to one central API. A person, a scheduled rule, and an assistant can all ask for the same operation. The API knows who is asking, which customer and device are involved, and what authority was delegated. The computer also checks its local permissions before doing the work.

### A plan someone can actually review

| Moment | What happens on Maya’s laptop |
| --- | --- |
| Observe | The enrolled device reports that Studio Backup is missing. The observation includes its source and time. |
| Propose | The assistant finds Alder Studio’s setup procedure and drafts an install of version 4.2.1, followed by two checks. |
| Preview | Jo sees the laptop, expected disruption, labor limit, and when permission expires. Sam can inspect the exact steps. |
| Decide | Jo approves that revision. Changing the target, software release, or price limit would reopen the decision. |
| Run | The device confirms its enrollment and current state, installs the approved package, and reports what happened. |
| Verify | A fresh version check confirms installation. A separate backup result confirms the requested outcome. |
| Follow up | The ticket, device history, customer update, time entry, and proposed wiki change all point back to that work. |

**Deterministic here means the same recorded inputs and the same approved plan produce the same decisions.** The AI may suggest a different plan tomorrow. A machine can change while it's offline. Saving the revision, permissions, observations, timestamps, and results makes each decision explainable without asking the model to recreate it.

For example, a laptop that reconnects with a different enrollment would pause for confirmation. An installer that loses contact halfway through would leave an uncertain result until the machine reports its actual state. A repeated email or receipt would refer back to the original job, keeping the ticket and charge unique.

[The sample plan](../examples/new-laptop.json) shows that separation in data. The [walkthrough](walkthrough.html) illustrates how it appears to different people.

## What a machine can participate in

One installation could expose several independent capabilities. A customer might enable inventory and attended support. A company workstation could also run scheduled maintenance. A developer might contribute spare build capacity while leaving remote control off.

| Capability | What it could look like |
| --- | --- |
| Inventory and monitoring | Hardware, OS, approved software, disk space, service health, update status and the last time each value was confirmed |
| Diagnostics | A named protection scan, a check of an approved Windows Registry setting, or the equivalent platform-specific check |
| Maintenance | A pinned software install, patch window, or cleanup preview showing eligible cache categories and estimated space savings |
| Remote support | A visible request tied to a ticket and technician, with local acceptance, a stop control, and separate choices for viewing, input and file transfer |
| Shared builds | A separate worker with limits on allowed projects, CPU, memory, disk, network, battery use and availability |

A plugin could add a new check or integrate a vendor tool. Its description would tell the API what it reads, what it changes, which platforms it supports, and what a successful result looks like. An isolated plugin process with a narrow set of permissions would keep a printer integration from acquiring general control of a workstation.

One useful automation would turn repeated low-space readings into a single incident. The assistant could compare earlier cleanups, propose cache categories, and estimate the space recoverable. A fresh measurement would show what was actually freed. If the machine stopped reporting, its health would be marked unknown.

## Memory that survives a handoff

A technician picking up a call should see a short history with sources. A customer's report, a machine observation, an AI hypothesis, and a confirmed fix each carry a different level of certainty.

For Maya, the history might say *Studio Backup 4.2.1 was installed Friday. Its first backup completed at 09:16 UTC. Restore testing is still outstanding.* Each statement links to the ticket or observation behind it. A current health check answers whether backups are still working today.

The assistant could suggest an edit to Alder Studio’s onboarding page after the call. An editor could also turn a useful discovery into a general procedure after removing customer details. Internal notes, customer-facing guidance, and reusable procedures have different audiences.

## What people see

The main screen should make the next decision obvious. A technician sees work that needs attention. A customer sees what happened, what it costs, and anything waiting for their approval. An engineer sees the release connected to an incident.

People could start with a role-based layout and personalize it with widgets. A solo operator might pin today’s jobs, unhealthy devices, and unbilled hours. A dispatcher might want a schedule, travel times, skills, and response deadlines. A freelancer might need only this week's assignments, permitted procedures, and their own hours.

The API would filter the underlying records for each audience, including search results, notifications, exports, live updates, and AI context. A contractor’s access could expire at handoff while the customer keeps their service history.

For web and native clients, the idea is a quiet timeline with expandable details, smooth transitions, visible progress, and an easy way to stop active work. The layout should hold its place as updates arrive. Keyboard navigation, larger text, and reduced motion belong in that same experience.

## Hours, billing, and payments

A technician could start a timer or confirm suggested time after a call. A scan running overnight has a machine duration of its own. Work history comes from assignments, visible timers, and service activity, without hidden employee surveillance.

For Maya’s setup, 18 approved minutes at $120 an hour would create a $36 draft line. A prepaid agreement might consume 18 included minutes instead. Parts, travel, recurring fees, discounts, and contractor costs could all refer to the same job, with separate visibility for internal cost and customer price.

Woolbit would own the quote, service agreement, invoice, and payment history. Stripe or another provider could handle payment collection. Verified payment events would update the account, including partial payments, refunds, and disputes. [Stripe’s webhook documentation](https://docs.stripe.com/webhooks) describes the delivery behavior behind this recommendation.

## Software development and shared infrastructure

A support incident could become a private engineering issue linked to the customer ticket. From there, the team could follow a change through a repository, a versioned development environment, a build, staging, and production. The customer would see the fix and the verification relevant to them.

For shared CI, a teammate might volunteer four cores while their laptop is plugged in and idle. A separate worker could run a trusted project in a disposable environment with no access to personal files, support credentials, or the host desktop. A dedicated pool would handle untrusted contributions. [GitHub’s discussion of self-hosted runners](https://docs.github.com/en/actions/reference/security/secure-use#hardening-for-self-hosted-runners) explains why that separation matters.

## Recommended technical foundation

The motivation for going low-level is control. We want to understand what a machine is doing, why a decision was made, how much an operation costs, and where a failure occurred. Keeping each part small and explicit also gives AI a more useful way to help build and inspect the system.

```mermaid
flowchart TB
    Clients["Web, native and CLI"] --> API["Central API and permissions"]
    AI["AI assistants"] --> API
    Devices["C device agents"] <--> API
    CI["Isolated build workers"] <--> API
    API --> Core["Service and business modules"]
    Core --> DB[("PostgreSQL")]
    Core --> Files["Private evidence storage"]
    Core --> Providers["Mail, payments and integrations"]
```

| Area | Starting recommendation | Why |
| --- | --- | --- |
| Core and control | Portable C17, explicit data structures, small modules, and direct OS interfaces | The business logic stays inspectable and portable. C++ could cover an SDK that requires it. There’s no obvious need for a Rust toolchain at the start. |
| Server | One self-hosted application with a versioned API and background work queue | A small team can operate it. Features can have separate ownership without a service for every feature. |
| Data | PostgreSQL and explicit SQL for shared records, SQLite for device checkpoints, private storage for large evidence | Shared business changes can commit together. A disconnected device can remember unfinished work. |
| Networking | Authenticated outbound device connections, structured operations, resumable progress updates | A device can reconnect, reconcile an interrupted job, and pick up current permissions. |
| Web | Custom HTML, CSS, and JavaScript using browser APIs | Direct control over interaction, performance, accessibility and animation without an application framework. |
| Native | Shared C logic and thin platform-specific clients for Windows, macOS, Linux, iOS and Android | Each platform can use its own UI, consent, notification, and accessibility facilities. Available device operations will vary by OS. |
| Outside dependencies | Maintained libraries for secure transport, identity, signing, parsers and media. Existing providers for email, models and payments. | The work worth owning is how IT service happens. Established infrastructure leaves more time for that. |

## Where we’d start

The smallest useful experiment is one support call from beginning to end. A C program could replay the laptop example with a simulated device and a fixed clock. A technician and an AI assistant could each propose the work. We could then compare the missing details, corrections, time saved, and evidence behind the result.

A natural next step would be a real ticket and customer timeline with a read-only device connection. Once that works, one approved install with independent verification would show how well the design holds up on a real machine.

That first case touches the CRM, permissions, device management, customer communication, memory, and billing. It gives us a way to learn which parts of the larger idea earn their complexity.
