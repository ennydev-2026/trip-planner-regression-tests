# Spec-Driven Design: Trip-Planning Agent That Can't Quietly Break

**Version:** 1.0  
**Owner:** Enny Rodríguez  
**Status:** Draft (implementation not started)  
**Eval skill:** Regression tests (tool-call ordering, baselines, flaky detection, prompt/model diffs)

---

## 1. Problem and goal

### Problem

LLM-based agents that call external tools are fragile. A small change to the system prompt, tool descriptions, or model can alter *which* tools get invoked and in *what order*, without obvious failures in free-form answers. Teams often discover regressions only in production or through manual spot checks.

### Goal

Build a **portfolio-grade trip-planning agent** backed by a **pytest regression suite** that:

1. Asserts **expected tool calls in order** for fixed user scenarios (not just final text quality).
2. Records a **versioned baseline** of pass rates and per-case outcomes.
3. Detects **flaky cases** via repeated runs and applies **pass thresholds** that account for non-determinism.
4. Produces a **diff report** when the prompt or model changes, showing which cases improved or regressed.

Success means an evaluator (or future CI) can answer: *“Did this change break trip planning behavior we care about?”* with evidence, not vibes.

### Inspiration

This project implements **card 2** from the “One Eval = One Skill” reel ([transcript reference](../README.md)): *Trip-Planning Agent That Can't Quietly Break* — skills: test suites, tool-call checks, baselines, flaky tests, diffs; stack: Python, Claude API, pytest, Promptfoo, SQLite.

---

## 2. Scope and non-goals

### In scope

| Area | Detail |
|------|--------|
| Agent | Single-user trip planner: given natural-language requests, plans using **mock** flight, hotel, and weather tools |
| Tools | Deterministic mock implementations (no live APIs) |
| Tests | **20** pytest cases, each specifying **ordered** expected tool invocations (names + key argument constraints where stable) |
| Baseline | Persist suite results (scores, per-case status) in **SQLite** with a timestamp and config fingerprint |
| Flakiness | Run each case **5×**, compute pass rate per case, flag flaky cases, set thresholds |
| Regression diff | Compare two baselines (or baseline vs current run) after prompt/model changes |
| Optional harness | **Promptfoo** config for side-by-side prompt/model experiments (provider-agnostic patterns) |
| Modes | **Offline/mock** agent path for $0 API usage in default CI and local dev |

### Non-goals

- Real flight/hotel/weather bookings or paid travel APIs
- Production deployment, auth, or multi-tenant SaaS
- LLM-as-judge for subjective “trip quality” (this eval skill is **tool-call regression**, not rubric grading)
- Golden natural-language answer matching across models (only structural tool-call expectations unless explicitly extended later)
- Employer or client data; no real API keys in the repository
- Blocking merges in GitHub Actions (may be a follow-up; SDD defines the suite and gates locally)

---

## 3. Architecture

### High-level flow

```mermaid
flowchart TB
    subgraph inputs [Inputs]
        TC[Test cases YAML/JSON]
        CFG[Agent config: prompt, model, mock vs live]
    end

    subgraph runner [Test runner]
        PY[pytest]
        FIX[fixtures: mock tools + trace collector]
    end

    subgraph agent [Trip planner agent]
        LOOP[Agent loop: plan / act / observe]
        LLM[LLM provider adapter]
        TOOLS[Mock tool registry]
    end

    subgraph persistence [Persistence]
        SQL[(SQLite: baselines, runs, traces)]
        ART[artifacts/: reports, diffs]
    end

    subgraph analysis [Analysis]
        FLK[Flaky analyzer 5x runs]
        DIFF[Baseline diff]
        PF[Promptfoo optional]
    end

    TC --> PY
    CFG --> LOOP
    PY --> FIX
    FIX --> LOOP
    LOOP --> LLM
    LOOP --> TOOLS
    FIX -->|captured tool calls| PY
    PY -->|pass/fail| SQL
    PY --> ART
    SQL --> FLK
    SQL --> DIFF
    CFG --> PF
    PF --> SQL
```

