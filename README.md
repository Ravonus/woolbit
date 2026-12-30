# <img src="docs/woolbit.svg" width="48" height="48" align="absmiddle" alt=""> Woolbit

**An open-source, agent-first workspace for running an IT service business.**

You should be able to finish a support call and have the ticket, the device record, the work you did, the time you spent, and the customer follow-up all come out of that same conversation.

Woolbit is the idea of building that system from the ground up. It starts with IT services. The CRM, team management, billing, software development, and DevOps parts grow around the work you already do for customers.

**Status** · Early design, with an [interactive example](docs/walkthrough.html) and a [technical blueprint](docs/blueprint.md). The application and device software are still to be built.

## What it should feel like

> “Maya starts Monday. Can you set up her laptop and make sure backups work?”

Woolbit knows which company called, who can approve the work, what their service agreement covers, and how the last laptop was set up. It opens a ticket, emails the contact, and creates a pending device record. Once the customer pairs the laptop, the installed software checks what's already there.

The AI finds a missing backup client and proposes a plan. Jo at the customer’s office sees one laptop, one installation, no restart, and a $40 labor limit. Sam, the technician, can see the software version, the source of the finding, and exactly how the result will be checked.

**What if the installer succeeds but the backup fails?** The software version goes into the device history. The ticket stays open. Jo gets a progress update. Sam gets the finding and a proposed next step. Nobody has to reconstruct what happened from a chat.

![Woolbit design walkthrough showing the successful setup, first verified backup and draft charge](docs/ticket-preview.png)

The [offline walkthrough](docs/walkthrough.html) shows the technician, customer, and AI views. Open it locally in a browser to switch between a successful backup, a refusal, a changed device identity, and a failed backup. All data is fictional.

## The bigger picture

| Part of Woolbit | What it brings together |
| --- | --- |
| IT services | Support calls, tickets, onsite work, remote help, inventory, monitoring, scans, installs, cleanup, maintenance and automation |
| Customers and knowledge | Contacts, sites, equipment, agreements, service history, verified findings and a wiki that gets better after every job |
| People and work | Your own tasks, employees, freelancers, assignments, availability, hours, expenses and handoffs |
| Software and DevOps | Issues, repositories, shared development environments, builds on opted-in machines, deployments and incident history |
| Money | Quotes, covered work, billable time, invoices, payments, refunds and contractor costs |
| Personal workspaces | A clean web and native experience with different views, permissions and widgets for each person |

A solo operator should be able to use Woolbit for their own machines and projects. A service company should be able to bring a freelancer into one job, let a customer follow the work, and hand the next call to someone who has never seen that laptop before.

## Why agent-first?

The idea is to give software a precise way to ask what it can do, propose work, check permissions, run an approved plan, and explain the result. The web and native apps use the same operations. A person can see what's happening, change the plan, stop the work, or take over.

The part we want to prove is whether AI can handle the coordination and recordkeeping while every important decision stays inspectable. If someone asks why Woolbit marked a job complete, there should be an answer that still makes sense with the model turned off.

## How we’d like to build it

Mostly C, very few dependencies, and custom application code close to the operating system. The starting idea is one self-hosted API, a small C device agent, PostgreSQL for shared records, SQLite for local recovery, plain HTML/CSS/JavaScript for the web, and native clients. Established libraries and providers make sense for things like secure connections, databases, and payments.

The [blueprint](docs/blueprint.md) breaks down the design, the tradeoffs, and what seems worth building first. There’s also a [machine-readable example](examples/new-laptop.json) of the laptop plan.

## Why Woolbit?

A little robot sheep for the person looking after the whole fleet.

[MIT license](LICENSE) © 2026 Woolbit contributors
