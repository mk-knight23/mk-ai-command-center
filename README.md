# MK AI Command Center

**A self-hosted, 24/7 AI agent orchestration platform — durable jobs, multi-LLM routing, approvals, and a Telegram control plane.**

A TypeScript pnpm monorepo that runs a long-lived worker process and a Next.js dashboard on a single machine. Built to answer one question properly: *what does it take to run AI automation continuously, survive restarts, and stay auditable?*

Not a chatbot wrapper. The interesting parts are the queue, the provider router, and the failure semantics.

---

## Who built this

[Kazi Musharraf](https://mkazi.live) — AI engineer, India. Formerly Project Engineer at Wipro Technologies (2022–2025). Works on AI agents, LLM applications, developer tooling and automation.

## Architecture

```
                        ┌──────────────────────────────┐
        Browser ───────▶│  apps/web  (Next.js)         │
                        │  dashboard · REST API · SSE   │
                        └───────────────┬──────────────┘
                                        │  Drizzle
                        ┌───────────────▼──────────────┐
                        │  packages/db  (SQLite, WAL)  │
                        │  tasks · queue · sessions    │
                        │  events · audit · usage      │
                        └───────────────┬──────────────┘
                                        │  claim / lease
                        ┌───────────────▼──────────────┐
   Telegram ◀──poll──── │  apps/worker  (Node)         │
                        │  queue consumer · scheduler   │
                        │  grammY bot · approvals       │
                        └───────────────┬──────────────┘
                                        │
                        ┌───────────────▼──────────────┐
                        │  packages/ai-gateway         │
                        │  OpenAI · Gemini · Groq      │
                        │  Anthropic · Ollama          │
                        │  DeepSeek · Qwen · GLM·mock  │
                        └──────────────────────────────┘
```

| Path | Responsibility |
|---|---|
| `apps/web` | Next.js dashboard, REST API, SSE event stream |
| `apps/worker` | Queue consumer, scheduler, Telegram bot, approvals |
| `packages/ai-gateway` | Provider-agnostic LLM routing |
| `packages/core` | Pure domain logic, no I/O |
| `packages/db` | Drizzle schema + repositories + migrations |
| `packages/shared` | Shared contracts and types |
| `docs/architecture/` | Architecture Decision Records |

## Engineering decisions worth reading

These are recorded as ADRs in `docs/architecture/`. The short version:

**Durable queue on SQLite, not Redis.** Jobs are rows claimed inside immediate transactions (`UPDATE … WHERE`), with leases, expiry, heartbeats, bounded retries with exponential backoff, and a dead-letter state. No Redis, no BullMQ, no extra process to operate. The queue interface is isolated behind an abstraction so a Redis implementation can be dropped in without touching worker logic.

**Schema written Postgres-compatible.** SQLite (WAL mode) is the dev and single-machine store; column types and constraints avoid SQLite-only features so the production path is "swap the driver, regenerate migrations" rather than "rewrite the domain layer".

**AI gateway over raw `fetch`, no provider SDKs.** Thin adapters for OpenAI, Gemini, Groq, Anthropic, Ollama and OpenAI-compatible Chinese open-weight providers (DeepSeek, Qwen, GLM), plus a deterministic `mock` provider for tests and offline development. Routing includes circuit breaking, fallback chains, per-provider budgets and usage accounting. Avoiding SDKs keeps the router unit-testable and immune to version drift.

**First-party auth, no third-party identity provider.** scrypt-hashed passwords, httpOnly secure session cookies, a server-side session table with revocation, and login rate limiting. Single-owner deployment today; a roles table exists for future members.

**SSE instead of WebSockets** for live dashboard updates, fed by the event/audit tables with a polling fallback — simpler through proxies for this deployment shape.

**Telegram over long-polling** via grammY, so no public inbound URL is required. The bot stays disabled unless `TELEGRAM_BOT_TOKEN` is set, and a chat allowlist is enforced.

## Stack

TypeScript · Node.js · Next.js · React · Drizzle ORM · SQLite (WAL) · grammY · Zod · Docker · GitHub Actions

## Getting started

```bash
pnpm install
cp .env.example .env          # then fill values
pnpm db:migrate && pnpm db:seed
pnpm dev                      # web + worker
```

Requires Node 24+ and pnpm 11. Generate `AUTH_SECRET` with `openssl rand -hex 32`.

Set only the provider keys you actually have — unset providers stay disabled. With no keys at all, `AI_DEFAULT_PROVIDER=mock` gives a deterministic offline provider so the whole system runs end to end without spending anything.

### Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Run web + worker together |
| `pnpm build` | Build all workspaces |
| `pnpm typecheck` | TypeScript across the monorepo |
| `pnpm test` | Test suites (13 test files) |
| `pnpm db:generate` / `db:migrate` / `db:seed` | Drizzle migrations and owner seed |
| `pnpm lint` | Lint |

### Docker

```bash
docker compose up --build
```

A multi-stage image builds the web app and can run either the web server (default) or the 24/7 worker.

## Status — read this before judging it

- **No public deployment.** This runs locally and via Docker; there is no hosted demo and no claim of production users, revenue or scale. `README` claims stop where the evidence does.
- **Single-owner by design.** Multi-user roles exist in schema but are not validated in anger.
- **CI is configured** (`typecheck` + `test` on push and PR). Locally: `pnpm typecheck` is clean across all six workspace projects and `pnpm test` runs **88 passing tests** across six packages.
- pnpm 11 blocks install scripts by default, so `allowBuilds` in `pnpm-workspace.yaml` pins the native modules (`better-sqlite3`, `esbuild`, `sharp`). Without that, `pnpm install` exits non-zero with `ERR_PNPM_IGNORED_BUILDS` before typecheck ever runs.
- **Maturity:** the architecture and failure semantics are complete; the product surface is deliberately small.

## Why it exists

Most "AI automation" projects are a prompt plus a cron job. This one exists to work through the unglamorous parts: what happens when the process dies mid-job, when a model provider returns 429, when a human needs to approve an irreversible action, and how you prove afterwards what the system actually did.

Every autonomous action writes to an event/audit table, so the dashboard can answer "what did it do, when, and on whose approval".

## License

MIT — see [LICENSE](LICENSE).

## Contact

- Portfolio — https://mkazi.live
- AI engineering — https://devtools.mkazi.live
- GitHub — https://github.com/mk-knight23
- LinkedIn — https://www.linkedin.com/in/kazi-musharraf-0674871a4
