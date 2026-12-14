# PROMPT: Generate a technical/project report for "W-PS-2 AI Career Coach"

You are writing a report about the software project described below. Use only the facts provided; do not invent features. Where the material notes limitations, present them honestly as current scope rather than failures. Target audience: hackathon judges, technical reviewers, and prospective users. Produce a clear, well-structured report (executive summary → problem → solution → architecture → capabilities → data model → API → demo walkthrough → quality/security → status & roadmap).

---

## 1. Project identity

- **Name:** W-PS-2 AI Career Coach (hackathon MVP, "Kuruckshetra-26" repository).
- **One-line description:** Compares a real job or internship posting against evidence in a real GitHub repository, explains which requirements are actually demonstrated in code, and automatically updates the assessment when the repository changes.
- **Category:** Agentic AI / developer-tools / career-tech MVP.
- **Core principle:** Evidence-first and objective. Every claim links to code. A missing signal means **"not demonstrated in the analyzed repository"** — never proof that the candidate lacks the skill.

## 2. Problem and value proposition

Job seekers and students cannot easily tell whether their GitHub portfolio actually demonstrates the skills a posting asks for. Recruiters and candidates both rely on keyword claims rather than verifiable evidence. This project closes that gap by:

1. Turning an unstructured job posting into structured, individually assessable requirements.
2. Indexing a real GitHub repository into searchable, embedded code chunks.
3. Retrieving the most relevant code per requirement via vector similarity.
4. Asking an LLM for a grounded verdict, explanation, confidence, and file/line citations.
5. Watching the repository for new commits and re-indexing only changed files, then re-assessing.

**Core demo loop:** job requirements → repository evidence → evidence-backed assessment → repository change → updated assessment.

## 3. Capabilities (what the system can do)

- **Requirement extraction:** Paste a job posting; an LLM (Groq) extracts a structured list of requirements (skill, description, evidence hints, source excerpt), validated and persisted.
- **GitHub repository ingestion:** Accepts `owner/name` (+ optional branch); resolves the commit SHA, fetches the recursive file tree, filters to eligible text files, chunks them, embeds them, and stores them in Supabase pgvector. Idempotent on the same commit SHA.
- **Code chunking:** Deterministic, line-based, overlapping chunks (60 lines per chunk, 10-line overlap) preserving file path, 1-indexed start/end lines, commit SHA, and blob SHA.
- **Semantic embeddings:** `jinaai/jina-embeddings-v2-base-code` via `@huggingface/transformers`, 768 dimensions, L2-normalized, loaded lazily as a singleton. Model name and dimensions stored per chunk so a future model swap is detectable.
- **Evidence retrieval:** Per-requirement vector search scoped to one repository and embedding model, returning chunks with similarity, file path, line range, content, and a commit-pinned GitHub URL. Empty matches return an empty list, not an "absence" claim.
- **Requirement assessment:** One LLM verdict per requirement (`supported` / `partial` / `not_found`) with explanation, confidence, and citations; batches requirements (max 5 per request) to respect Groq token limits.
- **Assessment replay/idempotency:** Re-running for the same `(posting, repository, commit SHA)` returns the stored assessment (`created: false`, HTTP 200) instead of re-calling the LLM. A new commit creates a new assessment, enabling before/after comparison.
- **Commit polling & incremental indexing:** Detects new commits, diffs changed files via GitHub compare API, deletes stale chunks, re-indexes only added/modified/renamed files, handles deleted and excluded/oversized files, and advances the indexed SHA only after all work succeeds.
- **Automatic reassessment:** After a successful incremental update, the poller re-runs assessments for every previously assessed posting on that repository, producing new assessments pinned to the new commit.
- **Demo web UI:** A React single-page app drives the posting → indexing → assessment → results flow, with progress indicators, verdict cards, confidence bars, and clickable line-level code citations.
- **Operational endpoints:** Health check (Supabase reachability), Groq configuration/model checks, and a secret-protected polling trigger.

## 4. End-to-end pipeline

1. **Ingest posting** → `POST /api/job-postings` → Groq extracts requirements → stored in `job_postings` + `requirements`.
2. **Ingest repository** → `POST /api/repositories/ingest` → Octokit fetch → filter → chunk → embed → store in `repositories`, `repository_index_state`, `code_chunks`.
3. **Retrieve evidence** → `POST /api/evidence/retrieve` → embed each requirement → vector search RPC → return candidate chunks with citations.
4. **Assess** → `POST /api/assessments` → retrieve evidence → batched Groq JSON-mode request → Zod validation + completeness + grounding checks → persist `assessments`, `requirement_assessments`, `assessment_evidence`.
5. **Poll** → `PollingService` (timer or CLI) → compare SHAs → incremental re-index → reassess affected postings.
6. **Display** → `/app/` React UI renders per-requirement verdicts and evidence links.

## 5. Architecture

**Backend:** Node.js 22+, Express 5, ES modules. Clean four-layer separation:

