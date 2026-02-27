# LLM Efficiency Report — Split Changes Into Smaller PRs (02/24/2026)

## LLM Usage Summary

| Metric | Value |
|--------|-------|
| **Session** | Split feature/simulator-enhancements into smaller PRs |
| **Session ID** | `6fab7afa-7b82-48e6-81bb-6aada991b73c` |
| **Repository** | Redth/AppleDev.Tools |
| **Branch** | feature/simulator-enhancements → multiple PR branches |
| **Copilot Version** | 0.0.416 |
| **Primary Model** | Claude Opus 4.6 (100% of calls) |
| **Total LLM calls** | 710 |
| **User turns** | 53 |
| **Agent turns** | 657 (ratio: 12.4:1 agent:user) |
| **Total session duration** | ~70 hours (multi-day, async) |
| **Aggregate LLM time** | ~87 min (sum of all call durations) |
| **Total tokens** | 73,574,890 input + 196,638 output = **73,771,528 total** |
| **Cached tokens** | 67,163,019 (91.3% of input) |
| **Estimated cost** | 💸 **$211.67** — [see Cost Methodology](#cost-methodology) |
| **Avg call duration** | 7.4 sec |
| **Longest call** | 84 sec (Claude Opus 4.6, agent — initial codebase analysis) |
| **Tool executions** | 876 total (bash: 423, edit: 113, view: 99) |
| **Sub-agents spawned** | 0 |
| **Context compactions** | 4 |
| **Errors** | 0 |

### LLM Call Distribution

| Model | Calls | Input Tokens | Output Tokens | Cache Read | % of Cost |
|-------|-------|-------------|---------------|------------|-----------|
| Claude Opus 4.6 | 710 | 73,574,890 | 196,638 | 67,163,019 | 100% |
| **Total** | **710** | **73,574,890** | **196,638** | **67,163,019** | **100%** |

### Call Categorization by Output Size

| Category | Calls | Avg Output Tokens | % of Total Cost | Recommended Model |
|----------|-------|-------------------|-----------------|-------------------|
| Lightweight (output ≤ 200) | 416 (59%) | ~78 | 58.7% ($124) | Haiku / GPT-5-mini |
| Medium (output 201–1000) | 268 (38%) | ~481 | 36.4% ($77) | Sonnet / GPT-4.1 |
| Heavy (output > 1000) | 26 (4%) | ~2,644 | 4.9% ($10) | Current model (keep) |

## Efficiency Verdict: ⚠️ Good cache rate, but single premium model for everything

This was a complex, multi-day session (53 user turns, 4 PRs created/merged, extensive CI monitoring) that achieved an excellent 91.3% cache hit rate. However, using Claude Opus 4.6 for **all 710 calls** — including 416 lightweight calls that just checked CI status, read tool output, or made simple decisions — inflated cost by ~$179. The 12.4:1 agent:user ratio is within baseline for complex work, but ~400 minutes was spent waiting for CI with periodic LLM poll calls.

## Waste Findings

### Finding 1: 💸 Single Premium Model for All Calls

- **What happened:** 100% of 710 LLM calls used Claude Opus 4.6 ($15/$75 per 1M tokens). 416 lightweight calls (≤200 output tokens — CI status checks, tool result processing, report_intent) used the same premium model as complex code generation.
- **Estimated waste:** $117.55 on lightweight calls + $61.64 on medium calls = **$179.19** that could be saved
- **Reduction strategy:** Route lightweight calls (CI polling, status checks, simple tool decisions) to Haiku ($0.80/$4.00). Route medium calls (analysis, multi-tool orchestration) to Sonnet ($3.00/$15.00). Keep Opus only for heavy code generation (26 calls).
- **Where to fix:** Model selection

### Finding 2: ⚠️ CI Polling Burn — ~400 Minutes of Wait-Then-Check Loops

- **What happened:** ~70 long-running bash/read_bash calls (>120s each) totaling ~400 minutes were CI wait loops — `sleep N && gh run view`. Each poll cycle triggered 1-3 LLM calls to process the result and decide whether to wait more. Over 53 user turns, this generated dozens of low-value LLM round-trips.
- **Estimated waste:** ~50-80 LLM calls × ~$0.25 avg = **~$15-20** in polling overhead
- **Reduction strategy:** Use a single `gh run watch` or webhook-based CI monitor instead of repeated sleep+check+LLM-decide loops. Alternatively, batch CI checks: wait the full expected duration (e.g., 45 min for SimCtlComplexTests), then check once.
- **Where to fix:** Workflow

### Finding 3: ⚠️ 4 Context Compactions

- **What happened:** Context hit ~135-140K tokens 4 times, triggering compaction. Each compaction loses conversation fidelity and forces the LLM to re-establish context from the summary. In a multi-day session spanning 3+ days, this is somewhat expected but indicates the context window was under pressure.
- **Estimated waste:** ~4 × 5K extra tokens to re-establish context = **~20K tokens (~$0.30)** — low dollar cost, but fidelity loss may have caused redundant work
- **Reduction strategy:** Use `/compact` proactively before hitting the limit. For multi-day sessions, consider starting fresh sessions for distinct phases (e.g., one session per PR).
- **Where to fix:** Workflow

### Finding 4: ⚠️ High Repeated Context (674/710 consecutive calls with ~same input)

- **What happened:** 674 out of 710 consecutive call pairs had input tokens within 5% of each other. This is expected with good caching (91.3%), but indicates the LLM re-sent nearly identical context on almost every call. The high cache rate mitigates the cost, but each call still incurs output token charges at Opus rates.
- **Estimated waste:** Minimal due to 91.3% cache rate — the system is working as designed. This is informational.
- **Reduction strategy:** Already well-optimized via caching. No action needed.
- **Where to fix:** N/A

### Finding 5: 💸 Zero Sub-Agents Despite Many Parallel-Eligible Tasks

- **What happened:** No sub-agents were used in 710 calls. Tasks like "check CI status", "read file contents", "compare branches" could have been delegated to cheaper Haiku-powered explore agents, freeing the main Opus context for decisions.
- **Estimated waste:** Opportunity cost — sub-agents at Haiku pricing (~$0.05/call) vs. Opus main context (~$0.30/call) for 50+ simple lookups = **~$12.50**
- **Reduction strategy:** Use `task` tool with `explore` agent for codebase lookups, file comparisons, and CI status checks. Each saves ~$0.25 vs. doing it in the main Opus context.
- **Where to fix:** Tool usage

## Cost Estimate 💸

| Category | Calls | Input Tokens | Output Tokens | Current Cost | Optimized Cost | Savings |
|----------|-------|-------------|---------------|-------------|----------------|---------|
| Heavy generation | 26 | 2,120,485 | 68,728 | $10.44 | $10.44 (keep Opus) | $0.00 |
| Medium tasks | 268 | 19,523,607 | 128,902 | $77.05 | $15.41 (Sonnet) | **$61.64** |
| Lightweight | 416 | 51,930,798 | 32,458 | $124.18 | $6.62 (Haiku) | **$117.55** |
| **Total** | **710** | **73,574,890** | **196,638** | **$211.67** | **$32.47** | **$179.19 (85%)** |

### Model pricing used (per 1M tokens)

| Model | Input | Output | Cached Input | Recommended for |
|-------|-------|--------|-------------|----------------|
| Claude Opus 4.6 | $15.00 | $75.00 | $1.50 | Complex code generation only |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 | Medium tasks, fix iterations |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | Lightweight, sub-agents |

### At-scale impact

| Metric | Per session | 10 sessions/day | Monthly (200 sessions) |
|--------|------------|-----------------|----------------------|
| Current cost | $211.67 | $2,116.70 | $42,334.00 |
| Optimized cost | $32.47 | $324.70 | $6,494.00 |
| **Savings** | **$179.19** | **$1,792.00** | **$35,840.00** |

## Reduction Strategies Summary

| # | Strategy | Estimated savings | Effort |
|---|----------|------------------|--------|
| 1 | Route lightweight calls to Haiku | $117.55/session (56%) | Low — model config |
| 2 | Route medium calls to Sonnet | $61.64/session (29%) | Low — model config |
| 3 | Use sub-agents for lookups | ~$12.50/session (6%) | Low — prompt change |
| 4 | Batch CI polling (fewer check cycles) | ~$15-20/session (8%) | Medium — workflow change |
| 5 | Proactive `/compact` or session splitting | Prevents fidelity loss | Medium — workflow change |

## Efficiency Metrics vs. Baseline

| Metric | This Session | Baseline (simple task) | Baseline (complex task) | Assessment |
|--------|-------------|----------------------|------------------------|------------|
| LLM calls | 710 | 5–15 | 50–200 | ❌ High (multi-day, 4 PRs) |
| User turns | 53 | 1–3 | 5–15 | ❌ High (expected for scope) |
| Agent:User ratio | 12.4:1 | 3–8:1 | 8–15:1 | ✅ Within complex baseline |
| Total tokens | 73.8M | 50K–150K | 500K–2M | ❌ Very high (long session) |
| Cache hit rate | 91.3% | 30–50% | 50–80% | ✅ Excellent |
| Tool calls | 876 | 10–50 | 100–500 | ⚠️ High (CI monitoring) |
| Sub-agents | 0 | 0–2 | 3–10 | ⚠️ Underutilized |
| Compactions | 4 | 0 | 0–1 | ⚠️ Multi-day session |
| Errors | 0 | 0 | 0–2 | ✅ Clean |
| Estimated cost | $211.67 | $0.50–$5 | $5–$50 | ❌ Very high |
| Duration | ~70 hrs | 1–10 min | 10–120 min | ❌ Multi-day session |

## Cost Methodology

Token data was extracted from the Copilot CLI process log. Costs use publicly available list prices (early 2026) and are approximate — Copilot subscriptions use premium request quotas, not per-token billing. Formula: `cost = (fresh_input × input_rate / 1M) + (cached_input × cached_rate / 1M) + (output × output_rate / 1M)`. The 91.3% cache rate significantly reduces effective input cost. Savings percentages are more durable than dollar amounts.
