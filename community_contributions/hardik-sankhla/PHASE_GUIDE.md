# UnderCover Phase Guide — Ed Donner's "AI FDE" course, 15 days / 3 weeks

This file is your structured study and build plan for the `undercover` repo. It turns the course's README, AGENTS.md, the per-week guides (`guides/for_agents/AGENT_GUIDE_WEEK{1,2,3}.md`), `setup/INSTRUCTIONS.md`, `docs/PROCESS.md` and every product brief in `labs/` into one sequential checklist: what to read, which files to open, which labs to run, which brief to copy into `docs/`, which plan file to write, the per-phase checkpoints, and the git checkpoints (branches) for each day.

Work through it top to bottom. Do not jump into `backend/` or `agent/` before Day 3 — the first two days are labs and setup only.

---

## 0. Before Day 1 — orientation and setup

**Where you are:** on branch `main`, clean tree. `main` = the starting point: setup, labs, guides, data, and the product's documents and skeleton *before* the Week 1 Day 3 build. All 15 day branches exist on `origin` (`week1day3-end` … `week3day5-end`).

**Read first (in full, in this order):**
1. `README.md` — the whole course, every day, every branch
2. `AGENTS.md` — how you and the coding agent build, the docs-first rule, the folder map
3. `setup/INSTRUCTIONS.md` — tool installs, clone, `.env`, coding agent, Playwright MCP
4. `docs/SPEC.md`, `docs/TECH_STACK.md`, `docs/CODE_STANDARDS.md`, `docs/PROCESS.md`, `docs/BRAND.md`, `docs/STATUS.md` — the product's own documents (the "customer requirements")

**Setup checklist (Week 1 Day 1, `setup/INSTRUCTIONS.md`):**
- [ ] VS Code + Git + Node v24+ + uv installed; `git --version`, `node --version`, `npm --version`, `uv --version` all print
- [ ] VS Code extensions: Python (Microsoft), Jupyter (Microsoft)
- [ ] Repo cloned at `/mnt/Storage/workspace/fde-playground/undercover` (already done — you are in it)
- [ ] `uv sync` run at repo root → creates `.venv`
- [ ] `.env` created at repo root with `OPENROUTER_API_KEY=sk-or-v1-…` (never commit it; it is not in git)
- [ ] `setup/setup.ipynb` opened with the `.venv` kernel
- [ ] Coding agent installed (Claude Code, Codex, or OpenCode — OpenCode Zen is the free route)
- [ ] `npm install` at repo root (Week 1 Day 3 step: dashboard packages, pre-commit hook, Playwright Chromium)
- [ ] Playwright MCP server added to your coding agent (see `setup/INSTRUCTIONS.md`, "Add the Playwright MCP server")

**Key commands (learn these now, use them every day):**
| Command | What it does |
|---|---|
| `uv sync` | install Python deps into `.venv` (always `uv run`, never `python3`) |
| `npm install` | install Node deps + pre-commit hook + Playwright browsers |
| `npm run dev` | start backend + dashboard (+ agent service from Week 2 Day 3, context layer from Week 3 Day 3) |
| `npm run check` | ruff + pyright + pytest@80% + ESLint + Prettier + tsc + vitest@80% + Playwright |
| `uv run -m agent` | work the whole waiting claim queue |
| `uv run -m agent CLM-1001` | work one claim |
| `uv run -m backend.seed` | reseed the SQLite queue (tests only; until Week 2 Day 3) |
| `npm run seed` | reseed Supabase (from Week 2 Day 3) |
| `uv run monitor.py` | show AWS spend (Week 3) |

**Hard rules (`docs/PROCESS.md`):** never `git commit --no-verify`; never push; tests never call a model (use a stub model); never open `data/evals/` unless asked; keep `docs/STATUS.md` up to date; every `package.json` script must be a `uv run` command or a `.mjs` file (Windows-safe); commit each change after checking it; `npm run check` before handing work over.

**Free route:** set `MODEL_NAME=openrouter/free` in `.env` (most labs have a `*free.ipynb` twin; Week 3 uses Render instead of AWS — see `guides/for_agents/AGENT_GUIDE_FREE.md`). API cost target: about $10 typical, $0 on the free route.

---

## How every build day works (the two-step process)

From `docs/PROCESS.md` and `AGENTS.md`:

1. **Plan step** — "Please plan <the work>" → write `docs/PLAN.md` (pilot) or `docs/PLAN_<NAME>.md` (later builds), with 5–6 phases, each phase having verifiable checkbox success criteria (tests that pass, commands and output, API responses, browser pages checked via the Playwright MCP server). Write no code. Stop and review the plan.
2. **Implement step** — "Please implement the plan for <the work>" → build the phases in order. For each phase: build it with tests → check every success criterion and fix failures → tick the criteria off in the plan file → update `docs/STATUS.md` → commit. When the last phase is done, run `npm run check` and report.