### Design principles

- **Trace-first assertions:** Tests compare normalized **tool-call traces** (tool name, ordered sequence, optional argument predicates), not full LLM transcripts.
- **Provider adapter:** One interface (`complete`, `tool_use` or equivalent) with implementations: `MockLLM` (fixtures), `LiveLLM` (Anthropic/OpenAI/etc. via env).
- **Deterministic mocks:** Tool responses depend only on inputs and optional seeded “catalog” rows in SQLite or JSON fixtures.
- **Reproducible baselines:** Every saved baseline stores `prompt_hash`, `model_id`, `agent_mode`, and git commit (if available).

---

## 4. Components and interfaces

### 4.1 Trip planner agent (`agent/`)

| Responsibility | Behavior |
|----------------|----------|
| Parse user message | Single-turn or short multi-turn within one test (v1: single user message per case) |
| Tool selection | Uses LLM with tool schemas for `search_flights`, `search_hotels`, `get_weather` |
| Termination | Stops when agent emits a final user-facing summary or max steps (e.g. 8) |
| Trace export | Returns ordered list of `ToolCall(name, arguments, call_id)` |

**Config (`AgentConfig`):**

- `system_prompt` (file path or inline)
- `model_id` (string, provider-specific)
- `provider` (`mock` | `anthropic` | `openai` | …)
- `max_steps`, `temperature` (live only)

### 4.2 Mock tools (`tools/`)

Each tool is a pure function registered with a JSON schema for the LLM.

| Tool | Purpose | Mock behavior |
|------|---------|----------------|
| `search_flights` | `origin`, `destination`, `depart_date`, optional `return_date`, `passengers` | Returns fixed list from fixture keyed by route + date |
| `search_hotels` | `city`, `check_in`, `check_out`, optional `guests`, `max_price` | Returns fixed list from fixture keyed by city + dates |
| `get_weather` | `city`, `start_date`, `end_date` | Returns synthetic forecast rows |

**Interface:**

```text
ToolRegistry.register(name, schema, handler) -> None
ToolRegistry.invoke(name, arguments) -> dict  # JSON-serializable
```

### 4.3 Trace collector (`eval/trace.py`)

Hooks around tool invocation and optional LLM turns.

```text
TraceRecord:
  - case_id: str
  - tool_calls: list[{name, arguments, index}]
  - metadata: {model_id, prompt_hash, duration_ms, mode}
```

### 4.4 Assertion engine (`eval/assertions.py`)

Compares actual trace to **expected sequence** from test definition.

| Check type | Description |
|------------|-------------|
| `exact_sequence` | Tool names must match in order (default) |
| `arguments_match` | Subset of keys with exact or predicate values (e.g. `destination == "Lisbon"`) |
| `min_calls` / `max_calls` | Bounds on tool count (optional per case) |
| `forbidden_tools` | Tools that must not appear |

Normalization: strip unstable fields (`call_id`, timestamps) before compare.

### 4.5 Baseline store (`eval/baseline.py` + SQLite)

**Tables (v1):**

- `baselines(id, created_at, label, prompt_hash, model_id, mode, git_sha, notes)`
- `case_results(baseline_id, case_id, passed, trace_json, error_message)`
- `suite_metrics(baseline_id, total, passed, failed, pass_rate)`
- `flaky_stats(case_id, model_id, prompt_hash, runs, passes, pass_rate, last_updated)`

**CLI commands (planned):**

- `python -m eval.cli baseline save --label v0`
- `python -m eval.cli baseline diff --from <id> --to <id>`
- `python -m eval.cli flaky --runs 5 --threshold 0.8`

### 4.6 Promptfoo integration (`promptfoof/` or `eval/promptfoo/`)

Optional YAML configs that:

