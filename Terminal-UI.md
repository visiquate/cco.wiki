# Terminal UI (TUI)

## Overview

CCO includes an interactive terminal user interface (TUI) for monitoring costs, tracking conversations, and viewing agent activity. The TUI runs natively in your terminal via `cco monitor dashboard`.

## Getting Started

### Launching the Dashboard

```bash
# Start the cost monitoring daemon (if not already running)
cco monitor start

# Open the interactive dashboard
cco monitor dashboard
```

### Dashboard Sections

The TUI dashboard displays multiple sections:

1. **Overall Summary** -- Total costs, token usage, and conversation count
2. **Cost by Project** -- Per-project cost breakdown
3. **Cost by Model** -- Cost distribution across Opus, Sonnet, and Haiku tiers
4. **Recent Conversations** -- Latest Claude Code sessions with costs and message counts
5. **Subagent Threads** -- Agent activity under each conversation (NEW in v2026.2.20)

## New Features (v2026.2.20)

### Subagent Thread Visualization

Subagent threads now appear as indented tree lines under their parent conversations:

```
  Conversation: "Build REST API"              $2.34   45 msgs
    ├─ [haiku]  python-specialist  "Implement FastAPI endpoints"    $0.12   8 msgs
    ├─ [sonnet] security-auditor   "Review authentication"          $0.45   12 msgs
    ├─ [sonnet] tdd-coding-agent   "Write test suite"               $0.38   10 msgs
    └─ [haiku]  technical-writer   "Document API endpoints"         $0.08   5 msgs
```

Each subagent thread shows:
- **Model tier** -- haiku, sonnet, or opus
- **Agent type** -- The specialized agent name
- **Description** -- Task description from the Task tool call
- **Message count** -- Number of messages in the subagent thread
- **Cost** -- Per-agent cost for that thread

### Time-Filtered Views

All dashboard sections now respect time range filters:

| Filter | Description |
|--------|-------------|
| **Today** | Current day only |
| **This Week** | Current week (Monday-Sunday) |
| **This Month** | Current calendar month |
| **All Time** | No filter (default) |

Time filtering applies to:
- Overall Summary totals
- Cost by Project breakdown
- Cost by Model distribution
- Conversation list

### Conversation Title Detection

The dashboard now extracts meaningful conversation titles by skipping system-generated messages and using the first substantive user message as the title.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `q` / `Esc` | Quit dashboard |
| `↑` / `↓` | Navigate conversations |
| `Tab` | Switch between sections |
| `t` | Cycle time filter (today/week/month/all) |

## Troubleshooting

### Dashboard Shows No Data

1. Ensure the daemon is running: `cco monitor status`
2. Check that Claude Code sessions have run since daemon started
3. Verify JSONL files exist: `ls ~/.claude/projects/`

### Costs Not Updating

1. The daemon reads JSONL files periodically
2. Restart the daemon: `cco monitor restart`
3. Check daemon logs for errors

---

See also:
- [Terminal UI Development](Terminal-UI-Development)
- [Cost Analysis](Cost-Analysis)
- [Features Overview](Features-Overview)
