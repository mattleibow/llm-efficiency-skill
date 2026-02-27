# LLM Efficiency Report — Run MAUI App (02/27/2026)

## LLM Usage Summary

| Metric | Value |
|--------|-------|
| **Session** | Run MAUI App → 3-layer gesture architecture + LLM efficiency skill repo |
| **Session ID** | `83484b7c-1d89-4562-bb01-40db1e16e303` |
| **Repository** | mono/SkiaSharp.Extended |
| **Branch** | copilot/copy-skia-to-maui |
| **Copilot Version** | 0.0.416 |
| **Primary Model** | claude-opus-4.6 (100% of main-thread calls) |
| **Total LLM calls** | 36 captured (main thread) + ~37 estimated (sub-agents) = **~73 total** |
| **User turns** | 16 |
| **Agent turns** | 174 (ratio: 10.9:1 agent:user) |
| **Total session duration** | ~70 hours wall-clock (3 days, intermittent use) |
| **Aggregate LLM time** | ~5 min 24 sec (main thread only) |
| **Total tokens** | 6,895 fresh input + 4,239,035 cached input + 13,610 output = **4,259,540 total** |
| **Cached tokens** | 4,239,035 (99.8% of input) |
| **Estimated cost** | 💸 **$13.59** — main: $7.48, sub-agents: ~$6.10 — [see Cost Methodology](#cost-methodology) |
| **Avg call duration** | 9.0 sec |
| **Longest call** | 79.3 sec (claude-opus-4.6, agent — large code generation) |
| **Tool executions** | 298 total (view: 82, bash: 72, edit: 30, report_intent: 30, sql: 24, create: 14, grep: 12) |
| **Sub-agents spawned** | 5 (3 explore, 2 general-purpose) |
| **Context compactions** | 2 (at 138K and 135K tokens) |
| **Errors** | 2 (both 408 timeout errors) |

### Dev Loop Summary

| Metric | Value |
|--------|-------|
| **Builds** | 23 total (17 succeeded, 6 failed) |
| **Tests** | 6 runs (6 passed, 0 failed) |
| **Build success rate** | 73.9% |
| **Fix cycles** | 3 (2+2+2 failures before resolution) |
| **Redundant builds** | 8 (same build run consecutively with no changes) |
| **Total build time** | 5 min 8 sec (45% of active time) |
| **Total test time** | 53 sec (8% of active time) |
| **Unvalidated edits** | 15 edits without subsequent build/test |
| **Test results (last run)** | 1,179 passed, 0 failed |

### LLM Call Distribution

| Model | Calls | Input Tokens | Output Tokens | Cache Read | % of Cost |
|-------|-------|-------------|---------------|------------|-----------|
| claude-opus-4.6 (main) | 36 | 6,895 | 13,610 | 4,239,035 | 55% |
| claude-sonnet-4.6 (sub-agents est.) | ~31 | ~1,550K est. | ~93K est. | — | 44% |
| claude-haiku-4.5 (sub-agents est.) | ~6 | ~60K est. | ~3K est. | — | 1% |
| **Total** | **~73** | **~1.6M** | **~110K** | **~4.2M** | **100%** |

### LLM Call Breakdown (main-thread calls)

| # | Initiator | Model | Duration | Output Tokens | Notes |
|---|-----------|-------|----------|---------------|-------|
| 1 | user | opus | 6.0s | 94 | Initial: "run the MAUI app" |
| 2 | agent | opus | 11.0s | 405 | Build command planning |
| 3 | agent | opus | 10.5s | 314 | Build execution and monitoring |
| 4 | agent | opus | 5.2s | 179 | Process build output |
| 5 | agent | opus | 3.6s | 54 | Quick tool dispatch |
| 6 | agent | opus | 4.5s | 100 | Tool result processing |
| 7 | agent | opus | 3.5s | 71 | Minor continuation |
| 8 | agent | opus | 9.1s | 304 | Code analysis |
| 9 | agent | opus | 11.9s | 821 | Zoom animation implementation |
| 10 | agent | opus | 14.8s | 801 | Build and verify changes |
| 11 | agent | opus | 8.9s | 550 | Engine analysis |
| 12 | agent | opus | 11.4s | 705 | Architecture planning |
| 13 | agent | opus | 8.6s | 479 | Plan refinement |
| **14** | **agent** | **opus** | **79.3s** | **3,743** | **Large code generation (tracker impl)** |
| 15 | agent | opus | 10.5s | 449 | Post-generation validation |
| 16 | user | opus | 5.8s | 164 | "where is fling animation?" |
| 17 | agent | opus | 3.1s | 20 | Quick answer |
| 18 | user | opus | 6.4s | 253 | "analyze engine vs app" |
| 19 | agent | opus | 5.5s | 154 | Exploration dispatch |
| 20 | agent | opus | 4.8s | 115 | Sub-agent results |
| 21–25 | agent | opus | 3.6–6.8s | 85–287 | Plan mode iterations |
| 26 | agent | opus | 23.4s | 893 | Plan writing + SQL |
| 27 | agent | opus | 5.4s | 309 | Plan finalization |
| 28 | agent | opus | 6.3s | 221 | Post-compaction recovery |
| 29 | agent | opus | 3.9s | 112 | Continuation |
| 30 | user | opus | 6.0s | 232 | "push changes, fix friction" |
| 31 | agent | opus | 2.7s | 23 | Quick dispatch |
| 32 | user | opus | 9.3s | 442 | "double tap still selects" |
| 33–36 | agent | opus | 3.1–5.9s | 71–380 | Bug fix iterations + repo creation |

### Call Categorization by Output Size

| Category | Calls | Avg Output Tokens | % of Total Cost | Recommended Model |
|----------|-------|-------------------|-----------------|-------------------|
| Lightweight (output ≤ 200) | 17 | 102 | 40% | Haiku / GPT-5-mini |
| Medium (output 201–1000) | 18 | 452 | 53% | Sonnet / GPT-4.1 |
| Heavy (output > 1000) | 1 | 3,743 | 7% | Current model (keep) |

## Efficiency Verdict: ⚠️ Moderate waste from model over-provisioning

This 3-day session delivered substantial value — a complete 3-layer gesture architecture (~1,800 lines), 42 tests, and a new GitHub repo — for an estimated $13.59. The dominant cost driver is **Opus used for all main-thread calls**, including 17 lightweight calls (tool dispatches, quick answers) that could use Haiku at 1/20th the cost. The 99.8% cache hit rate on main-thread calls is excellent, but 8 redundant builds and 2 compactions added unnecessary overhead.

## Waste Findings

### Finding 1: 💸 Opus used for all 36 main-thread calls including lightweight dispatches

- **What happened:** 17 of 36 calls (47%) produced ≤200 output tokens — these are tool dispatches, quick acknowledgments, and minor continuations. All ran on claude-opus-4.6 at premium pricing.
- **Estimated waste:** $2.86 on lightweight calls ($3.02 Opus vs $0.16 Haiku); $3.16 on medium calls ($3.95 Opus vs $0.79 Sonnet)
- **Reduction strategy:** Route calls with expected light output (tool dispatches, intent reports, acknowledgments) to Haiku. Route medium tasks (analysis, plan writing) to Sonnet. Reserve Opus for heavy code generation only.
- **Where to fix:** Model selection

### Finding 2: 💸 8 redundant builds with no code changes

- **What happened:** 8 of 23 builds (35%) were redundant — the same build command run consecutively without intervening code edits. Each build takes ~13s and triggers an LLM turn to process results.
- **Estimated waste:** ~104s build time + 8 LLM calls (~$1.70 at Opus rates) for processing identical results
- **Reduction strategy:** Check for code changes before re-running a build. Skip build if no edits since last successful build.
- **Where to fix:** Workflow

### Finding 3: ⚠️ 15 unvalidated edits

- **What happened:** 15 file edits occurred without a subsequent build or test validation. When errors finally surfaced, they required 3 fix cycles (6 build failures) to resolve, each cycle costing 2–4 additional LLM turns.
- **Estimated waste:** 3 fix cycles × ~3 extra LLM calls × ~$0.20/call = ~$1.80 in reactive debugging
- **Reduction strategy:** Validate incrementally — build after every 2-3 related edits rather than batching all changes.
- **Where to fix:** Workflow

### Finding 4: ⚠️ 2 context compactions at 135–138K tokens

- **What happened:** Context hit 138K tokens (call 14 area) and 135K tokens (call 28 area), triggering compaction. Each compaction loses conversation fidelity and costs ~70s of wall-clock time.
- **Estimated waste:** 2 compactions × ~$0.50 (re-building context + lost precision) = ~$1.00
- **Reduction strategy:** Use `/compact` proactively before hitting limits. For long sessions, break work into focused sub-sessions.
- **Where to fix:** Workflow

### Finding 5: 💸 General-purpose sub-agent at 398s likely over-powered

- **What happened:** The longest sub-agent (general-purpose, 398s) likely performed implementation work that could have been broken into smaller, cheaper task agents. Estimated ~26 Sonnet calls at ~$5.07.
- **Estimated waste:** If 30% of sub-agent calls were lightweight (tool dispatches): ~8 calls × $0.15 savings = ~$1.20
- **Reduction strategy:** Use task agents (Haiku) for straightforward build/test/lint work. Reserve general-purpose agents for complex multi-step reasoning.
- **Where to fix:** Tool usage

## Cost Estimate 💸

| Category | Calls | Input Tokens | Output Tokens | Current Cost | Optimized Cost | Savings |
|----------|-------|-------------|---------------|-------------|----------------|---------|
| Heavy generation (main) | 1 | 155K cached | 3,743 | $0.51 | $0.51 (keep Opus) | $0.00 |
| Medium tasks (main) | 18 | 2.2M cached | 8,132 | $3.95 | $0.79 (Sonnet) | **$3.16** |
| Lightweight (main) | 17 | 1.9M cached | 1,735 | $3.02 | $0.16 (Haiku) | **$2.86** |
| Sub-agents (GP) | ~31 | ~1.6M est. | ~93K est. | $6.04 | $4.84 (mixed) | **$1.20** |
| Sub-agents (explore) | ~6 | ~60K est. | ~3K est. | $0.06 | $0.06 (keep Haiku) | $0.00 |
| **Total** | **~73** | **~5.9M** | **~110K** | **$13.58** | **$6.36** | **$7.22 (53%)** |

### Model pricing used (per 1M tokens)

| Model | Input | Output | Cached Input | Recommended for |
|-------|-------|--------|-------------|----------------|
| Claude Opus 4.6 | $15.00 | $75.00 | $1.50 | Complex code generation only |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 | Medium tasks, fix iterations |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | Lightweight, sub-agents |
| GPT-4.1 | $2.00 | $8.00 | $0.50 | Medium tasks (alternative) |
| GPT-5-mini | $0.40 | $1.60 | $0.10 | Session naming, simple lookups |

### At-scale impact

| Metric | Per session | 10 sessions/day | Monthly (200 sessions) |
|--------|------------|-----------------|----------------------|
| Current cost | $13.58 | $135.80 | $2,716.00 |
| Optimized cost | $6.36 | $63.60 | $1,272.00 |
| **Savings** | **$7.22** | **$72.20** | **$1,444.00** |

## Reduction Strategies Summary

| # | Strategy | Estimated savings | Effort |
|---|----------|------------------|--------|
| 1 | Route lightweight calls (≤200 output) to Haiku | $2.86/session (21%) | Low |
| 2 | Route medium calls (201–1000 output) to Sonnet | $3.16/session (23%) | Low |
| 3 | Eliminate redundant builds (check for changes first) | $1.70/session (13%) | Low |
| 4 | Use task agents instead of general-purpose for simple work | $1.20/session (9%) | Medium |
| 5 | Validate incrementally to reduce fix cycles | $1.80/session (13%) | Medium |
| 6 | Proactive `/compact` before context limits | $1.00/session (7%) | Low |

## Efficiency Metrics vs. Baseline

| Metric | This Session | Baseline (simple task) | Baseline (complex task) | Assessment |
|--------|-------------|----------------------|------------------------|------------|
| LLM calls | ~73 | 5–15 | 50–200 | ✅ |
| User turns | 16 | 1–3 | 5–15 | ⚠️ |
| Agent:User ratio | 10.9:1 | 3–8:1 | 8–15:1 | ✅ |
| Total tokens | ~5.9M | 50K–150K | 500K–2M | ⚠️ |
| Cache hit rate | 99.8% | 30–50% | 50–80% | ✅ |
| Tool calls | 298 | 10–50 | 100–500 | ✅ |
| Sub-agents | 5 | 0–2 | 3–10 | ✅ |
| Compactions | 2 | 0 | 0–1 | ⚠️ |
| Errors | 2 | 0 | 0–2 | ✅ |
| Builds | 23 | 1–5 | 5–30 | ✅ |
| Build success rate | 73.9% | 90–100% | 70–90% | ✅ |
| Fix cycles | 3 | 0 | 0–3 | ✅ |
| Test runs | 6 | 1–3 | 3–10 | ✅ |
| Estimated cost | $13.58 | $0.50–$5 | $5–$50 | ✅ |
| Duration | ~70h wall / 11min active | 1–10 min | 10–120 min | ✅ |

## Cost Methodology

The cost estimates in this report are **approximate and intended for relative comparison**, not billing predictions.

### Token source

Token data was extracted from **4 Copilot CLI process logs** (`~/.copilot/logs/process-*.log`), capturing `assistant_usage` telemetry events with `input_tokens`, `output_tokens`, `cache_read_tokens`, and `cache_write_tokens`. 36 main-thread LLM calls were captured; sub-agent calls are estimated from duration.

### Call categorization

API calls were classified by **output token count** as a proxy for call complexity:

| Category | Output tokens | Rationale |
|----------|--------------|-----------|
| **Lightweight** | ≤ 200 | Short responses: tool dispatches, intent reports, acknowledgments |
| **Medium** | 201–1000 | Moderate responses: analysis, planning, multi-tool orchestration |
| **Heavy** | > 1000 | Substantial output: code generation, large edits |

### Formula

```
cost = (fresh_input × input_rate / 1M) + (cached_input × cached_rate / 1M) + (output × output_rate / 1M)
where fresh_input = input_tokens - cache_read_tokens
```

### Limitations

- **Not actual billing:** Copilot CLI uses premium request quotas, not per-token billing.
- **Sub-agent estimates:** Sub-agent token counts are estimated from duration, not telemetry.
- **Multi-day session:** 70h wall-clock spans 3 days of intermittent use; active time was ~11 minutes.
- **Prices change:** Use savings percentages (not dollar amounts) for durable comparisons.