- Feed the same 20 scenarios as prompts
- Run multiple prompt variants or models
- Export results into SQLite or JSON for the diff tool

Promptfoo is **not** required for core pytest green path; it supports step 05 (compare prompt/model variants visually and programmatically).

### 4.7 LLM provider adapter (`llm/`)

```text
class LLMProvider(Protocol):
    def chat_with_tools(
        messages, tools, tool_choice
    ) -> AssistantMessage  # may include tool_calls
```

Implementations:

- `MockLLMProvider`: reads `tests/fixtures/llm_responses/<case_id>.json` for fully offline tests
- `AnthropicProvider` / `OpenAIProvider`: env-gated, used only when `AGENT_MODE=live`

---

## 5. Data and datasets

All data is **public or synthetic**. No PII, no employer data.

### 5.1 Synthetic travel catalog (primary)

| Dataset | Location | Description |
|---------|----------|-------------|
| `fixtures/flights.json` | Repo | ~30 synthetic routes (e.g. JFK→LIS, LAX→TYO) with dates, prices, airlines |
| `fixtures/hotels.json` | Repo | ~20 cities with 3–5 hotels each, nightly rates |
| `fixtures/weather.json` | Repo | 14-day synthetic forecasts per city (temp, conditions) |

**Source:** Generated by maintainer; aligned with common IATA city codes and fictional property names.

### 5.2 Test scenarios (20 cases)

| Location | Content |
|----------|---------|
| `tests/cases/*.yaml` or `tests/data/cases.json` | One file per case or single manifest |

Each case includes:

- `id`, `user_message`
- `expected_tools`: ordered list of `{tool, args?}`
- `tags`: e.g. `flights_only`, `weather_first`, `budget_hotel`
- Optional `mock_llm_fixture` for offline mode

**Scenario coverage (planned distribution):**

| Category | Count | Example intent |
|----------|-------|----------------|
| Flight + hotel + weather | 8 | Full weekend trip |
| Flights only | 3 | One-way / round-trip |
| Hotels + weather (no flight) | 3 | Local staycation |
| Weather-driven replan | 2 | User mentions rain; agent checks forecast before hotel |
| Edge: missing dates | 2 | Agent should ask or infer from message (tool order still constrained) |
| Edge: budget constraint | 2 | Hotel search with `max_price` |

### 5.3 Optional reference geography

City names and airports may reference publicly known codes (e.g. ISO-like conventions). No import of proprietary GDS data.

### 5.4 SQLite

Local file `data/eval.db` (gitignored). Schema migrations in `eval/schema.sql`.

---

## 6. Eval design and metrics

### 6.1 Primary metric: ordered tool-call pass rate

For each case \(i\):

\[
\text{pass}_i = \begin{cases}
1 & \text{if actual tool sequence matches expected (per assertion rules)} \\
0 & \text{otherwise}
\end{cases}
\]

**Suite pass rate:**

\[
\text{pass\_rate} = \frac{1}{N}\sum_{i=1}^{N} \text{pass}_i, \quad N = 20
\]

### 6.2 Baseline

- First official baseline: run full suite once in **mock mode** (required) and optionally once in **live mode** (owner’s machine).
- Store in SQLite with label `baseline-YYYY-MM-DD` and in `artifacts/baselines/<id>.json` export.

### 6.3 Flaky detection (5 runs per case)

For each case, run 5 times (same config). Empirical pass rate \(p_i \in [0, 1]\).

| Label | Rule |
|-------|------|
| Stable pass | \(p_i = 1.0\) |
| Stable fail | \(p_i = 0.0\) |
| Flaky | \(0 < p_i < 1.0\) |

### 6.4 Pass thresholds (defaults)

