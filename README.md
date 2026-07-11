<p align="center">
  <img src="docs/assets/partenon-logo.svg" width="120" alt="Partenon logo">
</p>

<h1 align="center">Partenon</h1>

<p align="center">
  <strong>The home for Hermes profiles: an AI agent operating system for small businesses, organized as a pantheon of heroes.</strong>
</p>

<p align="center">
  <a href="https://hermespartenon.online/">
    <img src="https://img.shields.io/badge/live-hermespartenon.online-00D4FF" alt="Live site">
  </a>
  <a href="https://hermespartenon.online/workshop.html">
    <img src="https://img.shields.io/badge/workshop-install%20now-FFB800" alt="Workshop">
  </a>
  <a href="https://github.com/cuentadeservicio377-cell/partenon">
    <img src="https://img.shields.io/badge/repo-github-181717?logo=github" alt="GitHub repo">
  </a>
  <a href="https://github.com/cuentadeservicio377-cell/partenon/actions/workflows/ci.yml">
    <img src="https://github.com/cuentadeservicio377-cell/partenon/actions/workflows/ci.yml/badge.svg" alt="CI status">
  </a>
  <img src="https://img.shields.io/badge/python-3.10+-FFB800?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/next.js-15.5.20-000000?logo=next.js&logoColor=white" alt="Next.js 15.5.20">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="Apache License 2.0"></a>
</p>

Partenon turns your company into a shared workspace where specialized AI agents handle finance, marketing, payments, security, operations, relationships, and memory. It is built on real Python skills, Hermes Agent profiles, Google Workspace, Stripe, and G-Brain — with honest labels about what runs out-of-the-box, what needs your credentials, and what is still on the roadmap.

The agents do not replace you; they keep the business organized in the tools you already use.

The current public mission: **install 1 million Hermes profiles**. The first step is a free 90-minute installation workshop where a small business owner installs their own Partenon and meets their first heroes.

---

## What is Partenon

```mermaid
graph LR
    FOUNDER[Founder] -->|asks| HERMES[Hermes<br/>company profile]
    HERMES -->|routes intent| CORE[partenon-core]
    CORE --> SCRIBE[Scribe<br/>finance]
    CORE --> HERALD[Herald<br/>communications]
    CORE --> COLLECTOR[Collector<br/>payments]
    CORE --> GUARDIAN[Guardian<br/>security]
    CORE --> STRATEGIST[Strategist<br/>operations]
    CORE --> DIPLOMAT[Diplomat<br/>relations]
    CORE --> BRAIN[Brain<br/>memory]
    SCRIBE --> GWS[Google Workspace]
    HERALD --> GWS
    COLLECTOR --> STRIPE[Stripe]
    STRATEGIST --> GWS
    DIPLOMAT --> GWS
    BRAIN --> GBRAIN[G-Brain MCP]
    GUARDIAN --> GBRAIN
```

- **Hermes** = the company. Not a CEO, not a chatbot. The entity that publishes missions because it needs help.
- **The heroes** = seven specialized agents that take missions.
- **partenon-core** = the router, onboarding engine, workflow engine, and eval loop.
- **G-Brain** = Partenon's name for its bundled shared-memory MCP service. It is not presented as, affiliated with, or endorsed by Garry Tan or his similarly named project.
- **Google Workspace / Stripe** = the delivery surface. Google and Stripe integrations require your own credentials; local install and SQLite memory work without them.

---

## Three illustrative scenarios

The following are illustrative scenarios, not customer deployments, measured outcomes, or claims of results. They show intended workflows and where live integrations could fit.

### 1. Illustrative scenario: coffee shop that wants to see its margin

The Scribe parses monthly bank exports, classifies costs as fixed or variable, and writes them into a Google Sheet. The owner sees that labor and supplies are eating 62% of revenue. The Strategist schedules a weekly review. In two weeks the owner adjusts scheduling and reduces waste.