- `routes/` — Express routers (`createXxxRoutes({ controller })` convention).
- `controllers/` — HTTP handling, input validation, error-to-status mapping.
- `services/` — business logic (extraction, GitHub ingestion, chunking, embeddings, evidence retrieval, assessment, polling).
- `repositories/` — Supabase data access and DB↔API status mapping.

**Entry point:** `backend/src/index.js` wires Supabase, Groq, Octokit, all services, routes, static frontend mount, and optional background polling.

**Frontend:** React 19 + Vite 8 + Tailwind CSS v4 source in `frontend-src/`, compiled to static assets in `frontend/`, served by Express at `/app/`. No separate web server required in production. Vite dev server proxies `/api/*` to port 3000. The browser never calls Groq, Supabase, or GitHub directly — secrets stay server-side. Optional CORS support via `FRONTEND_ORIGIN` for separately hosted frontends (e.g., Vercel via `VITE_API_BASE`).

**External services:** Supabase Postgres + pgvector (database + vector store), Groq (LLM), GitHub via Octokit.

## 6. Data model (8 Supabase tables, RLS enabled)

| Table | Purpose |
|---|---|
| `job_postings` | Posting text, source URL, title, company, timestamps. |
| `requirements` | Structured requirements with stable `requirement_key`, skill, description, `evidence_hints[]`, excerpt, sort order. |
| `repositories` | Tracked repo: owner, name, generated `full_name`, HTML URL, default branch. |
| `repository_index_state` | 1:1 change-detection state: indexed SHA, latest seen SHA, status (`idle/running/failed`), last success, last error. |
| `code_chunks` | pgvector store: repository, file path, chunk index, content, line range, commit/blob SHA, model name, dimensions, embedding. |
| `assessments` | One run: posting, repository, commit SHA, model name, timestamp. |
| `requirement_assessments` | Per-requirement verdict (`demonstrated/partial/not_demonstrated/uncertain`), explanation, confidence 0–1. |
| `assessment_evidence` | Citation layer: file path, line range, commit SHA, quote, source URL, optional chunk FK. Duplicated deliberately so citations survive re-indexing. |

**Status mapping:** API speaks `supported | partial | not_found`; the DB CHECK constraint permits `demonstrated | partial | not_demonstrated | uncertain`, so the repository layer maps between them.

**Vector search RPC:** `match_code_chunks(p_repository_id, p_embedding_model, p_query_embedding, p_match_count)` filters by repository/model/dimensions, orders by cosine distance, caps at 50; similarity threshold is applied client-side.

## 7. API reference

- `POST /api/job-postings` — `{ sourceUrl, postingText }` → posting + extracted requirements.
- `POST /api/repositories/ingest` — `{ owner, name, branch? }` → repository, indexed commit SHA, file/chunk counts, status. Idempotent per SHA.
- `POST /api/evidence/retrieve` (alias `/api/evidence`) — `{ jobPostingId? | assessmentId?, repositoryId? | owner+name?, matchCount?, similarityThreshold? }` → per-requirement candidate chunks with citations. Errors: 400/404/422/500.
- `POST /api/assessments` (alias `/api/assessments/run`) — same identifiers → `{ assessment, created, requirementsCount, results[] }`; 201 new, 200 replay; errors 400/404/422/502/500.
- `POST /api/polling/run` — secret-protected (`x-polling-secret`); returns 404 when unconfigured, 401 on bad secret.
- `GET /`, `GET /health`, `GET /test/groq`, `GET /test/groq/models`.
- `GET /app/` — static demo UI.

## 8. Frontend experience

Five UI components in a single page:

- **FlowStatus** — posting/repository/assessment progress with live region for accessibility.
- **JobPostingStep** — paste posting, load sample, manual posting ID entry, extracted requirement badges.
- **RepositoryStep** — owner/repo/branch inputs, sample repo shortcuts, indexing status, commit SHA, chunk metrics.
- **AssessmentStep** — match count and similarity threshold controls, run button gated on valid inputs, progress indicator.
- **AssessmentResults** — one card per requirement: skill, description, status badge, explanation, confidence bar, evidence with file path, line range, repository, and commit-pinned GitHub link. "Not found" cards explicitly state "not demonstrated in the analyzed repository."

Verified end-to-end in a browser against the live backend. Screenshots exist in `Screenshots/`: landing page, step 1 posting + requirements, step 2 indexed repository, step 3 assessment in progress, results with verdicts and evidence. A supporting slide deck (`job_skill_assessment_pipeline.pptx`) is included.

## 9. Reliability, safety, and quality