| Level | Threshold | Action |
|-------|-----------|--------|
| **Case (stable)** | 100% over 5 runs | Required for non-flaky cases |
| **Case (flaky)** | \(p_i \geq 0.8\) (4/5) | Case marked `flaky_acceptable` in DB; document in report |
| **Suite (mock)** | pass_rate ≥ **0.95** (19/20) | Required for merge-ready tag |
| **Suite (live)** | pass_rate ≥ **0.85** | Advisory for portfolio demo; stricter once stable |
| **Regression gate** | No formerly passing stable case may drop below threshold without explicit waiver | Diff fails if any stable case regresses from pass → fail |

Configurable via `eval/thresholds.yaml`.

### 6.5 Diff report (step 05)

When prompt or model changes, produce `artifacts/diff/<from>_vs_<to>.md`:

| Case | Before | After | Delta |
|------|--------|-------|-------|
| `lisbon_weekend` | pass | fail | **regression** |
| `tokyo_budget` | fail | pass | improvement |

Summary counts: improvements, regressions, unchanged, newly flaky.

### 6.6 Secondary metrics (informational)

- Steps to completion (tool call count)
- Wall-clock per case (mock vs live)
- Token usage per case (live only, logged not asserted in v1)

---

## 7. Repository layout

```text
trip-planner-regression-tests/
├── README.md
├── docs/
│   └── SDD.md                 # this document
├── pyproject.toml             # dependencies: pytest, pydantic, pyyaml, httpx, optional promptfoo via npx
├── agent/
│   ├── __init__.py
│   ├── planner.py             # agent loop
│   └── config.py
├── llm/
│   ├── base.py
│   ├── mock.py
│   └── anthropic.py           # example live adapter
├── tools/
│   ├── registry.py
│   ├── flights.py
│   ├── hotels.py
│   └── weather.py
├── eval/
│   ├── trace.py
│   ├── assertions.py
│   ├── baseline.py
│   ├── flaky.py
│   ├── cli.py
│   ├── schema.sql
│   └── thresholds.yaml
├── tests/
│   ├── conftest.py
│   ├── test_tool_regression.py
│   ├── cases/                 # 20 YAML cases
│   └── fixtures/
│       ├── flights.json
│       ├── hotels.json
│       ├── weather.json
│       └── llm_responses/     # offline mock LLM
├── promptfoo/
│   └── trip_planner.yaml      # optional
├── scripts/
│   ├── run_suite.sh
│   └── run_flaky.sh
├── data/                      # gitignored: eval.db
└── artifacts/                 # gitignored: baselines, diffs
```

---

## 8. Milestones and tasks

Each milestone is independently demonstrable. Acceptance criteria are binary unless noted.

### M0 — Repository scaffold

| Task | Acceptance criteria |
|------|---------------------|
| M0.1 Add `pyproject.toml` with pytest, ruff/black optional | `pytest --collect-only` runs with no tests |
| M0.2 Create package layout per §7 | Import `agent`, `tools`, `eval` without error |
| M0.3 `.gitignore` for `data/`, `artifacts/`, `.env` | Secrets and DB not tracked |

### M1 — Mock tools and fixtures

| Task | Acceptance criteria |
|------|---------------------|
| M1.1 Implement three tools + registry | Unit test: each tool returns JSON from fixtures |
| M1.2 Add synthetic fixture files | At least 10 routes, 10 cities, weather rows |
| M1.3 Tool JSON schemas | Schemas validate via pydantic or jsonschema |

### M2 — Agent loop (mock LLM first)

| Task | Acceptance criteria |
|------|---------------------|
| M2.1 `MockLLMProvider` driven by per-case fixtures | Agent completes one happy-path case offline |
| M2.2 Trace collector records ordered calls | Trace length matches number of mock tool steps |
| M2.3 Max-steps guard | Infinite loop aborts with clear error |

### M3 — Twenty regression cases

| Task | Acceptance criteria |
|------|---------------------|
| M3.1 Author 20 YAML cases with expected tool order | Manifest lists 20 unique `id`s |
| M3.2 `test_tool_regression.py` parametrized over cases | `pytest tests/` runs 20 cases |
| M3.3 Argument predicates on ≥8 cases | Failures show which argument mismatch |