**Illustrative outcome**: a margin dashboard and a possible cost-reduction target. The 15% figure is hypothetical, not measured by Partenon.

### 2. Illustrative scenario: agency improving proposal follow-up

The Diplomat registers every prospect, logs calls, and tracks proposal milestones. The Strategist creates a project and checklist when a quote is approved. The Collector invoices the retainer and follows up automatically. The Herald turns closed deals into case-study content.

**Illustrative outcome**: a workflow designed to reduce missed follow-ups and make cash flow visible weekly.

### 3. Illustrative scenario: SaaS startup reviewing key hygiene

The Guardian audits every profile's permissions and flags API keys older than 90 days. The Scribe tracks cloud and contractor spend against runway. The Collector manages Stripe subscriptions and failed payment retries. The Brain indexes pricing and positioning decisions for every new hire.

**Illustrative outcome**: improved access hygiene and a shared record of company decisions.

---

## Quick install

```bash
git clone https://github.com/cuentadeservicio377-cell/partenon.git
cd partenon
./install.sh
```

The installer auto-detects Python 3.10+ (it searches `python3.14`, `python3.13`, ..., `python3.10` before falling back to `python3`), creates a virtualenv, installs dependencies, copies `.env.example` to `.env`, and runs the Scribe demo.

Then:

```bash
# Verify the finance demo
python3 scripts/demo_scribe.py

# Start the API backend
. .venv/bin/activate
uvicorn partenon_api.main:app --reload --port 8000

# In another terminal, start the operations dashboard
cd dashboard
npm install
npm run dev
```

Open http://localhost:3000 and log in with the credentials generated in `.env` (`DASHBOARD_APP_USERNAME` and `DASHBOARD_APP_PASSWORD`). If `.env` does not exist, run `./install.sh` first.

The dashboard talks to the FastAPI backend at `PARTENON_API_URL` (default `http://127.0.0.1:8000`) using JWT sessions signed with `PARTENON_API_SECRET` (or `DASHBOARD_AUTH_SECRET` as a fallback).

For a full 15-minute walkthrough, see [`docs/QUICKSTART.md`](docs/QUICKSTART.md).

---

## Deploy with Docker Compose

For a deployable reference stack:

```bash
cp .env.example .env
# Edit .env and set strong secrets + integration credentials.
docker compose up --build -d
```

Services:

- `gbrain` — Postgres 16 for the `partenon-memory` MCP server.
- `api` — FastAPI backend on port `8000`.
- `dashboard` — Next.js Mission Control on port `3000`.

Health endpoints:

- `http://localhost:8000/health` (liveness)
- `http://localhost:8000/health/ready` (readiness)
- `http://localhost:8000/metrics` (Prometheus)

