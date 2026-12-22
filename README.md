# Ben Rippere

**I design around how decisions actually get made, by people and by models.**

AI Solutions Developer at **Betson Enterprises** (June 2026 – present). B.S. Psychology, Minor in
Entrepreneurship, Washington State University, May 2027. Looking for full-time AI engineering and
forward-deployed roles from mid-2027.

## Now: implementation at Betson

Betson sells arcade and amusement equipment nationally. Every deal started with one question,
*how many games fit in this room?*, and only a person with CAD open could answer it. When that
person left, the process had no documentation.

I rebuilt it as two products. The first is a **floor planner** that takes a room from measurement to a
customer-ready layout in a browser, with a confidence grade and its reasons written on every output.
It works offline, on a phone, in an empty building. The second is a **gameroom twin** that keeps a
record of each installed floor, machine by machine. I am also building the delivery pipeline these
products ship through, on Betson's Azure. That code belongs to Betson and stays private. The way I
run delivery is public, below.

## How I ship

**[rippere/.github](https://github.com/rippere/.github)**: one pipeline for every repo I own.
Reusable CI, a full-history secret scan, workflow security audits, actions pinned to commit SHAs,
and a single ruleset. Every change reaches the default branch through a PR, and the PR merges only
after a green `gate` check.

## Selected work

| Project | What it is |
|---|---|
| [tribe-social](https://github.com/rippere/tribe-social) | Does a brain-encoding model predict short-form video engagement? The scoring pipeline plus a pre-registered study built to say no if the answer is no. |
| [alfred-v2](https://github.com/rippere/alfred-v2) | Self-hosted memory and retrieval for my own work: a LanceDB vault, an MCP query API, and background workers that keep it clean. |
| [sector-flow-analyzer](https://github.com/rippere/sector-flow-analyzer) | ETF sector-rotation signals from public fund-flow data, streamed over WebSocket. Decision support only, no order execution. *Complete.* |
| [coug-receipts](https://github.com/rippere/coug-receipts) | Coug AI Build Challenge 2026 entry. Reads a team's notes and task list and names the three things likely to go wrong this week, each with an owner, a date and a quote from the source. |
| [novacrm](https://github.com/rippere/novacrm) | A CRM that turns Gmail and Slack into a ranked follow-up list; nothing sends without a person's approval. [Live](https://app.riphere.com/); ran a paid pilot with a second Betson department. Code private. |

## Stack

| Area | Tools |
|---|---|
| Languages | Python · TypeScript · JavaScript · SQL · Bash · Rust ([boxwatch](https://github.com/rippere/boxwatch): a systems daemon on NVML and /proc) |
| Backend | FastAPI · Pydantic · SQLAlchemy / Alembic · Celery + Redis · WebSockets |
| Frontend | Next.js · React · Tailwind · Recharts · three.js · plain JS where it has to run offline for years |
| AI / ML | Anthropic SDK · MCP servers · Whisper · sentence-transformers · scikit-learn · LanceDB · pgvector · self-hosted LLM serving (DGX Spark) |
| Data / infra | Postgres · Supabase · Docker · systemd · Azure (Static Web Apps, Entra ID, Container Apps) · Railway · RunPod · Tailscale |
| Testing / delivery | pytest · Playwright · Vitest · GitHub Actions |

## Contact

[riphere.com](https://www.riphere.com) · [LinkedIn](https://www.linkedin.com/in/benjamin-rippere/) · ben@riphere.com
