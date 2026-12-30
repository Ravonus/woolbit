# <img src="docs/woolbit.svg" width="48" height="48" align="absmiddle" alt=""> Woolbit

**Open-source IT service management for people and their AI agents.**

A customer calls about a new laptop. By the time you hang up, you should have a ticket, a device tied to the right person, a record of what you checked, and a clear next step. When they call back six months later, anyone assigned to the account should be able to pick up where you left off.

Woolbit is a design for a self-hosted service desk, CRM, and device manager. The same record that helps a solo technician finish a job should let a team hand it to a freelancer, turn a recurring issue into a software fix, and explain every charge to the customer.

**Design stage** · [MIT license](LICENSE) · The architecture, sample plan, and interactive walkthrough are ready to explore. The server and device agent are planned.

[Read the blueprint](docs/blueprint.md) · [Walk through a ticket](docs/walkthrough.html) · [Plan the first build](docs/roadmap.md)

![Technician view of a completed laptop setup, its service timeline, verification and draft charge](docs/ticket-preview.png)

## What happens after the call?

> “Maya starts Monday. Can you set up her laptop and make sure backups work?”

1. **Capture the request.** The AI assistant drafts a ticket for Alder Studio, finds its onboarding checklist, and flags anything it couldn't confirm. An authorized intake rule can open the ticket and queue the acknowledgement.
2. **Identify the laptop.** A customer contact pairs it with the pending asset. The installed device agent reports only the inventory fields the customer enabled.
3. **Show the plan.** The backup client is missing. The reviewer sees the exact laptop, package version, required access, expected interruption, cost estimate, and verification steps.
4. **Do the work.** After approval, the device rechecks the plan locally. A successful installer is only part of the answer. The ticket stays open until the first backup succeeds.
5. **Leave a record.** The customer gets a concise update. The technician gets evidence and a suggested wiki revision. Eighteen confirmed minutes at $120/hour become a $36 draft line for billing review.

Open [docs/walkthrough.html](docs/walkthrough.html) from a local copy of this repository in a browser. Switch perspectives or try a failed backup. It uses fictional data and runs offline. The [example plan](examples/new-laptop.json) shows the same work in a form a program can inspect.

## Two kinds of agent

| Agent | Responsibility | Limit |
| --- | --- | --- |
| **AI assistant** | Read permitted history, interpret findings, propose a plan, explain outcomes, draft follow-up work | Cannot grant itself access, approve its own changes, or invent a successful check |
| **Device agent** | Identify an enrolled machine, advertise capabilities, run approved operations, return structured evidence | Cannot accept arbitrary instructions from a model or turn a support grant into a CI job |

Design each operation for software to call first. The same API powers the web and native clients, where people can inspect, edit, approve, stop, and challenge the work without reading a log file.

## What we intend to build

- **IT operations** — requests, dispatch, sites, equipment, software, monitoring, scans, maintenance, attended remote support, and recurring service agreements.
- **Customer and team records** — contacts, commitments, scoped access, schedules, contractors, time, quotes, invoices, and payment history.
- **Technical memory** — a history per organization, person, service, and device, with evidence behind each fact and a versioned wiki for shared procedures.
- **Software delivery** — link an incident to an issue, a change, a build, and a verified release. Offer spare build capacity on explicitly enrolled machines.

## How we want to build it

Start with a small C17 core, a central API, a separate C device agent, PostgreSQL on the server, and SQLite for local recovery. Write the web client with HTML, CSS, and JavaScript. Use native OS interfaces for desktop and mobile. Keep application frameworks out of the core and use maintained libraries for protocols, security, and other established infrastructure.

| Read next | What it answers |
| --- | --- |
| [System blueprint](docs/blueprint.md) | What belongs together, who owns each record, and how the parts communicate |
| [Plans and device operations](docs/operations.md) | How authorization, retries, plugins, remote sessions, and verification work |
| [People and workspaces](docs/experience.md) | What a customer, operator, freelancer, or engineer sees |
| [Example and expected outcomes](examples/README.md) | How to test the same case under different conditions |
| [Build sequence](docs/roadmap.md) | What to implement first and what would count as proof |
| [Contributing](CONTRIBUTING.md) | How to propose an operation or a dependency |

## Why Woolbit?

Part wool, part bit. A little robot sheep for the person looking after the whole fleet.

## License

[MIT](LICENSE) © 2026 Woolbit contributors.