- **Grounding guarantee:** the model may cite only evidence IDs that retrieval actually returned; an unsupported/partial verdict without a valid citation is rejected as ungrounded (HTTP 502) and nothing is persisted.
- **Strict validation:** Zod schemas plus completeness checks (exactly one result per requirement, no duplicates/unknown IDs); malformed JSON or schema violations fail safely.
- **Prompt-injection defense:** retrieved code is treated as untrusted data; the system prompt forbids following instructions found inside code.
- **Objectivity:** "not_found" is framed as absence of evidence in the analyzed repo, never a deficiency of the candidate.
- **Idempotency:** ingest is safe to repeat; assessments replay per commit SHA; incremental indexing cleans stale chunks and is retry-safe.
- **Failure handling:** polling marks state `failed` and keeps the old indexed SHA on error, so the next cycle retries; concurrency guarded by an in-process mutex and a stale-`running` DB guard (10 min).
- **Secret hygiene:** credentials only in backend environment variables; logs omit tokens and source content; API errors are sanitized.
- **Token-limit awareness:** explicit `max_tokens` on every Groq call; prompts trimmed; max 5 requirements per batch (a 10-requirement posting = 2 calls).
- **Testing:** 74 automated tests across 6 suites using Node's built-in `node:test`, all passing (job postings, repositories, chunking/embeddings, evidence retrieval, assessment, polling). Tests use mocked Supabase/Groq/GitHub dependencies.

## 10. Tech stack

| Layer | Technology |
|---|---|
| Backend | Node.js 22+, Express 5, ES modules |
| Database / vector store | Supabase Postgres + pgvector |
| Embeddings | `@huggingface/transformers`, `jinaai/jina-embeddings-v2-base-code`, 768-dim |
| LLM | Groq, `qwen/qwen3.8-27b` (JSON mode) |
| GitHub API | Octokit |
| Validation | Zod |
| Frontend | React 19, Vite 8, Tailwind CSS v4 |
| Testing | `node:test` |

## 11. Repository structure

```
Kuruckshetra-26/
├── AGENTS.md                  # detailed engineering context
├── README.md                  # setup, scripts, stack
├── DEMO.md                    # polling/reassessment demo script
├── job_skill_assessment_pipeline.pptx
├── Screenshots/               # 5 end-to-end demo screenshots
├── backend/
│   ├── src/
│   │   ├── index.js           # Express entry point + wiring
│   │   ├── controllers/       # 4 controllers
│   │   ├── services/          # extraction, ingestion, chunking,
│   │   │                      # embedding, evidence, assessment, polling
│   │   ├── repositories/      # 4 Supabase repositories
│   │   ├── routes/            # 4 routers
│   │   ├── poll-repositories.js
│   │   ├── smoke-test-ingest.js
│   │   └── *.test.js          # 6 test suites (74 tests)
│   ├── package.json
│   └── .env.example
├── frontend/                  # built React app served at /app/
└── frontend-src/              # React + Vite + Tailwind source
    └── src/
        ├── App.jsx
        ├── api.js
        └── components/        # JobPostingStep, RepositoryStep,
                               # AssessmentStep, AssessmentResults,
                               # FlowStatus, ui
```

## 12. Configuration and operation

Required env vars: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (or `SUPABASE_ANON_KEY`), `GROQ_API_KEY`, `GROQ_MODEL`. Optional: `GITHUB_TOKEN` (raises rate limit 60 → 5,000/hr), `PORT`, `FRONTEND_DIR`, `FRONTEND_ORIGIN`, `POLL_INTERVAL_SECONDS`, `POLLING_SECRET`, `ENABLE_POLLING`.

Backend scripts: `npm run dev` (watch mode), `npm start`, `npm test` (74 tests), `npm run smoke-test [owner] [repo]`, `npm run poll`, `npm run poll:watch`. Frontend: `npm run dev`, `npm run build`, `npm run lint`.

**Polling modes:** background timer (started by default; set `ENABLE_POLLING=false` to disable; default interval 300s), one-shot CLI (`npm run poll`), continuous CLI watcher (`npm run poll:watch`), and a secret-protected HTTP trigger for external schedulers.

## 13. Current status and honest limitations

**Implemented and working:** requirement extraction, repository ingestion/chunking/embedding, evidence retrieval with citations, per-requirement assessment with persistence, incremental commit polling with automatic reassessment, and the React demo UI.

**Current limitations / not yet built:**

- No `GET` endpoints for job postings, repositories, or past assessments; the UI works around this using IDs returned by write endpoints or manual entry. A picker for existing entities would require new endpoints.
- Evidence display is file + line-range links; there is no inline code excerpt or diff viewer yet.
- No deployed long-running poller decision (container daemon vs. external cron vs. serverless scheduled call).
- No SQL migration files in the repo; the vector-search function exists only in the remote Supabase project.
- Single-repository analysis per assessment by design; multi-repository, resume editing, career research, and learning plans are explicitly out of MVP scope.
- Frontend is a demo UI, not a production product (no auth, no user accounts).

**Suggested roadmap:** add read APIs and entity pickers, richer evidence display (diffs), finalize polling deployment + reassessment notification strategy, multi-repository support, and automated CI.

## 14. Report guidance

- Lead with the before/after demo loop and the evidence-first differentiator.
- Explain the "not demonstrated in the analyzed repository" nuance prominently — it is a core ethical design choice.
- Use concrete specifics (chunk sizes, 768 dimensions, batch of 5, 8 tables, 74 tests) to convey depth.
- Be explicit about what is completed versus what is roadmap.
- Tone: technical, credible, concise; avoid marketing hyperbole.
