# LLM Efficiency Skill for Copilot CLI

A [Copilot CLI](https://docs.github.com/en/copilot/github-copilot-in-the-cli) skill that analyzes LLM usage in coding sessions and finds waste — unnecessary calls, token bloat, low cache hit rates, excessive agentic turns, sub-agent overhead, and context window pressure.

Produces a focused efficiency report with concrete reduction strategies and cost estimates.

## What You Get

- **LLM usage summary** — calls, tokens, cache rate, cost, duration
- **Dev loop analysis** — builds, tests, fix cycles, redundant runs
- **Waste findings** — up to 5 evidenced patterns with estimated savings
- **Reduction strategies** — ranked by savings, with effort levels
- **Cost modeling** — current vs. optimized cost with model recommendations

## Installation

Add this skill to any repo by copying the `.github/skills/llm-efficiency/` directory:

```bash
# From your repo root
mkdir -p .github/skills
cp -r path/to/llm-efficiency-skill/.github/skills/llm-efficiency .github/skills/
```

Or reference it directly if your Copilot CLI supports remote skills.

## Usage

In any Copilot CLI session:

```
Analyze LLM efficiency for this session
```
```
How can I reduce token usage in my last session?
```
```
Why was that session so expensive?
```
```
Analyze LLM efficiency for session 83484b7c
```

### Trigger Phrases

The skill activates on: "LLM efficiency", "reduce tokens", "token waste", "LLM cost analysis", "optimize LLM calls", "why so many calls", "token usage report", "reduce LLM cost", "session efficiency", "analyze session cost", "expensive session".

## Example Output

See [`examples/gesture-architecture-session.md`](examples/gesture-architecture-session.md) for a real-world report analyzing a 192-turn session that built a 3-layer gesture architecture (~1800 lines of code, 42 tests).

Key findings from that analysis:
- 113 agent turns on a single user message (excessive planning loop)
- Opus used for all calls including lightweight ones
- 8 redundant builds with no code changes
- Estimated **24% cost savings** possible with model selection + workflow changes

## How It Works

1. **Extraction script** (`scripts/extract_session_metrics.py`) parses Copilot CLI session data:
   - `events.jsonl` — session events, user/assistant messages, tool calls
   - `workspace.yaml` — session metadata
   - Process logs (`~/.copilot/logs/`) — LLM call telemetry with token counts

2. **Analysis** classifies waste patterns against baselines and quantifies savings

3. **Report** is generated as markdown with tables, metrics, and actionable strategies

## Structure

```
.github/skills/llm-efficiency/
├── SKILL.md                              # Skill definition + report template
└── scripts/
    └── extract_session_metrics.py        # Session metrics extraction script
```

## Requirements

- Python 3.8+
- Copilot CLI session data (`~/.copilot/session-state/`)
- Process logs for token-level telemetry (`~/.copilot/logs/`)

## License

MIT
