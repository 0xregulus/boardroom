# Boardroom: Enough Thinking.

**A multi-agent decision-review engine: a panel of LLM "executives" (CEO, CFO, CTO, Compliance, plus optional red-team personas) reviews a strategy proposal, scores it, and gates it as Approved, Challenged or Blocked.**

![Boardroom home](docs/images/home.png)

## What it does and why

Strategy and investment proposals often go ahead on one person's optimism. Boardroom turns a written proposal into a structured, repeatable review:

1. **Draft (the Forge).** You write the strategy in a structured editor. A Socratic assistant (`/api/socratic/*`) points out logic gaps and suggests research.
2. **Research.** When a provider is configured, external evidence is pulled from Tavily, Jina or Perplexity.
3. **Review (the Arena).** Each agent reviews the proposal through its own prompt and returns strict JSON (score, blockers, required revisions). Agents can then run interaction rounds where they respond to each other.
4. **Score.** The workflow computes a **Decision Quality Score (DQS)**: weighted agent scores (CEO 0.30, CFO 0.25, CTO 0.25, Compliance 0.20), adjusted for dissent and low confidence, and blended with a hygiene check (75% substance, 25% hygiene). A Monte Carlo risk simulation runs when investment and projected-benefit inputs are present.
5. **Gate.** A chairperson synthesis is produced and the decision is gated `Approved`, `Challenged` or `Blocked`. Approved decisions get a generated PRD.
6. **Persist.** Runs, reviews, synthesis and PRDs are stored in PostgreSQL. A portfolio view shows run history and aggregate insights.

Red Team mode adds adversarial reviewers whose "risk pills" must be mitigated. Each mitigation is checked by an LLM substance validator (`POST /api/socratic/validate-substance`) before it is accepted.

The UI centers on **DecisionPulse2D**, an SVG "nucleus" whose shape is driven by each agent's weight and stance, so dissent is visible at a glance.

| Low DQS | High DQS |
| --- | --- |
| ![Low DQS Nucleus](docs/assets/nucleus/low-dqs-nucleus.svg) | ![High DQS Nucleus](docs/assets/nucleus/high-dqs-nucleus.svg) |

## Architecture

```mermaid
flowchart LR
    UI["Next.js UI<br/>(pages/index.tsx, src/features/boardroom)"]
    API["API routes<br/>(pages/api/*)"]
    WF["Decision workflow<br/>(src/workflow)"]
    AG["Agents + prompts<br/>(src/agents, src/prompts)"]
    LLM["LLM client with failover<br/>OpenAI / Anthropic / Mistral / Meta"]
    RS["Research clients<br/>Tavily / Jina / Perplexity"]
    DB[("PostgreSQL<br/>(src/store/postgres)")]
    SEC["Security layer<br/>request guards, rate limits, redaction"]

    UI -- "fetch + SSE stream" --> API
    API --> SEC
    API --> WF
    WF --> AG --> LLM
    WF --> RS
    WF --> DB
    API --> DB
```

The workflow pipeline (`src/workflow/decision_workflow.ts`) runs in order: build decision state → market intelligence → executive reviews → interaction rounds → evidence verification → DQS → synthesis → gate → PRD (if approved) → persist. `POST /api/workflow/run` streams progress to the UI as Server-Sent Events.

Other details:
- **Provider failover:** if the selected LLM provider fails, the client tries the other configured providers in turn (`src/config/llm_providers.ts`).
- **Decision memory:** past decisions are embedded (OpenAI `text-embedding-3-small`, or a local hash embedding as a fallback) and retrieved as context for new runs (`src/memory`).
- **Offline mode:** `BOARDROOM_OFFLINE_MODE=true` mocks all external provider calls, so the full UI and workflow can run without API keys or token spend (`src/offline`).
- **Security:** sensitive endpoints accept only loopback callers or requests carrying `BOARDROOM_ADMIN_KEY`; also rate limiting (Postgres or in-memory), optional approval keys for bulk runs and external research, output redaction, plus `security:audit` / `security:doctor` CLI checks (`src/security`).

## Tech stack

- **App:** Next.js 15 (Pages Router), React 19, TypeScript
- **Visuals:** custom SVG, three.js / @react-three/fiber
- **LLMs:** OpenAI SDK (also used for OpenAI-compatible Mistral and Meta endpoints); Anthropic through its HTTP API
- **Validation:** Zod schemas for agent outputs
- **Data:** PostgreSQL 16 (`pg`), Docker Compose for local development
- **Testing:** Vitest (unit/API), Playwright (e2e), ESLint, `tsc --noEmit`