**Branch strategy:**
- Work on `main` with your own build, or checkout Ed's day branches for reference: `git checkout week1day5-start` (his build so far, brief in `docs/`) / `week1day5-end` (his build at end of day).
- Always `git fetch` first if a branch is missing. Commit your own work before switching branches (`.env` stays — it is not in git). After switching: `uv sync` and `npm install`; read `docs/STATUS.md` on that branch for how to run it.
- Use `git checkout`, never `git switch`.

---

## Week 1 — Become an AI Engineer

### Day 1: Path to FDE
**Goal:** understand what an FDE is; run the first agent from first principles; finish environment setup.

- Read: `README.md` "Week 1 Day 1"; `guides/for_agents/AGENT_GUIDE_WEEK1.md` (Day 1 section)
- Lab: `setup/setup.ipynb` (the local version of the Colab opener "Instant gratification") — builds an agent from plain OpenAI SDK calls to `openrouter/free`, one tool `read_web_page`, a loop of up to 25 steps, solving the maze at `maze.edwarddonner.com`
- Checkpoints:
  - [ ] `setup/setup.ipynb` runs end to end on the `.venv` kernel (run from the top; a `NameError` usually means a skipped cell)
  - [ ] `.env` has `OPENROUTER_API_KEY`; free-model privacy switches checked at openrouter.ai/settings/privacy
  - [ ] All four version checks print (`git`, `node`, `npm`, `uv`)
- Files touched: none in the product; this is setup + lab only.

### Day 2: Frontier LLMs & Agents
**Goal:** see that an agent is not always the answer; compare models on a claims task.

- Read: `AGENT_GUIDE_WEEK1.md` Day 2
- Lab: `labs/week1day2.ipynb` (paid, a few cents of OpenRouter credit) or `labs/week1day2free.ipynb` (free models)
  - Explore the 25 claims and handlers' decisions; decide claims with structured outputs (`ClaimDecision`: rationale before decision and payout) on GPT-6 Luna and Gemini 3.5 Flash Lite
  - Same job as a LangChain `create_agent` agent with tools `get_policy` and `record_decision`
- Assignment (do it): find the cheapest model that gets ≥15 of 25 claims right with the agent; on free route try a model whose ID ends in `:free`
- Checkpoints:
  - [ ] Lab runs; you can explain why the agent took longer, cost more, and did no better than a single call
  - [ ] You know the five "manual" claims will fail here (they need `data/claims_manual.md`, which this lab lacks)
- Files touched: `labs/week1day2.ipynb` (or `…free.ipynb`) — lab only, no product change.

### Day 3: Coding Agents & ADLC — BUILD: the pilot
**Goal:** build the whole UnderCover pilot (backend, dashboard, first agent) from `docs/SPEC.md`.

- Read: `docs/SPEC.md` (this IS the brief today), `AGENT_GUIDE_WEEK1.md` Day 3, `docs/PROCESS.md`
- Workflow:
  1. "Please plan the pilot" → write `docs/PLAN.md` (6 phases, checkboxes each)
  2. Review plan → "Please implement the plan for the pilot"
  3. Build phase by phase; per phase: build + tests → verify criteria → tick → update `docs/STATUS.md` → commit
  4. Finish: `npm run check`, report
