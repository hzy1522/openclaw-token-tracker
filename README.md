# Token Tracker

Track and report token usage across OpenClaw cron jobs and sessions.

## What it does

Token Tracker aggregates token consumption from your OpenClaw cron job run histories, giving you a clear picture of:

- Per-job token totals
- Per-model breakdowns
- Per-provider breakdowns
- Overall stats across any time range

## How it works

It leverages OpenClaw's native `cron runs` data — each cron run already reports `usage.input_tokens`, `usage.output_tokens`, `usage.total_tokens`, `model`, and `provider`. The skill pulls this data across all your cron jobs, aggregates it, and presents a clean summary.

## Usage

Once installed, just ask your agent:

> "Check my token usage for this week"
> "How many tokens did the recruitment assistant use today?"
> "Show me token stats by model for the last month"

The skill will:

1. Discover all enabled cron jobs via `cron list`
2. Pull run histories via `cron runs` (with pagination if needed)
3. Aggregate and present the summary

## Example Output

```
📊 Token 用量报告 (2026-05-12 ~ 2026-05-19)

### 🔵 AI每日简报
  2026-05-19 22:54  deepseek-v4-flash    34,747 tokens  ✅
  2026-05-17 18:54  ark-code-latest      30,651 tokens  ✅
  ...

### 🟠 招聘助手
  2026-05-19 23:00  deepseek-v4-flash    42,070 tokens  ✅
  ...

### 📐 按 Provider
  minimax-cn                           254,829 tokens
  dee-seek                             117,129 tokens
  doubao-hermes                         53,126 tokens

🔥 一周总消耗: 425,084 tokens | 📈 平均每次: 28,338 tokens
```

## Installation

### Via ClawHub

```bash
clawhub install token-tracker
```

### Manual

```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/hzy1522/openclaw-token-tracker.git token-tracker
```

## Requirements

- OpenClaw Gateway with cron job support
- At least one enabled cron job with usage tracking

## License

MIT