### M4 — Baseline persistence

| Task | Acceptance criteria |
|------|---------------------|
| M4.1 SQLite schema + init | `eval.cli baseline save` writes rows |
| M4.2 Export JSON artifact | File appears under `artifacts/baselines/` |
| M4.3 Document first baseline in README | Label and pass_rate recorded |

### M5 — Flaky analysis

| Task | Acceptance criteria |
|------|---------------------|
| M5.1 `run_flaky.sh` runs each case 5× | Log pass counts per case |
| M5.2 Update `flaky_stats` table | Flaky cases listed in CLI output |
| M5.3 Apply thresholds from `thresholds.yaml` | Exit code non-zero if suite below gate |

### M6 — Prompt/model diff

| Task | Acceptance criteria |
|------|---------------------|
| M6.1 `baseline diff` command | Markdown report with regressions/improvements |
| M6.2 Example change: tweak system prompt | Report shows ≥1 intentional delta in demo |
| M6.3 Optional Promptfoo config | README documents `npx promptfoo eval` |

### M7 — Live provider (optional, env-gated)

| Task | Acceptance criteria |
|------|---------------------|
| M7.1 `AGENT_MODE=live` + API key from env | Single case runs against real API |
| M7.2 Document cost per full suite | Order-of-magnitude in README |
| M7.3 Default CI uses mock only | No key required in CI |

### Portfolio demo checklist (Enny)

- [ ] README: problem, stack, how to run mock suite, link to latest diff screenshot or report
- [ ] Tagged release `v0.1-baseline` with SQLite export or JSON baseline attached as artifact
- [ ] Short Loom/GitHub clip: change prompt → run diff → show regression (optional)

---

## 9. Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Live LLM non-determinism | Flaky failures, noisy diffs | Default to mock; 5-run thresholds; document flaky cases |
| Over-fitting tests to one model’s tool-calling style | False regressions when swapping models | Separate thresholds for live; use argument predicates sparingly |
| Mock LLM drift from real behavior | Suite passes offline but fails live | Periodic live smoke (3 cases); keep mock fixtures updated from recorded traces |
| Promptfoo / Node dependency friction | Setup burden | Optional path; pytest is source of truth |
| SQLite schema changes | Broken historical baselines | Version schema; export JSON baselines alongside DB |
| Tool schema changes | All cases break | Treat schemas as public API; changelog in PRs |
| Scope creep (natural language judges) | Delays regression skill demo | Defer LLM-as-judge to another portfolio project |

---

## 10. Cost controls

| Control | Detail |
|---------|--------|
| **Default mode** | `AGENT_MODE=mock` — zero API spend |
| **Mock LLM** | Canned tool-call sequences per case; no network |
| **Live mode** | Opt-in via `.env` (`ANTHROPIC_API_KEY` or provider equivalent); never commit keys |
| **CI** | Mock only; no secrets in GitHub Actions |
| **Caching** | Optional: log prompts/responses to SQLite for replay as new mock fixtures |
| **Budget cap (live)** | Document estimated tokens per suite; recommend running full live suite only on demand, not every commit |
| **Promptfoo** | Run locally when experimenting; not on every push |

Target: **routine development and CI spend ≈ $0**.

---

## 11. Glossary

| Term | Meaning |
|------|---------|
| Baseline | Snapshot of suite results for a given prompt/model/mode |
| Tool trace | Ordered list of tool invocations the agent performed |
| Flaky case | Pass rate strictly between 0 and 1 over repeated runs |
| Mock mode | Mock LLM + mock tools; fully offline |

---

## 12. Revision history

| Version | Date | Author | Notes |
|---------|------|--------|-------|
| 1.0 | 2026-12-10 | Enny Rodríguez (spec by cloud agent) | Initial SDD from reel card 2 |