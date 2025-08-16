# Offer Architect – Roadmap (Backend-First, Demo-Ready V1)

## Objectives
- Build a robust, testable Node.js + Express + PostgreSQL backend that automates the $100M Offers framework using Gemini.
- Persist inputs and generated offer blueprints using JSONB for flexibility.
- Expose clean REST APIs, ready for a decoupled frontend.
- Ship a demo-ready V1 (script + Postman collection) showing end-to-end flow.

## Success Criteria (V1 Demo)
- Start a session, submit guided answers, validate inputs, generate an offer via Gemini, and save/retrieve the result.
- Deterministic prompt builder with structured JSON output (schema validated).
- Database persistence with JSONB and basic metrics capture.
- Postman collection + demo script to walk through the flow.
- Basic observability: request logs, error handling, health checks.

## High-Level Architecture
- API Service: Express + TypeScript, Zod for validation, Pino logger, rate limiting.
- AI Service: Gemini client wrapper + prompt builder + schema validation.
- DB Layer: PostgreSQL with Prisma ORM (or Knex/Drizzle if preferred), JSONB columns.
- Persistence Model: Sessions, Answers, Offers, Metrics (manual tracking to start).

## Data Model (initial)
- users (optional for V1)
  - id (uuid), email (nullable), created_at
- sessions
  - id (uuid), user_id (nullable), status (enum: collecting|ready|generated|archived), created_at, updated_at
- answers
  - id (uuid), session_id (fk), step_key (text), payload (jsonb), is_valid (bool), created_at
- offers
  - id (uuid), session_id (fk), version (int), blueprint (jsonb), model (text), prompt_meta (jsonb), created_at
- metrics (manual tracker)
  - id (uuid), session_id (fk), baseline (jsonb), outcomes (jsonb), notes (text), created_at

Rationale: JSONB enables rapid iteration on question flow and offer structure.

## API Surface (V1)
- GET /health
- POST /v1/sessions             → create session (optionally anonymous)
- GET  /v1/sessions/:id          → session state
- POST /v1/sessions/:id/answers  → submit or update answer { stepKey, payload }
- GET  /v1/sessions/:id/answers  → list answers (for debugging/demo)
- POST /v1/sessions/:id/validate → run validation pass, mark session ready
- POST /v1/sessions/:id/generate → call Gemini, persist offer, return blueprint
- GET  /v1/offers/:id            → fetch generated offer blueprint
- POST /v1/sessions/:id/metrics  → save baseline/outcome metrics (manual)

Auth (V1): none or simple API key header; CORS open for local frontend.

## Validation Logic (essentials)
- Dream Outcome must be specific and quantifiable.
- Perceived Likelihood of Achievement must include proof points.
- Time Delay must articulate fast path or milestones.
- Effort & Sacrifice must include risk reversal/guarantee ideas.
- Cross-field consistency checks (ICP, pains → features → bonuses → guarantee).

## Prompting & Output Schema
- Prompt Builder
  - Context: brief of framework + Value Equation
  - Inputs: normalized, pruned data from answers
  - Task: generate a complete Offer Blueprint
  - Style: concise, concrete, founder-friendly
  - Output: JSON adhering to schema
- Output JSON Schema (Zod)
  - icp: { who, pains[], desires[] }
  - valueEquation: { dreamOutcome, perceivedLikelihood, timeDelay, effortSacrifice }
  - offer: {
      core: { name, outcome, mechanism },
      bonuses: [{ name, outcome, whyItMatters }],
      guarantee: { type, terms, rationale },
      pricing: { price, anchor, paymentOptions },
      riskReversal: { description },
      scarcity: { tactic, copy },
      urgency: { tactic, copy }
    }
  - messaging: { headline, subheadline, elevatorPitch, objectionBusts[] }
  - deployment: { suggestedFunnel, demoScriptOutline }
  - rationale: { whyThisWorks, assumptions[] }

## Gemini Integration
- Model: Gemini 1.5 Flash (fast) or 1.5 Pro (higher quality) via Google Generative AI SDK or REST.
- Config: API key via env (GEMINI_API_KEY), temperature low-moderate.
- Safety: basic content filters; handle quota/errors with retries + fallbacks.
- Validation: Parse + Zod-validate; on failure, auto-repair pass with a correction prompt.

## Tooling & Conventions
- Node 20+, TypeScript, ts-node for dev
- Express, Zod, Pino, Helmet, CORS, express-rate-limit
- Prisma + PostgreSQL, dotenv, esbuild or tsup for build
- Testing: Vitest + Supertest; seed scripts
- Lint/Format: ESLint + Prettier
- DevOps: Docker Compose for Postgres; .env, .env.example

## Milestones & Timeline (hackathon-friendly)
1) Foundation (Day 0–0.5)
   - Repo init, TS/ESLint/Prettier, Pino, error handler
   - Env wiring, Docker Compose (Postgres), Prisma init & migrate
   - Health endpoint, request logging

2) Core Domain (Day 0.5–1)
   - Schemas: sessions, answers, offers, metrics; migrations
   - Session endpoints + answers CRUD
   - Validation service (Zod + rules above)

3) AI Integration (Day 1–1.5)
   - Prompt builder module + schema
   - Gemini client wrapper + retries
   - Generate endpoint + persistence

4) Demo & DX (Day 1.5–2)
   - Postman collection + demo script
   - Seed script for example session inputs
   - Basic unit/integration tests (happy path + schema fail + repair)

5) Polish (Day 2)
   - Rate limits, CORS config, input size guardrails
   - Observability (request ID), structured errors, 1-click run
   - README + quickstart

Stretch (time-permitting)
- OpenAPI spec + Swagger UI
- Minimal web demo stub (HTML) calling APIs
- Basic auth via API key middleware

## Risks & Mitigations
- Model output drift → strict schema + repair pass
- Time constraints → JSONB flexibility, reduce scope, demo-first scripts
- Quota/keys → cache examples, mock AI path for tests
- Generic outputs → deeper inputs + guiding examples in prompt

## Demo Script (happy path)
1) Create session → returns sessionId
2) Submit 6–10 targeted answers (ICP, pains, outcomes, proof, constraints)
3) Validate → status: ready
4) Generate → returns offer JSON (stored)
5) Fetch offer → show structured blueprint + highlight rationale
6) (Optional) Save baseline metrics

## Env & Secrets
- .env
  - DATABASE_URL=postgres://...
  - GEMINI_API_KEY=...
  - PORT=8080
- .env.example included; never commit real keys.

## Deliverables
- Working API service + Dockerized Postgres
- Prisma schema & migrations
- Postman collection (end-to-end)
- README with quickstart and demo steps
- Minimal tests (unit + integration)

## Ways of Working
- Small, verifiable increments; keep endpoints stable
- After each milestone: run tests, update Postman, and README
- Track scope creep; park into backlog

## Backlog (prioritized)
- OpenAPI contract + codegen
- Offer comparison endpoint (A/B variant generation)
- Results tracker integrations (Stripe/Sheets)
- Admin endpoints: list sessions/offers
- Multi-tenant auth (JWT) and RBAC

## Next Actions (after approval)
1) Initialize Node/TS project skeleton + tooling
2) Add Docker Compose + Postgres, Prisma schema + first migration
3) Scaffold endpoints and validation
4) Implement Gemini wrapper + prompt builder
5) Wire generate flow + persistence + tests