## Run locally

**Prerequisites:** Node.js 20+, npm, and either Docker (for the bundled Postgres) or your own PostgreSQL.

### One-command start

```bash
npm run local:start:demo   # starts Postgres in Docker, creates .env, installs deps, seeds demo data, runs the dev server
npm run local:start        # same, with no seed data
npm run local:start:fresh  # same, but resets data tables first
```

On macOS you can also double-click `Start-Boardroom.command`. The script asks for an OpenAI key if `.env` has no provider key. Step-by-step guide for non-technical users: [docs/non-technical-local-run.md](docs/non-technical-local-run.md).

### Manual start

```bash
npm install
cp .env.example .env          # then fill in the values you need
docker compose up -d postgres # or point POSTGRES_URL at your own database
npm run db:seed -- --reset    # optional demo data (npm run db:reset clears it)
npm run dev                   # http://localhost:3000
npm run dev -- --offline      # same, with all external calls mocked (no keys needed)
```

### Environment variables

See [`.env.example`](.env.example) and [docs/setup.md](docs/setup.md) for the full list.

- Required: `POSTGRES_URL`, and at least one of `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `MISTRAL_API_KEY`, `META_API_KEY` (unless you use offline mode)
- Model defaults: `BOARDROOM_PROVIDER`, `BOARDROOM_MODEL`
- Research (optional): `BOARDROOM_RESEARCH_PROVIDER`, `TAVILY_API_KEY`, `JINA_API_KEY`, `PERPLEXITY_API_KEY`
- Offline mode: `BOARDROOM_OFFLINE_MODE`
- Access and policy: `BOARDROOM_ADMIN_KEY`, `BOARDROOM_RUN_APPROVAL_KEY`, `BOARDROOM_REQUIRE_*_APPROVAL`, `BOARDROOM_MAX_BULK_RUN_DECISIONS`, `BOARDROOM_TRUST_PROXY`, `BOARDROOM_RATE_LIMIT_BACKEND`

### Tests and checks

```bash
npm test              # Vitest unit + API tests
npm run test:coverage
npm run test:e2e      # Playwright, starts the dev server itself
npm run lint
npm run typecheck
npm run security:audit
npm run security:doctor
```

## Project structure

```
pages/                 Next.js UI entry (index.tsx) and API routes (api/workflow, api/strategies, api/socratic, api/research, ...)
src/agents/            Agent base class, prompt building, JSON output parsing
src/config/            Default agent profiles and LLM provider settings
src/features/boardroom UI components and hooks (Forge, Arena, nucleus, reports, portfolio)
src/llm/               Provider clients, registry, failover, offline client
src/memory/            Embeddings, decision retrieval, outcome feedback
src/research/          Tavily / Jina / Perplexity clients
src/schemas/           Zod schemas for reviews, synthesis, PRD, snapshots
src/security/          Request guards, workflow policy, redaction, audit/doctor CLI
src/store/postgres/    Schema, queries, rate limits, workflow run storage
src/workflow/          Decision pipeline, scoring (DQS), hygiene, gates, risk simulation, PRD
scripts/               Dev/start scripts and DB seeding
tests/                 Vitest suites by module, Playwright specs in tests/e2e
docs/                  Architecture, API, data model, agent guide, walkthrough
```

## Documentation

- Scoring and integrity model: [docs/architecture.md](docs/architecture.md)
- Agent personas: [docs/guide_agents.md](docs/guide_agents.md)
- API contract: [docs/api.md](docs/api.md)
- Data model: [docs/data-model.md](docs/data-model.md)
- Guided walkthrough: [docs/walkthrough.md](docs/walkthrough.md)
- Documentation index: [docs/README.md](docs/README.md)

## Limitations and next steps

- Built for local, single-tenant use. There is no user authentication; sensitive endpoints are limited to loopback or an admin key.
- Scores and gates come from LLM judgments, so results vary by model and run. The DQS is a structured heuristic, not a validated predictor of outcomes.
- The provider model lists in `src/config/llm_providers.ts` are fixed and need manual updates as vendors release new models.
- There is no CI pipeline in the repo yet. Lint and typecheck run through a local pre-commit hook (`.githooks/pre-commit`).
- `scripts/workflow.ts` imports `src/runner`, which is not in the repo, so there is no working CLI runner yet. Workflows run through the UI or `POST /api/workflow/run`.
