# LLM Efficiency Report — Run MAUI App (02/24/2026)

## LLM Usage Summary

| Metric | Value |
|--------|-------|
| **Session** | Run MAUI App → 3-layer gesture architecture |
| **Session ID** | `83484b7c-1d89-4562-bb01-40db1e16e303` |
| **Repository** | mono/SkiaSharp.Extended |
| **Branch** | copilot/copy-skia-to-maui |
| **Copilot Version** | 0.0.416 |
| **Primary Model** | Claude Opus 4.6 |
| **Total LLM calls** | ~192 (9 captured in process logs; 191 assistant messages in events) |
| **User turns** | 12 |
| **Agent turns** | ~192 (ratio: 16:1 agent:user) |
| **Total session duration** | ~69 hr 41 min (spread over 3 days with idle time; active ~2.5 hr) |
| **Aggregate LLM time** | ~65s captured (est. ~20–25 min total based on 192 calls × 7.3s avg) |
| **Total tokens** | est. ~324K input + ~93K output = **~417K total** ⚠️ |
| **Cached tokens** | est. ~227K (~70% of input) |
| **Estimated cost** | 💸 **~$8.74** — [see Cost Methodology](#cost-methodology) |
| **Avg call duration** | ~7.3s (from 9 captured calls) |
| **Longest call** | 11.9s (claude-opus-4.6, agent) |
| **Tool executions** | 267 total (view: 79, bash: 49, edit: 30, report_intent: 25, sql: 24) |
| **Sub-agents spawned** | 5 (3 explore, 2 general-purpose) |
| **Context compactions** | 1 (at 138K tokens) |
| **Errors** | 2 (408 request timeout) |

> ⚠️ Token data is estimated from events.jsonl content (process logs rotated). See [Cost Methodology](#cost-methodology).

### Dev Loop Summary

| Metric | Value |
|--------|-------|
| **Builds** | 23 total (17 succeeded, 6 failed) |
| **Tests** | 6 total (6 passed runs, 0 failed runs) |
| **Build success rate** | 73.9% |
| **Fix cycles** | 3 (consecutive build failures requiring code fixes) |
| **Redundant builds** | 8 (same build run with no code changes between) |
| **Total build time** | 5 min 8 sec (0.1% of session wall time; ~3.5% of active time) |
| **Total test time** | 53 sec |
| **Unvalidated edits** | 12 edits without subsequent build/test |
| **Test results (last run)** | 246 passed, 0 failed |

### LLM Call Distribution

| Model | Calls | Input Tokens | Output Tokens | Cache Read | % of Cost |
|-------|-------|-------------|---------------|------------|-----------|
| Claude Opus 4.6 | ~192 | ~324K | ~93K | ~227K | 100% |
| **Total** | **~192** | **~324K** | **~93K** | **~227K** | **100%** |

### LLM Call Breakdown (user-initiated turns only)

| # | User Turn | Agent Turns | Notes |
|---|-----------|-------------|-------|
| 1 | "please run the maui app" | 5 | Build + run Mac Catalyst ✅ |
| 2 | "animate the zoom in" | 7 | Found code, added AnimateZoomTo ✅ |
| 3 | "where is the fling animation?" | 1 | Quick lookup, one answer ✅ |
| 4 | "look at sample vs engine" | 6 | 2 explore agents, analysis ✅ |
| 5 | "both tap and scroll" | 12 | Planning phase, 4 plan revisions |
| **6** | **"does fling track location?"** | **113** | **Massive: plan revisions + full implementation** |
| 7 | (compaction recovery) | 3 | Post-compaction resume |
| 8 | "friction inverted + sticker zoom" | 18 | Bug fixes, build, test, push |
| 9 | "double tap still selects + 2x speed" | 1 | Started fix but stalled (408 error) |
| 10 | (nudge) | 0 | 408 error retry |
| 11 | (nudge) | 13 | Completed fix, push |
| 12 | "analyze this session" | 13 | This efficiency analysis |

### Call Categorization by Output Size

| Category | Est. Calls | Avg Output Tokens | % of Total Cost | Recommended Model |
|----------|-----------|-------------------|-----------------|-------------------|
| Lightweight (output ≤ 200) | ~95 | ~80 | ~15% | Haiku / GPT-5-mini |
| Medium (output 201–1000) | ~65 | ~500 | ~35% | Sonnet / GPT-4.1 |
| Heavy (output > 1000) | ~32 | ~1,800 | ~50% | Current model (keep) |

## Efficiency Verdict: ⚠️ Moderately wasteful — excessive planning loop and redundant builds

This session accomplished substantial work (3-layer gesture architecture, ~1800 lines of code, 42 new tests, all passing) but spent **113 agent turns on a single user message** (turn 6) due to 7+ plan revisions. The 8 redundant builds and 12 unvalidated edits added unnecessary overhead. Estimated ~$8.74 could be reduced to ~$4.50 with better model selection and tighter planning.

## Waste Findings

### Finding 1: 💸 Excessive planning loop (113 agent turns on one question)

- **What happened:** User turn 6 ("does fling track location?") snowballed into the entire architecture design + implementation. The agent went through 7+ plan revisions (`exit_plan_mode` called 8 times, `ask_user` 3 times) before implementing. This single turn consumed ~59% of all agent turns.
- **Estimated waste:** ~40 unnecessary planning turns × ~1,500 tokens/turn = ~60K tokens, ~$2.00
- **Reduction strategy:** After 2 plan revisions, commit to an approach and start implementing. Ask a single focused question rather than revising the full plan each iteration.
- **Where to fix:** Workflow — break large design tasks into separate user turns rather than one mega-turn.

### Finding 2: 💸 Opus used for all calls including lightweight ones

- **What happened:** All ~192 LLM calls used Claude Opus 4.6. ~95 lightweight calls (report_intent, simple tool decisions, short answers) could use Haiku at 1/20th the cost.
- **Estimated waste:** ~95 calls × ~80 output tokens × ($75-$4)/1M = ~$0.51 output + cached input savings
- **Reduction strategy:** Use `model` parameter on sub-agents: `agent_type: "explore", model: "claude-haiku-4.5"`. report_intent calls and simple lookups don't need Opus.
- **Where to fix:** Model selection — sub-agents and lightweight calls should use cheaper models.

### Finding 3: 8 redundant builds with no code changes

- **What happened:** 8 builds were run consecutively without any file edits in between (e.g., re-running the same build command to re-check output, or building before launching without changes).
- **Estimated waste:** 8 builds × ~15s avg = 2 min wall time + 8 LLM round-trips to process results (~12K tokens)
- **Reduction strategy:** Cache the last build result. Only re-build after edits. Combine build+run into a single command.
- **Where to fix:** Workflow — trust `--no-build` for test runs after successful builds.

### Finding 4: Context compaction at 138K tokens

- **What happened:** The session hit context limits at 138K tokens during the massive turn 6, triggering a compaction. This lost conversation fidelity and required the agent to re-orient from the summary, adding ~3 extra turns.
- **Estimated waste:** ~3 recovery turns × 2K output tokens = ~6K tokens, ~$0.50
- **Reduction strategy:** Use `/compact` proactively before hitting limits. Split large tasks into separate sessions.
- **Where to fix:** Workflow — start a new session for the implementation phase after plan approval.

### Finding 5: 12 unvalidated edits

- **What happened:** 12 file edits were made without a subsequent build or test to validate. This led to 3 fix cycles where multiple errors were discovered together (e.g., `Math.Clamp` on netstandard2.0, missing `#region`, MAUI restore error).
- **Estimated waste:** 3 fix cycles × ~4 extra LLM calls × ~1K tokens = ~12K tokens, ~$0.60
- **Reduction strategy:** Build after every 2-3 file edits rather than batch-editing everything before validating.
- **Where to fix:** Workflow — validate incrementally to catch errors early.

## Cost Estimate 💸

| Category | Calls | Input Tokens | Output Tokens | Current Cost | Optimized Cost | Savings |
|----------|-------|-------------|---------------|-------------|----------------|---------|
| Heavy generation | ~32 | ~160K | ~58K | $5.40 | $5.40 (keep Opus) | $0.00 |
| Medium tasks | ~65 | ~115K | ~27K | $2.50 | $1.10 (Sonnet) | **$1.40** |
| Lightweight | ~95 | ~49K | ~8K | $0.84 | $0.14 (Haiku) | **$0.70** |
| **Total** | **~192** | **~324K** | **~93K** | **~$8.74** | **~$6.64** | **~$2.10 (24%)** |

### Model pricing used (per 1M tokens)

| Model | Input | Output | Cached Input | Recommended for |
|-------|-------|--------|-------------|----------------|
| Claude Opus 4.6 | $15.00 | $75.00 | $1.50 | Complex code generation only |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 | Medium tasks, fix iterations |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | Lightweight, sub-agents |

### At-scale impact

| Metric | Per session | 10 sessions/day | Monthly (200 sessions) |
|--------|------------|-----------------|----------------------|
| Current cost | $8.74 | $87.40 | $1,748 |
| Optimized cost | $6.64 | $66.40 | $1,328 |
| **Savings** | **$2.10** | **$21.00** | **$420** |

## Reduction Strategies Summary

| # | Strategy | Estimated savings | Effort |
|---|----------|------------------|--------|
| 1 | Limit plan revisions to 2, then implement | ~$2.00/session (23%) | Medium |
| 2 | Use Haiku for lightweight/explore calls | ~$0.70/session (8%) | Low |
| 3 | Use Sonnet for medium tasks | ~$1.40/session (16%) | Low |
| 4 | Eliminate redundant builds | ~2 min + $0.20/session | Low |
| 5 | Validate edits incrementally | ~$0.60/session (7%) | Low |

## Efficiency Metrics vs. Baseline

| Metric | This Session | Baseline (complex task) | Assessment |
|--------|-------------|------------------------|------------|
| LLM calls | ~192 | 50–200 | ✅ Within range |
| User turns | 12 | 5–15 | ✅ Good |
| Agent:User ratio | 16:1 | 8–15:1 | ⚠️ Slightly high (turn 6 skew) |
| Total tokens | ~417K | 500K–2M | ✅ Efficient for scope |
| Cache hit rate | ~70% (est.) | 50–80% | ✅ Good |
| Tool calls | 267 | 100–500 | ✅ Reasonable |
| Sub-agents | 5 | 3–10 | ✅ Good use of delegation |
| Compactions | 1 | 0–1 | ⚠️ Avoidable with session split |
| Errors | 2 | 0–2 | ✅ Acceptable (408 timeouts) |
| Builds | 23 | 5–30 | ✅ Within range |
| Build success rate | 73.9% | 70–90% | ⚠️ Borderline (netstandard2.0 issues) |
| Fix cycles | 3 | 0–3 | ✅ Acceptable |
| Test runs | 6 | 3–10 | ✅ Good |
| Estimated cost | ~$8.74 | $5–$50 | ✅ Reasonable for scope |
| Active duration | ~2.5 hr | 30–120 min | ✅ Efficient |

## Cost Methodology

Token data is **estimated from events.jsonl** content because process logs rotated during this 3-day session. Only 9 of ~192 LLM calls were captured in the process log.

**Estimation method:** Output tokens estimated by counting assistant message content + tool request JSON characters, divided by 4 (~4 chars/token). Input tokens estimated at 3.5× output with 70% cache hit rate (based on the 9 captured calls showing consistently high cache reads).

**Accuracy:** ±30%. Actual costs may vary. These estimates use publicly available list prices, not Copilot subscription pricing.
