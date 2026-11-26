# AI Project Manager Bot

A self-hosted [n8n](https://n8n.io/) system that works as the project manager of a development team. It watches GitHub and Trello, talks with the team in Discord, reviews pull requests with AI, tracks risks and workload, and sends a weekly PDF report. It was built for the team behind [PetSafe](https://github.com/STRATIUM-UTA/PetSafe-Back), a veterinary clinic platform.

![Weekly report module](docs-bot/picture/modulo_reportes_principal.png)

## What it does

- **Answers the team in Discord.** Natural language or commands such as `/estado`, `/kpis`, `/riesgos`, `/reporte`, `/acciones` and `/reunion`, answered by Gemini with the real state of the project.
- **Reviews every pull request.** Reads the diff, flags security and quality problems, and explains each change in plain language for non-technical stakeholders.
- **Keeps Trello and GitHub in sync.** A merged pull request moves its Trello card; new events land in one inbox.
- **Watches the project.** Scheduled KPIs, aging work in progress, blocked tasks and unbalanced workload, with an AI diagnosis when something looks wrong.
- **Reports.** A weekly executive PDF (progress, commits, pull requests, risks, technical debt) sent to Discord and by email.
- **Keeps a human in the loop.** Risky decisions wait in an approval dashboard instead of being executed by the AI.

## How it works

```mermaid
flowchart LR
  D[Discord] --> B[bot-bridge<br/>discord.js + BullMQ]
  B -->|webhook| R[Router]
  G[GitHub] -->|trigger| I[(Event inbox)]
  T[Trello] -->|trigger| I
  I --> R
  R --> O[AI orchestrator<br/>Gemini]
  O --> A[Specialised agents<br/>code review · risk · release · context]
  A --> X[(Outbox)]
  X --> D
  O --> P[Gotenberg<br/>PDF reports]
  A --- DB[(PostgreSQL + pgvector)]
  A --- RD[(Redis)]
```

- **53 workflows** in five groups: AI agents (13), core system and routing (9), communication (6), monitoring and reliability (4), PMO and reporting (21).
- **Inbox and outbox** tables decouple incoming events from outgoing messages; failed messages go to a dead-letter queue with controlled replay.
- **Every AI decision and execution is audited** in PostgreSQL, and a global error workflow reports failures to an admin channel.

## Stack

n8n (self-hosted) · Google Gemini · LangChain nodes · PostgreSQL with pgvector · Redis · Node.js bridge (discord.js, BullMQ) · Gotenberg · Docker Compose · Discord, GitHub and Trello APIs

## Run it

```bash
cp .env.example .env          # fill in n8n, PostgreSQL, Discord, GitHub, Trello and Gemini values
docker compose up -d          # PostgreSQL, Redis, n8n, bot-bridge and Gotenberg
docker compose --profile tools run --rm n8n-workflow-import   # loads the workflows from bot/
```

n8n is then available on the host and port set in `.env`. Secrets are never committed: generate them with `openssl rand -hex 32`.

## Repository

| Path | Contents |
|---|---|
| `bot/` | The n8n workflows, grouped like in the n8n UI, plus the architecture and test plan |
| `bot-bridge/` | Node.js bridge from Discord to the n8n webhooks |
| `docs/` | Overview, production runbook and testing guides |
| `docs-bot/` | Full user documentation (Spanish), screenshots and sprint evidence |

![Trello board kept in sync by the bot](docs-bot/picture/trello_overview.png)

## More

- [Full documentation (Spanish)](docs-bot/README-Bot-PetSafe.md)
- [Workflow map](bot/README.md) · [Architecture](bot/ARQUITECTURA_PM_AI_PETSAFE.md) · [Production runbook](docs/PRODUCTION_RUNBOOK.md)
- [Case study in my portfolio](https://drtx2.github.io/portfolio/projects/n8n-scrumban-bot/)
