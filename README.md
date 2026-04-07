# claude-cost-report

A Claude Code skill that analyzes your local token usage and generates an HTML cost report.

## What it does

Run `/cost-report` in Claude Code → a dark-themed HTML report opens in your browser showing:

- **Overview**: total estimated cost, API call count, most expensive model, cache savings
- **Top 10 Sessions**: cost / model / duration / cache read / project path / first prompt (click to view full)
- **Top 10 Projects**: cost breakdown with CSS bar chart
- **Per-model breakdown**: input / cache_create / cache_read / output tokens and cost
- **Anomaly detection**: sessions with output > 500K tokens (possible runaway loops)
- **Savings suggestions**: 3 concrete tips based on your actual data

Coverage: last 30 days. Data sources: `~/.claude/projects/**/*.jsonl` and `~/.claude/usage-data/session-meta/*.json`.

> **Note**: This is an estimated cost based on pay-as-you-go API pricing. If you use a subscription plan (Pro/Max/Team), your actual bill is a fixed monthly fee — this report shows relative usage only.

## Install

```
/install-plugin github:doem97/claude-cost-report
```

Or manually clone into `~/.claude/plugins/repos/claude-cost-report`.

## Usage

```
/cost-report
```

Fully automatic — no interaction required. Opens `~/.claude/cost-report.html` when done.

## Pricing table (hardcoded, per million tokens)

| Model | input | cache_create | cache_read | output |
|-------|-------|--------------|------------|--------|
| claude-opus-4-6 | $15 | $18.75 | $1.50 | $75 |
| claude-sonnet-4-6 | $3 | $3.75 | $0.30 | $15 |
| claude-haiku-4-5-20251001 | $0.8 | $1.0 | $0.08 | $4 |

Unknown models default to Sonnet pricing. Update the `PRICING` dict in `SKILL.md` when Anthropic changes prices.

## Requirements

- Python 3.6+ (stdlib only, no pip installs needed)
- macOS or Linux
