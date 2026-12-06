# AGY-Token Monitor

**English** | [简体中文](./README.zh-CN.md)

**100% local, read-only token usage, context load, and prompt-cache telemetry cockpit for Antigravity.**

AGY-Token Monitor inspects your local Antigravity session transcripts (`~/.gemini/antigravity/brain/<session-id>/.system_generated/logs/transcript.jsonl`) completely offline using incremental byte-offset scanning and delivers an interactive MCP App dashboard inside both the **Auxiliary Pane (`aux_pane`)** and **Full-Page (`global`)** views.

![AGY-Token Monitor Dashboard (English)](./assets/preview-en.jpg)

---

## Privacy & Security Guarantee

- **100% Local Read-Only**: Never modifies or deletes original session transcripts.
- **Zero External Network Calls**: Zero telemetry, zero analytics, and zero external CDN links (the interactive UI is bundled into a single self-contained HTML file).
- **Local Index Cache**: Stores only aggregated incremental counters in `${PLUGIN_DATA}/index-cache.json`.
- **Safe Exports**: CSV exports include UTF-8 BOM and CWE-1236 formula-injection neutralization.

---

## Requirements

- **Node.js >= 20** available on `PATH` (`node`)
- Antigravity App / Antigravity CLI / Antigravity IDE with MCP Apps support

---

## Installation

Install directly via the Antigravity CLI:

```bash
agy plugin install https://github.com/VocieNull/AG-token-monitor
```

Or install **AGY-Token Monitor** from the Antigravity Marketplace once listed.

---

## Features

- **Active Context Cockpit**: 240° gauge with warning (`150k`) & critical (`250k`) threshold markers, cache hit rate, and one-click `/compact` reminder.
- **5-Hour Rolling Budget & Runway**: Real-time billable token consumption, burn rate (`tokens/min`), estimated runway, and earliest quota recovery timestamp.
- **Interactive Native SVG Charts**:
  - 30-day usage trend (`Stacked` / `Billable` / `Cost` views) with hover & keyboard tooltips
  - 24-hour local activity heatmap with peak-hour detection
  - Model share proportion bar and sortable breakdowns
- **Session Drill-Down Drawer**: Inspect any session's turn-by-turn context growth, cache-hit trend, compaction events, model switches, and tool call frequency.
- **Prompt Cache Drop Forensics**: Automatically flags turns where cache hit rate drops from `>=60%` to `<10%`.
- **Bilingual UI Toggle**: Launches in pure English by default with a subtle `EN / 中文` switch in the top-right header.

---

## Included MCP Tools

| Tool | Description |
| --- | --- |
| `open_token_monitor` | Opens the interactive AGY-Token Monitor MCP App UI (`aux_pane` & `global`) and returns a live summary |
| `get_token_usage_summary` | Returns today, 5-hour rolling budget, active context load, and model usage summaries |
| `get_session_detail` | Parses turn-by-turn token usage, compactions, model switches, and tool calls for a session |
| `diagnose_monitor` | Verifies log directory readability, cache health, skipped malformed lines, and recent warnings |

Internal UI-only app tools (`app_refresh_stats`, `app_export_csv`, `app_export_json`, `app_export_markdown`, `app_get_session_detail`, `app_reset_cache`) power in-panel interactions.

---

## Optional Configuration (CLI Flags / Environment Variables)

You can customize thresholds, currency, or log paths via environment variables if needed:

- `AG_TOKEN_MONITOR_BRAIN_PATH`: Custom brain directory path (defaults to `~/.gemini/antigravity/brain`)
- `AG_TOKEN_MONITOR_CURRENCY`: `USD` (default) or `CNY`
- `AG_TOKEN_MONITOR_USD_TO_CNY_RATE`: Local conversion rate when `CNY` is selected (default `7.25`)
- `AG_TOKEN_MONITOR_CONTEXT_WARNING`: Context warning threshold in tokens (default `150000`)
- `AG_TOKEN_MONITOR_CONTEXT_CRITICAL`: Context critical threshold in tokens (default `250000`)
- `AG_TOKEN_MONITOR_FIVE_HOUR_BUDGET`: 5-hour rolling alert budget in billable tokens (default `2000000`)
- `AG_TOKEN_MONITOR_LOCALE`: `en` (default) or `zh` for server text summaries

---

## Example Prompts

- *"Open the Token Monitor dashboard to inspect active context load and 30-day trends"*
- *"Summarize today's token usage, 5-hour burn rate, and which session used the most quota"*
- *"Run local monitor diagnostics and check for any prompt cache drop alerts"*

---

## License

MIT License — see [LICENSE](./LICENSE).