For details, overrides, and a production checklist, see [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

---

## The seven heroes

| Hero | Role | Config file | What it does |
|------|------|-------------|--------------|
| **Scribe** | Finance / Treasurer | `.finance` | Parses expenses, builds Sheets dashboards, runs budget reviews, tracks vendors. |
| **Herald** | Communications / Messenger | `.design` | Brand interview, content calendars, copy, SEO/GEO, presentations. |
| **Collector** | Payments | `.payments` | Stripe links, subscriptions, invoices, reminders, fraud checks. |
| **Guardian** | Security | `.security` | API key rotation, access audit, policy management, audit logging. |
| **Strategist** | Operations | `.ops` | Projects, tasks, checklists, goals, briefings, calendar. |
| **Diplomat** | Relations | `.relations` | Clients, vendors, milestones, follow-ups, proposals. |
| **Brain** | Memory / Intelligence | `.brain` | Indexes decisions and learnings, searches context, detects conflicts. |

For per-hero tools, MCP servers, env vars, cron jobs, and prompts, see [`docs/HERO_GUIDE.md`](docs/HERO_GUIDE.md).

---

## Architecture

Partenon has four layers:

1. **Interface layer** — static marketing/technical pages (`web/`), the Next.js dashboard (`dashboard/`), and the Hermes Agent CLI.
2. **Core layer** — `partenon_core/tools/` handles routing, onboarding, workflows, evaluation, and config loading.
3. **Hero layer** — seven Hermes Agent distributions under `hermes/profiles/`, each with skills, tools, cron jobs, and templates.
4. **Integration layer** — MCP servers for Google Workspace, Stripe, Gmail, Calendar, and G-Brain, configured in `partenon_core/config/mcp/servers.yaml`.

For a detailed Mermaid diagram, see [`docs/assets/architecture-diagram.mmd`](docs/assets/architecture-diagram.mmd). For a concise capability matrix, see [`docs/assets/hero-matrix.md`](docs/assets/hero-matrix.md).

---

## Live integrations setup

Partenon ships dry-run by default. To enable live calls, set the relevant variables in `.env` and pass `dry_run=false` to the tool.

| Service | Required env vars | Heroes | What becomes live |
|---|---|---|---|
| **Google Workspace** | `GOOGLE_SERVICE_ACCOUNT_JSON` (path to service-account JSON) or `GOOGLE_OAUTH_CLIENT_ID` + `GOOGLE_OAUTH_CLIENT_SECRET` | Scribe, Herald, Strategist, Diplomat | Sheets, Docs, Slides, Calendar events, Gmail sends |
| **Stripe** | `STRIPE_SECRET_KEY` | Collector | Payment links, invoices, subscriptions, charge reports, fraud checks |
| **Stripe webhooks** | `STRIPE_WEBHOOK_SECRET` (optional, for signature verification) | Collector | `/webhooks/stripe` emits `payment_confirmed` to the workflow engine |
| **Slack** | `SLACK_BOT_TOKEN`, `SLACK_TEAM_ID` | Strategist | Task-overdue notifications posted to a channel |
| **G-Brain** | `GBRAIN_DATABASE_URL` | Brain, all heroes | Persistent memory (defaults to local SQLite) |

Start the Stripe webhook handler locally:

```bash
python3 -m mcp_servers.payments.webhook
```

Then configure Stripe to send `checkout.session.completed` and `invoice.paid` events to `http://<your-host>:8000/webhooks/stripe`.

---

## Website

The public site is a static five-page build hosted at [hermespartenon.online](https://hermespartenon.online/):

- [`web/index.html`](web/index.html) — the mission: install 1 million Hermes profiles.
- [`web/heroes.html`](web/heroes.html) — the seven heroes, each tagged as `live`, `connect`, or `roadmap`.
- [`web/developers.html`](web/developers.html) — technical brief for judges, contributors, and integrators.
- [`web/workshop.html`](web/workshop.html) — the 90-minute installation workshop landing page.
- [`web/for-nous.html`](web/for-nous.html) — Pablo Meneses's independent, unsolicited role proposal to Nous Research.

The site uses Tailwind CSS CDN, vanilla JavaScript, and a marble-and-parchment visual system. Motion is limited to `transform` and `opacity`, respects reduced-motion preferences, and leaves content visible when JavaScript or `IntersectionObserver` is unavailable. See [`DESIGN.md`](DESIGN.md) for the full spec.

---

## Installation Workshop

The fastest way to get a working Partenon is the free 90-minute workshop. It walks a small business owner through:

1. Installing Partenon locally (or on a VPS).
2. Meeting the first three heroes: Scribe, Strategist, and Guardian.
3. Connecting Google Workspace or Stripe when ready (optional).
4. Leaving with a live dashboard and a next-30-day plan.

- Public landing: https://hermespartenon.online/workshop.html
- Reusable kit: [`workshop/README.md`](workshop/README.md)
- Next-session registration: linked from the workshop page

---

## Hackathon video v2

A vertical 9:16 explainer built from AI-generated clips (Gemini Omni), ElevenLabs voiceover, and the Partenon cover as intro/outro.

- **Final video:** [`video-v2/assets/final/partenon-hackathon-video-v2-final.mp4`](video-v2/assets/final/partenon-hackathon-video-v2-final.mp4) (720×1280, 24 fps, stereo AAC, ~85 s)
- **Storyboard + prompts:** [`video-v2/STORYBOARD_VIDEOS.md`](video-v2/STORYBOARD_VIDEOS.md)
- **Omni copy-paste prompts:** [`video-v2/OMNI_PROMPTS.txt`](video-v2/OMNI_PROMPTS.txt)
- **ElevenLabs settings:** [`video-v2/ELEVENLABS_SETTINGS.md`](video-v2/ELEVENLABS_SETTINGS.md)
- **Assembly script:** [`video-v2/assemble.py`](video-v2/assemble.py)

---

## Repository structure

```text
partenon/
├── web/                          # Static site (index, heroes, developers, workshop, for-nous)
├── dashboard/                    # Next.js 15 + React 19 operations dashboard
├── partenon_api/                 # FastAPI backend: missions, cron, heroes, events, SSE
│   ├── main.py
│   ├── auth.py
│   ├── store.py
│   ├── events.py
│   └── routers/
├── partenon_core/                # Router, onboarding, workflow, eval loop
│   ├── tools/router.py
│   ├── tools/onboarding_engine.py
│   ├── tools/workflow_engine.py
│   ├── tools/eval_loop.py
│   └── config/mcp/servers.yaml
├── hermes/profiles/              # Seven hero profiles
│   ├── partenon-scribe/        # Scribe
│   ├── partenon-herald/       # Herald
│   ├── partenon-collector/        # Collector
│   ├── partenon-guardian/        # Guardian
│   ├── partenon-strategist/       # Strategist
│   ├── partenon-diplomat/     # Diplomat
│   └── partenon-brain/           # Brain
├── mcp_servers/                  # MCP servers: memory, finance, payments, comms, security, ops, relations
├── skills/                       # Hermes skills: partenon-core, partenon-judge, partenon-workflows
├── scripts/                      # demo_scribe.py, setup_hermes.py, capture.py
├── examples/                     # API stub, CLI stub, MCP client stub
├── templates/google-sheet-base/  # Finance spreadsheet generator
├── docs/                         # Documentation
├── install.sh
├── docker-compose.yml
├── pyproject.toml
├── distribution.yaml
└── requirements.txt
```

---

## Documentation

- [`docs/QUICKSTART.md`](docs/QUICKSTART.md) — working demo in 15 minutes.
- [`docs/ENTREPRENEUR_PLAYBOOK.md`](docs/ENTREPRENEUR_PLAYBOOK.md) — how to choose heroes, prompts, configs, and a 30-60-90 day rollout.
- [`docs/HERO_GUIDE.md`](docs/HERO_GUIDE.md) — deep technical guide for each hero.
- [`docs/SECURITY.md`](docs/SECURITY.md) — credentials, rotation, audit logs, and Guardian responsibilities.
- [`docs/API.md`](docs/API.md) — Python core, scripts, example stubs, and G-Brain MCP reference.
- [`docs/FAQ.md`](docs/FAQ.md) — honest answers to common questions.
- [`docs/assets/hero-matrix.md`](docs/assets/hero-matrix.md) — one-page capability matrix.
- [`docs/PARTENON_GUIDE.pdf`](docs/PARTENON_GUIDE.pdf) — printable A4 guide with web aesthetic: concept, heroes, install, workshop, simulations, playbook, security, readiness, roadmap.
- [`workshop/README.md`](workshop/README.md) — reusable workshop kit with company cards, simulations, agendas, and handouts.
- [`workshop/guides/HERMES_ONBOARDING.md`](workshop/guides/HERMES_ONBOARDING.md) — how Hermes should guide a new company through setup.
- [`workshop/checklists/production-readiness.md`](workshop/checklists/production-readiness.md) — PASS/FAIL/PARTIAL evidence from the production-readiness test.
- [`MISSING_IMPLEMENTATION.md`](MISSING_IMPLEMENTATION.md) — current gaps and suggested priorities.

---

## Roadmap

- [x] Phase 1 — Hermes-native foundation: `distribution.yaml`, `pyproject.toml`, `partenon_core` package, MCP servers, profile install.
- [x] Phase 2 — Hero final design: dry-run/live tool lists, SOUL/SKILL rewrites, handoff workflows, interaction tests.
- [x] Phase 3 — Real integrations: Google Workspace, Stripe live + webhook, Slack notifications, Guardian key/model audit.
- [x] Phase 4 — Real-time dashboard + API: FastAPI backend, SSE, JWT auth, workspace isolation.
- [x] Repair Sprint — MCP runtime unification: API store, workflow engine, and integrations now use the Hermes `partenon-memory` and domain MCP servers instead of parallel JSON files.
- [x] Phase 5 — Gateway messaging: Telegram/Email gateway skill, command namespace, file routing, group-chat guard, API dry-run endpoint.
- [x] Phase 6 — Deployment world: Docker Compose, CI/CD, structured logging, metrics, release process.
- [x] Phase 7 — Website reality: marketing claims audited, five-page site prepared, workshop landing live.
- [ ] Phase 7b — Capabilities page + refreshed screenshots in README.
- [ ] Functional eval loop wired into the router and hero runtime.
- [ ] Publishing and dispatch integrations for Herald, Collector, and Diplomat.

---

## Known gaps

- Partenon is alpha software and a reference implementation, not a production-certified service. APIs, profile schemas, and operational assumptions may change.
- The eval loop in `partenon_core/tools/eval_loop.py` scores outputs but is not yet wired into mission execution.
- Live integrations require real credentials and are not enabled by default.
- Gateway messaging (Telegram/Email) is wired as a Hermes skill with an API dry-run endpoint; live bot polling requires a running adapter.
- Operators remain responsible for credential handling, access controls, backups, integration quotas, human review, and validating outputs before business use.
See [`MISSING_IMPLEMENTATION.md`](MISSING_IMPLEMENTATION.md) for the full audit.

## Authorship and development process

Partenon is authored and maintained by **Pablo Meneses**. Design, implementation, documentation, and review have been developed with assistance from coding and research agents. Agent assistance does not imply authorship, endorsement, validation, or affiliation by Nous Research or any integration provider. Pablo Meneses is responsible for the project's direction and published claims.

This is an independent open-source project built on Hermes Agent. It is not an official Nous Research product and has not been endorsed by Nous Research.

---

## Related projects

- [Hermes Agent](https://hermes-agent.nousresearch.com/)
- [NVIDIA NemoClaw](https://www.nvidia.com/en-us/ai/nemoclaw/)
- [Stripe Agent Toolkit](https://github.com/stripe/ai)


---

## Status

- Live site: https://hermespartenon.online/
- Workshop page: https://hermespartenon.online/workshop.html
- Repository: https://github.com/cuentadeservicio377-cell/partenon
- Verified locally (2026-06-29):
  - `python3 scripts/demo_scribe.py` PASS.
  - `python3 -m pytest tests/` PASS (184 tests).
  - `ruff check partenon_api tests partenon_core/tools/intent_router.py partenon_core/tools/router.py` PASS.
  - `cd dashboard && npm run lint` PASS.
  - `cd dashboard && npm run build` PASS.
  - `./install.sh` idempotent PASS.
  - `.github/scripts/secret_scan.py` PASS.
  - `hermes profile install hermes/profiles/partenon-*` PASS for all 7 heroes.
  - `pip install -e .` and `python -m partenon_core.tools.router` PASS.
  - `docker build -t partenon-api .` image builds (Dockerfile validated; daemon not running locally).
