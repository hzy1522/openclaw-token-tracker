---
name: token-tracker
description: "Track and report token usage across cron jobs and sessions."
metadata:
  license: MIT
  homepage: "https://github.com/hzy1522/openclaw-token-tracker"
---

# Token Tracker

Track token usage across all cron jobs and recent sessions. Aggregate by model, provider, time period, or job.

## Workflow

1. Ask user what scope: all jobs, specific job, time range (today / week / month).
2. Call `cron list` to discover all enabled cron jobs.
3. Call `cron runs` for each target job. Page if `hasMore: true`.
4. Extract `usage.input_tokens`, `usage.output_tokens`, `usage.total_tokens`, `model`, `provider`, `status`, `ts` from each run.
5. Aggregate: per-job subtotals, per-model breakdown, per-provider breakdown, grand total.
6. Present summary with emoji and clean formatting.

## Summary format

```
📊 Token 用量报告 (YYYY-MM-DD ~ YYYY-MM-DD)

## Per-job
- Job name: N runs, N success, total tokens

## Per-model
- provider/model: tokens

## Per-provider
- provider: tokens

🔥 Total: X tokens | 📈 Avg/run: X tokens
```

## Notes

- `cron runs` returns newest first. Use paging for large histories.
- `usage.total_tokens` may differ from input+output due to provider counting — use what the provider reports.
- Failed runs without `usage` field should be excluded from totals.
- Session-level usage (`session_status`) only reflects current session; cron run history is the primary data source.
- Consider also pulling `sessions_list` usage for manually triggered sessions if available.
