# Suveren: setup for IT

Suveren lets your staff's AI apps work in your company systems within limits that people set. Before the AI changes anything, a signed permission is needed; actions can also need a person's approval.

You run two programs, both open source:

- **one Authority Server** for the whole company, on your own server;
- **one Suveren Gateway** on each computer where someone works with an AI app.

```
AI app ──► Gateway (each computer) ──► your systems (email, calendar, ERP, CRM …)
                │  before every action that changes something
                ▼
           Authority Server (your server) ──► Phone app (approvals on the phone)
```

## What you need

**Server**
- Linux with Docker Engine and Docker Compose v2.20 or newer.
- Two DNS names that never change, for example `as.company.example` and `approve.company.example`.
- A certificate that your computers and phones trust for both names.
- Optional: SMTP for email, and push notifications to phones.

**Each computer**
- Windows: the installer (no admin rights, no Node.js).
- macOS and Linux: Node.js 22 or newer.

**Phones** (optional): they must reach both names, for example over your VPN.

**Network:** each gateway talks to your Authority Server. A gateway installed with npm also downloads its connectors from `registry.npmjs.org` at first start, and checks there once an hour for a new version. The Windows installer has the connectors inside.

## Install, in this order

| | Step | Instructions |
|---|---|---|
| 1 | Install the Authority Server and register the administrator passkey | [Install kit](https://github.com/suverenai/suveren-authority-server/blob/main/deploy/compose/README.md) |
| 2 | Add the people who will use it | [The `suveren-as` command](https://github.com/suverenai/suveren-authority-server#the-suveren-as-command) |
| 3 | Switch on each area for the team: on the server, Team → Profiles → Configure (for example email) → under "May create mandates" choose who → Save. Until then nobody can give the AI a mandate in that area. Only a person who has connected a gateway or a phone can be named as an approver. Name approvers after they have connected. | On the server |
| 4 | Prepare the gateway settings: server address, managed updates, team. The team's id is on the server's Team page. | [IT settings](https://github.com/suverenai/suveren-gateway/blob/main/docs/managed-settings.md) |
| 5 | Install the gateway on each computer | [Windows guide for IT](https://github.com/suverenai/suveren-gateway/blob/main/docs/windows-it-guide.md) · [npm](https://github.com/suverenai/suveren-gateway#option-b--npm) |
| 6 | First run, by each person: connect, unlock password, master code, phone | [First run](https://github.com/suverenai/suveren-gateway#first-run) |
| 7 | Connect the AI app and close its other access | [Setup guide](https://www.suveren.ai/setup-guide.txt) · [Security for IT](https://www.suveren.ai/security) |

## Running it

Backup and restore, updates, certificate renewal, a lost administrator key or passkey: [Everyday work](https://github.com/suverenai/suveren-authority-server/blob/main/deploy/compose/README.md#everyday-work).

Update the Authority Server first, then the gateways.

Start with every action on review and low limits. Switch an action to automatic only after people have seen it work correctly for a while. Suveren checks that an action is allowed, not that its content is right.

## What it does not protect against

Suveren checks only what the AI does through the gateway. Other access the AI has, or a program that controls the computer, is outside it. [The full list](https://github.com/suverenai/suveren-gateway#what-suveren-does-not-protect-against).

## Repositories

| | What | Licence |
|---|---|---|
| [suveren-authority-server](https://github.com/suverenai/suveren-authority-server) | Authority Server, with the phone app | Apache-2.0 |
| [suveren-gateway](https://github.com/suverenai/suveren-gateway) | Gateway for Windows, macOS, Linux; also Docker | Apache-2.0 |
| [suveren-e2e](https://github.com/suverenai/suveren-e2e) | End-to-end and conformance tests | MIT |

Suveren implements the open-source [Human Agency Protocol](https://humanagencyprotocol.org) ([specification](https://github.com/humanagencyprotocol/hap-protocol), [core library](https://github.com/humanagencyprotocol/hap-core), [profiles](https://github.com/humanagencyprotocol/hap-profiles), connectors).

## Support and security

There is no support. The repositories take no issues or pull requests.

Report a security problem: [privately on GitHub](https://github.com/suverenai/suveren-authority-server/security/advisories/new) or to development@suveren.ai.