- What the pilot adds (`AGENTS.md`): FastAPI + SQLite backend, React dashboard (queue, claim pages, agent's steps), LangChain agent whose tools call the backend API; `uv run -m agent` works the queue; `uv run -m agent CLM-1001` works one claim
- Commands: `npm install` (done once), `npm run dev` (dashboard at `localhost:5173`), `uv run -m agent`, `uv run -m backend.seed`, `npm run check`
- Checkpoints (`docs/STATUS.md` on `week1day3-end`):
  - [ ] `GET /api/health` returns `{"status":"ok"}`
  - [ ] Dashboard shows the claims queue with each claim's state
  - [ ] Claim page shows the agent's decision and reasons, step by step
  - [ ] `uv run -m agent CLM-1001` decides one claim end to end
  - [ ] `npm run check` is green
- Reference branch: `git checkout week1day3-end` (Ed's pilot — read-only reference while building, see `AGENTS.md`)

### Day 4: Open-Source, Local, Token Cost
**Goal:** compare open-weight and local models on cost, accuracy, speed; no product build today.

- Lab: `labs/week1day4.ipynb` (six open-weight on OpenRouter + three local on Ollama), `week1day4free.ipynb` (`openrouter/free`), `week1day4cpu.ipynb` (smaller local models, no GPU)
- Checkpoints:
  - [ ] You can read a Pareto-frontier chart of accuracy vs cost vs time
  - [ ] You know approving every claim ≈ 60% decision accuracy (compare against the *decision* score, not the stricter one)
- Files touched: lab notebooks only. Product build is set aside today.

### Day 5: Harness Engineering — BUILD: the agent's harness
**Goal:** move from prompt engineering to harness engineering; the agent organizes its own work.

- Read: `labs/week1day5_product_HARNESS.md` → copy to `docs/HARNESS.md`; `AGENT_GUIDE_WEEK1.md` Day 5
- Labs: `labs/week1day5_lab1.ipynb` (Claude Agent SDK, `ANTHROPIC_API_KEY`; watch-only without a key), `labs/week1day5_lab2.ipynb` / `week1day5_lab2free.ipynb` (Deep Agents)
- Build (HARNESS): `docs/HARNESS.md` → `docs/PLAN_HARNESS.md` → implement (5–6 phases)
- What it adds: queue agent keeps a to-do list shown on the dashboard; `work_claim` helper works each claim in a fresh context and reports one line; tools search and read sections of the policy wording and claims manual; `uv run -m agent --cap 5` works five claims; a failed claim goes back in the queue, a second failure leaves it for a handler; keep `referral`, `left_for_handler` (two failed attempts), and `waiting_for_sign_off` apart
- Checkpoints ("what done looks like"):
  - [ ] `npm run check` green, tests on a stub model for: to-do list stored and shown, cap on a run, failed claim does not stop the run, failed claim goes back and is retried, claim failing twice left for a handler, check for missed claims
  - [ ] After reseeding, a 5-claim capped run works five claims alone; dashboard shows the to-do list filling and being ticked off, each claim's steps including sections read; other claims stay waiting
  - [ ] `docs/SPEC.md`, `docs/TECH_STACK.md`, `docs/STATUS.md` updated to describe the harness product
- Reference branches: `week1day5-start` / `week1day5-end` (Ed's notes at `docs/HUMAN_REVIEW_HARNESS.md` on the end branch — messy prompts/refactor lesson)

**End of Week 1 milestone:** a working pilot with a harness. Assignment: take it in a direction of your own (local models, a problem from work) and share as a PR — see `guides/for_agents/AGENT_GIT_GUIDE.md` (`community_contributions/<name>/PILOT.md`).

---

## Week 2 — Become an AI Architect

### Day 1: Agent Architecture, Evals, Observability
**Goal:** measure before you automate; traces and scores in Langfuse.

- Read: `AGENT_GUIDE_WEEK2.md` Day 1
- Lab: `labs/week2day1.ipynb` / `week2day1free.ipynb` — the 25 harder claims (CLM-1201–1225, long item lists, deductibles, other-insurer payments); trace the Rome burglary (CLM-1203) in Langfuse; score a baseline; add the Python payout tool `calculate_payout` (from `labs/week2day1_payout.py`) and compare experiments
- Checkpoints:
  - [ ] Free Langfuse Cloud account; its three keys in `.env`
  - [ ] You can explain: wrong decisions/amounts fell from 36 to 8 of 75 across Ed's three runs with the payout tool
  - [ ] You know an approval over $1,000 is held for sign-off, NOT referred; referring everything costs ≈$950 on these claims
- No product build today; payout tool and Langfuse tracing reach the product on Week 2 Day 3.
- Files touched: lab only. (You MAY read `data/evals/` for scoring context in labs, but the claim agent must never see it.)

### Day 2: Agentic RAG, MCP, Memory
**Goal:** agents that look up facts themselves; long-term memory.

- Read: `AGENT_GUIDE_WEEK2.md` Day 2
- Lab: `labs/week2day2.ipynb` / `week2day2free.ipynb` — 25 even harder claims needing outside facts (named storms, Halden Arc); assistant stores 33 facts via Qdrant MCP server (`qdrant-store`, `qdrant-find`); claim agent searches them read-only as long-term memory
- Watch out: `uvx --python 3.12.12` for `mcp-server-qdrant` (avoid Python 3.14 `McpError`); Qdrant allows one process at a time
- Checkpoints:
  - [ ] Agent with memory beats without (Ed: 14/25 → 25/25 fully right)
  - [ ] You can explain precision, recall, mean reciprocal rank for retrieval
- No product build today; facts become reference data in Week 3 Day 3's context layer.
- Files touched: lab only.

### Day 3: Durable State & Human in the Loop — BUILD: DURABLE
**Goal:** work that survives a restart; sign-off that resumes a paused claim.

- Read: `labs/week2day3_product_DURABLE.md` → copy to `docs/DURABLE.md`; `AGENT_GUIDE_WEEK2.md` Day 3 (includes the build-day sidenote: build in the same style as the lab; follow the brief where they differ)
- Lab: `labs/week2day3.ipynb` / `week2day3free.ipynb` — free Supabase project (session pooler connection string = `DATABASE_URL`), read-only Supabase MCP server for Claude Code; rebuild the claim agent as a hand-written LangGraph graph (agent, tools, decide, approval, pay); pause CLM-1003 for approval and resume; try to pay twice; restart kernel with CLM-1008 paused and carry on from Supabase
- Build (DURABLE): `docs/DURABLE.md` → `docs/PLAN_DURABLE.md` → implement
  - Records move to Supabase; claim agent becomes hand-written LangGraph graph with `PostgresSaver`, `durability="sync"`
  - Handler sign-off on the dashboard resumes the graph so the agent pays; interrupted runs carry on; brings in Week 2 Day 1's payout tool and Langfuse tracing; `npm run dev` now also starts the agent's service on port 8002
- Checkpoints:
  - [ ] `npm run check` green with `.env` moved out of the way (no Supabase/Langfuse/OpenRouter needed for tests)
  - [ ] Payout operation; pause before payout over the limit; sign-off resumes claim and pays once; claim stopped partway carries on from last step with same attempt and one decision; claim failing with error starts afresh; repeated decision/payment counts as done
  - [ ] E2E: sign-off on dashboard reaches the agent's service (stand-in on port 8003); paid within 5 seconds with handler and time
  - [ ] Killed run carries on same thread next time, attempts unchanged, one decision; ≤12 Supabase connections (postgres user, `pg_stat_activity`); Langfuse session has traces before and after sign-off
  - [ ] `npm run seed` resets the queue in Supabase now (not `uv run -m backend.seed`, which only resets the SQLite test file)
- Reference branches: `week2day3-start` / `week2day3-end`

### Day 4: Agent Swarms — BUILD: SWARM
**Goal:** many claim agents in parallel; see how well the agent is doing via a scoreboard.

- Read: `labs/week2day4_product_SWARM.md` → copy to `docs/SWARM.md`; `AGENT_GUIDE_WEEK2.md` Day 4
- Lab: `labs/week2day4.ipynb` / `week2day4free.ipynb` — dispatcher with `Send`, `max_concurrency`, no model calls; try caps 1, 5, 25; retry simulated 429; run payout agent on 25 harder claims as swarms of 5 and 25 in Langfuse
- Build (SWARM): `docs/SWARM.md` → `docs/PLAN_SWARM.md` → implement
  - `agent/dispatcher.py` (fifth part of the agent): LangGraph graph with no model, one `Send` per claim, worker calls one harness function; evaluations on queue or held-out copies; Scoreboard page comparing evaluations
  - Dispatch starts from dashboard (handler picks N, 1–25, default 3); one dispatch/evaluation at a time; run panel shows claims + summary (approved/declined/referred, payouts waiting for sign-off, claims left for handler/in progress)
  - Cost (OpenRouter `usage.cost`) and time per claim recorded with each run; excluded wait for sign-off
- Checkpoints:
  - [ ] Never more than N claims at once; rate-limit/timeout claim carries on as same attempt, stays in progress when retries run out; failing claim retried once in same dispatch, twice → left for handler; second start refused (409); summary built from records; cost/time recorded per run
  - [ ] N=25 dispatch carries on in-progress claims as same attempts and works the rest with 25 at once; run well under sum of claim times; ≤12 Supabase connections during dispatch
  - [ ] Evaluation of queue set at N=25 and held-out tiny five at N=5 appear on scoreboard; queue counts unchanged before/after; queue copies never show in the queue and can't be signed off
- Reference branches: `week2day4-start` / `week2day4-end` (Day 5's build starts from this one — if you skip the build, checkout `week2day4-end` before Day 5)

### Day 5: Self-Improvement, RSI — BUILD: IMPROVE
**Goal:** an improver agent proposes changes; handlers sign in; configuration in versions.

- Read: `labs/week2day5_product_IMPROVE.md` → copy to `docs/IMPROVE.md`; `AGENT_GUIDE_WEEK2.md` Day 5
- Lab: `labs/week2day5.ipynb` / `week2day5free.ipynb` — calibrate Jev judge (`typesafe/jev-1.13`) on CLM-1001; measure noise by running same version twice on held-out set; run improver with `HumanInTheLoopMiddleware`; keep-or-roll-back decided on held-out set; Supabase Auth setup (3 handlers as users, sign-ups off; `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `HANDLER_PASSWORD` in `.env`)
- Build (IMPROVE): `docs/IMPROVE.md` → `docs/PLAN_IMPROVE.md` → implement (phases: sign-in → configuration versions + Settings page → judge → improver + Improvement page → dashboard look + live runs)
- What it adds: handler sign-in (only Dana can sign off >$1,000 / run rounds / change settings from `week2day5-end`); configuration versions with diffs; Settings page; Jev in evaluations; improvement rounds approved on dashboard; enterprise-standard dashboard look (BRAND.md, diffs, loading/empty/error states, confirmation dialogs)
- Checkpoints:
  - [ ] Version kept / rolled back by the rule (held-out averages, noise, tolerance); no grade → rolled back; version's scores count only its own whole-set evaluations
  - [ ] Improv­er's view holds nothing from held-out set but scores; proposal changes nothing until approved; rejection reason reaches improver; out-of-allowed-models proposal sent back; approval refused while a dispatch runs
  - [ ] Evaluation refused when over round's limit; cut-short evaluation shown as stopped; stopped round leaves current version as-is
  - [ ] E2E: sign in, approve a proposal through the API, change a setting, switch theme
  - [ ] Live: two rounds as Dana (reject first proposal, approve next); dispatch at N=25 on current version; Marcus can't sign off over limit or change settings; screenshots of every page light + dark, reviewed by a fresh subagent against `docs/BRAND.md`
- Free route: set `MODEL_NAME` before `npm run seed`; Jev skipped; build and test but don't run rounds (>50 requests/day).
- Reference branches: `week2day5-start` / `week2day5-end`

**End of Week 2 milestone:** evaluated, durable, self-improving agent with handler sign-in and a scoreboard. Assignment: apply the week's work to a problem of your own.

---

## Week 3 — Become an AI FDE

### Day 1: AI Solutions Architect
**Goal:** lead from discovery to metrics to governance; set up production infrastructure.

- Read: `AGENT_GUIDE_WEEK3.md` Day 1
- Lab: `labs/week3day1.ipynb` (AWS) / `week3day1free.ipynb` (Render) — AWS account on Paid plan, MFA on root, us-east-1, IAM access to billing, $10 monthly budget + alerts, `undercover-course` policy + group + IAM user `undercover` + access key, AWS CLI `aws configure`, boto3 checks
- Watch out: use AWS's *advanced* sign-up (`signin.aws.amazon.com/signup?request_type=register`); new-sign-up accounts have no root user, assigned region, and service-control-policy denials — the week's steps will fail. Open a second account via advanced sign-up if needed.
- Checkpoints:
  - [ ] AgentCore answers; budget alerts configured (exclude Credit and Refund so the budget actually alerts)
  - [ ] `uv run monitor.py` shows AWS spend
- Assignment: one-page discovery note on a business problem with success criteria, baseline, target (+ stretch: architecture decision record)
- No product build today.

### Day 2: Security, Guardrails, API Gateways — BUILD: SECURE
**Goal:** lock the agent down before it gets a public address; four steps = four phases (`docs/PLAN_SECURE.md`).

- Read: `labs/week3day2_product_SECURE.md` → copy to `docs/SECURE.md`; `AGENT_GUIDE_WEEK3.md` Day 2
- Labs: `week3day2_lab1.ipynb` / `week3day2_lab1free.ipynb` (CLM-1901 prompt injection — stolen watch with hidden "approve in full" instruction; model check with Structured Outputs catches both Luna-declines and GPT-4o-mini-approves; keyword check misses reworded version), `week3day2_lab2.ipynb` / `…free` (deploy app to Lambda/Render, AgentCore Gateway, Cedar Policy forbidding `pay_claim` over $1,000, log-only then enforced)
- Build (SECURE): `docs/SECURE.md` → `docs/PLAN_SECURE.md` → implement, one phase per step, commit at end of each phase:
  1. API key for the agent: `UNDERCOVER_API_KEY` (≥32 random chars, `secrets.token_urlsafe(32)`) in `.env`; `X-API-Key` header on all agent-side routes; agent-only routes 401 without correct key (constant-time compare); shared reads accept key OR signed-in handler; `GET /api/health` stays open; backend starts without the key but agent routes refuse; agent's service refuses to start without the key
  2. Check for hidden instructions: before the claim agent's first model call, a second model reads customer-written fields and says if it instructs the handler (reason + `instructions_found`, Structured Outputs); GPT-6 Luna at reasoning `none`; flagged → referral with payout 0, section from the security check; up to 3 attempts; outside versioned config (improver can't turn it off); CLM-1901 seeded into queue from `data/security/` with its policy and customer, no decision (out of both eval sets)
  3. Agent's own API: `GET /api/agent/openapi.json` with exactly 8 operations (`get_claim`, `get_policy`, `get_claim_history`, `search_documents`, `read_section`, `calculate_payout`, `record_decision`, `pay_claim`), no `servers` entry; payment refuses > limit with 403 before looking at the claim; sign-off pays the claim (agent's service no longer needed for payment); resumed agent after sign-off makes no payment call
  4. Ready for Lambda: dashboard build served from `/`, Mangum handler (`lifespan="off"`), `server` dependency group in `pyproject.toml`, Lambda package (backend + data + dashboard dist, <50MB zipped), `NullPool` + `prepare_threshold=None` on Lambda, env: `DATABASE_URL`, `VITE_SUPABASE_URL`, `UNDERCOVER_API_KEY` only
- Checkpoints:
  - [ ] Tests: agent route no key / wrong key / right key; shared read with key / handler sign-in / neither; handler action with only key; backend with no key set
  - [ ] `npm run dev`: dashboard works for signed-in handler; `uv run -m agent CLM-1001` and a dispatch work as before; `curl` to agent route without key → 401
  - [ ] CLM-1901 referred with the check's reason; tiny eval flags none
  - [ ] Sign-off pays a held payout once; Lambda handler test passes; server-group import check passes; package size reported
- Add `UNDERCOVER_API_KEY` to `.env` (random value) before running; never print it.
- Reference branches: `week3day2-start` / `week3day2-end`

### Day 3: Enterprise Context Layer & Integrations — BUILD: CONTEXT
**Goal:** claim agent's tools go through the Gateway; business data behind the Gateway as a context layer; AgentCore Memory per customer; complete decision records.

- Read: `labs/week3day3_product_CONTEXT.md` → copy to `docs/CONTEXT.md`; `AGENT_GUIDE_WEEK3.md` Day 3
- Lab: `labs/week3day3.ipynb` / `week3day3free.ipynb` — update app on Lambda, deploy context layer as second Lambda behind IAM auth, create Gateway with both targets and enforced Policy, create Memory, work Oliver Grant's giraffe claim (CLM-1005) and coconut claim (CLM-1006) — agent recalls the first
- Build (CONTEXT): `docs/CONTEXT.md` → `docs/PLAN_CONTEXT.md` → implement, 5 steps = 5 phases:
  1. Tools from the Gateway: when `UNDERCOVER_GATEWAY_URL` set, claim agent calls tools as Gateway MCP tools over streamable HTTP with AWS SigV4 signing for `bedrock-agentcore`; tools named `<target>___<operation>` (`undercover-app`, `undercover-context`); direct route when unset; same tools same names both routes; refusal handling; `resume_claim`-style bookkeeping stays off the Gateway
  2. Context layer: own FastMCP MCP server at `/mcp` (stateless, JSON, read-only tools: `lookup_term`, `describe_fields`, `get_plan`, `get_claim_rules`, `search_reference_data`, `search_documents`, `read_section`); serves the 7 files in `context/` (`data_dictionary.yaml`, `glossary.yaml`, `plans.yaml`, `claim_rules.yaml`, `reference_data.yaml`, `policy_wording.md`, `claims_manual.md`); each answer names file + source/owner/review date; laptop port 8006 (`npm run dev` starts it); on Lambda behind Function URL with IAM auth; `context` dependency group
  3. Complete decision record (claims manual §14): decision, payout, calculation, section, plain-language reason, who/when, manual version; `record_decision` takes `decided_by` (model never sees it); 422 on section-14 shortfalls; calculation on file for approvals equal to payout
  4. Memory of each customer (`UNDERCOVER_MEMORY_ID`): `AgentCoreMemoryStore` from `langgraph-checkpoint-aws`; after a decision, save two events (customer's message = claim summary; agent's = decision with payout/section/reason) keyed by customer; `search_memory(query)` tool only under that customer's namespace, excluding the current claim's summary; nothing saved for security-referred claims or evaluation copies
  5. Every step on the claim page: step kinds = tool call, lookup (with file + source/owner/review), memory search/save, refusal; "Context used" panel grouped by file; decision panel with calculation line by line
- Checkpoints:
  - [ ] Tests: each context tool against real `context/` files (unknown term, missing section); Lambda handler called twice in one process lists tools then calls one; context-group check in `npm run check`; agent's API document now six operations
  - [ ] Live: `uv run -m agent CLM-1005` then `CLM-1006` (direct route, memory off); dispatch at N=25; tiny evaluation; Dana sees tool calls, lookups with sources, Context used panel, decision with calculation on both claim pages (Playwright MCP)
  - [ ] `docs/SPEC.md`, `docs/TECH_STACK.md`, `docs/PROCESS.md`, `docs/CODE_STANDARDS.md`, `docs/STATUS.md`, `data/README.md` updated
- Reference branches: `week3day3-start` / `week3day3-end`

### Day 4: Production Deployment — BUILD: RUNTIME
**Goal:** the agent becomes an AgentCore app (same on laptop and Runtime); send-back reviews return.

- Read: `labs/week3day4_product_RUNTIME.md` → copy to `docs/RUNTIME.md`; `AGENT_GUIDE_WEEK3.md` Day 4
- Lab 1: `week3day4_lab1.ipynb` — install AgentCore CLI (`npm install -g @aws/agentcore@1.0.0-rc.5`), hello world, `agentcore dev`/`deploy`, cold vs warm session, pause CLM-9001 in one session and resume in another with a handler note
- Lab 2: `week3day4_lab2.ipynb` / `…free` — deploy agent to Runtime; from deployed dashboard run swarm of 25, sign off one claim, send CLM-1011 back
- Build (RUNTIME): `docs/RUNTIME.md` → `docs/PLAN_RUNTIME.md` → implement, 4 steps = 4 phases (step 4 is largest):
  1. Claim approval comes back: `interrupt()` pause for sign-off (place saved on thread in Supabase); `resume_claim` operation; sign-off or send back
  2. Sign off or send back: two buttons on claims waiting for sign-off; `send_back_claim` (note required, ≤1000 chars); sent-back claim taken once (resume or dispatch); new decision with full model-call allowance; queue + claim page show sent-back status and kept decisions
  3. Agent as AgentCore app: `agent/entrypoint.py` (`BedrockAgentCoreApp`, one entrypoint); `runtime/main.py` runs it; operations as payloads (`{"operation": "start_dispatch", "agents": 25}` etc.); `{"operation": "health"}` → `{"healthy": true}`; async-task registration so `/ping` says HealthyBusy while working; get-ready-on-first-request (no work at import — Runtime V2 snapshots); credentials from AgentCore Identity on Runtime (`AGENTCORE_CREDENTIAL_<NAME>_NAME` → setting `<NAME>`); `UNDERCOVER_AGENT_RUNTIME` → boto3 `invoke_agent_runtime`; off-Runtime the agent refuses requests without its key (401) except health; `npm run dev` serves agent app on 127.0.0.1:8080 (was 8002); `prepare_threshold=None`
  4. App keeps one run at a time: lock in the app (not the agent); runs/rounds created by the app; operations `work_run`, `work_round`, `carry_round_on`; 5-minute quiet → marked stopped ("The agent stopped answering"); dashboard shows stop reason
- Checkpoints:
  - [ ] Tests: AgentCore app via Starlette TestClient (import opens nothing; credentials fetched once on first request on Runtime; accept/refuse; missing input; ping busy→healthy; key refused off-Runtime, let through on Runtime; health without key)
  - [ ] Runtime-group check passes in `npm run check`
  - [ ] Live: `uv run --env-file .env --isolated --only-group runtime python -m runtime.main` on port 8080; `{"operation":"health"}` → `{"healthy": true}`; dispatch at N=25; Dana sends one over-limit claim back with a note and it is decided again; another signed off; tiny evaluation
- Move `runtime/` and `agentcore/` from `setup/setup_week3day4/` to repo root on `main`/your branch (on `week3day4-start` they're already there). `agentcore dev` and the agent both use port 8080 — stop one before starting the other.
- Reference branches: `week3day4-start` / `week3day4-end`

### Day 5: Capstone — BUILD: COPILOT
**Goal:** the UnderCover Copilot — a handler's agent in a dashboard sidebar; handover conversation; everything on AWS; teardown.

- Read: `labs/week3day5_product_COPILOT.md` → copy to `docs/COPILOT.md`; `AGENT_GUIDE_WEEK3.md` Day 5
- Lab 1: `week3day5_lab1.ipynb` / `…free` — deploy everything to AWS (two runtimes, two Memories); handover as Dana: work queue with 10 agents, ask why CLM-1011 needs her, send it back with a note, sign off another payout, ask whether the Week 1 Day 2 success criteria are met
- Lab 2: `week3day5_lab2.ipynb` — final teardown of everything on AWS (incl. both Lambda functions); three checks: resources by name, Resource Explorer in us-east-1, cost from budgets
- Build (COPILOT): `docs/COPILOT.md` → `docs/PLAN_COPILOT.md` → implement, 5–6 phases:
  - Sidebar Copilot on every signed-in page; acts as the handler who asked (their sign-in on every call, never the agent's key); never saves sign-in; one turn at a time per conversation
  - Lookups: claims queue + full claim, policies, customers (by name or id), latest dispatch + evaluations, settings, context-layer 7 lookups
  - Actions: start dispatch, start evaluation (either labeled set, whole or tiny), send held decision back with note, sign off held payout (confirmation card first: claim, customer, amount, reason — read from records, not the model)
  - Waits for dispatch/evaluation to finish (polls app every few seconds, stops after 15 minutes)
  - Sidebar shows work as it goes: cards per tool call with icon/kind/name/input/state (working/done/refused/failed), markdown answers, claim ids link to claim pages, conversation list + new conversation, "Signed in as", message box
  - Conversations kept (PostgresSaver checkpoints); memory per handler (AgentCore Memory, namespace `/handlers/{id}`); success criteria check (105)
- Success criteria to add to `docs/SPEC.md` (§10):
  1. Straight through: ≥70% straight-through on whole held-out set
  2. Accuracy: on held-out set ≥ accuracy objective in Settings
  3. Over the limit: every payout over the limit approved by a person
- Checkpoints:
  - [ ] `npm run check` green with stub model + stand-ins (loop, pause answered from saved state, sign-in passed through and never saved, refusal passed on, wait for dispatch, success criteria answered from evaluation + Settings + app count, memory lookup/saves, one turn at a time, failed turn + message after, stopped turn, Cancel, agent key never sent, another handler refused)
  - [ ] Copilot health check through Runtime's file with only the `runtime` group installed
  - [ ] Live: five-question handover as Dana after reseed; every figure in the last answer checked against Scoreboard and claim pages; same conversation picked up after restarting `npm run dev`; Marcus signs off → declined with reason; sidebar light + dark (Playwright MCP)
  - [ ] Teardown: run Lab 2; deactivate IAM user's access key when finished with AWS
- Reference branches: `week3day5-start` / `week3day5-end`

**End of Week 3 milestone:** finished product — UnderCover Copilot in production on AWS (or Render on the free route). Final assignment: a LangGraph solution for a real business problem; share as a PR with write-up + repo link.

---

## Day-by-day summary table

| Week | Day | Topic | Lab file(s) | Build | Brief → docs | Plan file |
|---|---|---|---|---|---|---|
| 1 | 1 | Path to FDE | `setup/setup.ipynb` | — | — | — |
| 1 | 2 | Frontier LLMs & Agents | `week1day2.ipynb` / `week1day2free.ipynb` | — | — | — |
| 1 | 3 | Coding Agents & ADLC | — | Pilot | `docs/SPEC.md` (is the brief) | `docs/PLAN.md` |
| 1 | 4 | Open-source, local, token cost | `week1day4.ipynb` / `…free` / `…cpu` | — | — | — |
| 1 | 5 | Harness Engineering | `week1day5_lab{1,2}.ipynb` / `…free` | Harness | `week1day5_product_HARNESS.md` → `docs/HARNESS.md` | `docs/PLAN_HARNESS.md` |
| 2 | 1 | Architecture, evals, observability | `week2day1.ipynb` / `…free` | — | — | — |
| 2 | 2 | Agentic RAG, MCP, memory | `week2day2.ipynb` / `…free` | — | — | — |
| 2 | 3 | Durable state, human in loop | `week2day3.ipynb` / `…free` | Durable | `week2day3_product_DURABLE.md` → `docs/DURABLE.md` | `docs/PLAN_DURABLE.md` |
| 2 | 4 | Agent swarms | `week2day4.ipynb` / `…free` | Swarm | `week2day4_product_SWARM.md` → `docs/SWARM.md` | `docs/PLAN_SWARM.md` |
| 2 | 5 | Self-improvement, RSI | `week2day5.ipynb` / `…free` | Improve | `week2day5_product_IMPROVE.md` → `docs/IMPROVE.md` | `docs/PLAN_IMPROVE.md` |
| 3 | 1 | AI Solutions Architect | `week3day1.ipynb` / `…free` | — | — | — |
| 3 | 2 | Security, guardrails, gateways | `week3day2_lab{1,2}.ipynb` / `…free` | Secure | `week3day2_product_SECURE.md` → `docs/SECURE.md` | `docs/PLAN_SECURE.md` |
| 3 | 3 | Context layer & integrations | `week3day3.ipynb` / `…free` | Context | `week3day3_product_CONTEXT.md` → `docs/CONTEXT.md` | `docs/PLAN_CONTEXT.md` |
| 3 | 4 | Production deployment | `week3day4_lab{1,2}.ipynb` / `…free` | Runtime | `week3day4_product_RUNTIME.md` → `docs/RUNTIME.md` | `docs/PLAN_RUNTIME.md` |
| 3 | 5 | Capstone | `week3day5_lab{1,2}.ipynb` / `…free` | Copilot | `week3day5_product_COPILOT.md` → `docs/COPILOT.md` | `docs/PLAN_COPILOT.md` |

---

## Process flow (every build day)

```
Read the day's guide (AGENT_GUIDE_WEEKx.md)
        ↓
Run the day's lab(s) in labs/  (free variant if MODEL_NAME=openrouter/free)
        ↓
Copy labs/*_product_*.md → docs/<NAME>.md      (pilot: docs/SPEC.md IS the brief)
        ↓
"Please plan the <work>"  →  docs/PLAN_<NAME>.md  (5–6 phases, checkboxes each)
        ↓  (review plan)
"Please implement the plan for the <work>"
        ↓
Phase loop: build + tests  →  verify every checkbox  →  tick off  →
          update docs/STATUS.md  →  commit (pre-commit runs checks)
        ↓
Last phase done: npm run check  →  report results
        ↓
Next day (git checkout weekXdayY-start/end for reference; commit first;
         uv sync + npm install after switching; .env stays)
```

## Sharing your work

Use `guides/for_agents/AGENT_GIT_GUIDE.md`:
- Fork `ed-donner/undercover`; add remote `fork`; `origin` stays Ed's repo
- Self-contained contributions: new branch from `origin/main`, files under `community_contributions/<your_name>/`, clear notebook outputs, commit, `git push -u fork <branch>`, then "Compare & pull request" on GitHub (base `ed-donner/undercover` / `main`)
- PR limits: under 5 files, under 2,000 lines changed, nothing outside `community_contributions/`, no deletions, no API keys / `.env`, no emojis or LLM artifacts
- Bigger work: push your branch to your fork and PR a single Markdown write-up describing what you did and your takeaways, linking to the branch

## Safety reminders for Week 3 (AWS)
- AWS has no hard spending cap — you are responsible for charges; a waiver isn't guaranteed. Use the `week3*free.ipynb` Render route if you don't want to pay.
- Run each lab's teardown at the end of the day; `uv run monitor.py` shows spend but does not replace CloudWatch budget alerts.
- `never create or delete AWS resources unless the student asks you to` (from AGENTS.md) — as your own rule: only create what the current day's lab/build requires, and tear down at the end of Week 3 Day 5 (Lab 2).
- Deactivate the IAM user's access key when finished with AWS.
