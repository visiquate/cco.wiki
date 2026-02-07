# Model Override

Model Override transparently rewrites LLM model requests at the CCO proxy layer. When you request a specific model (like Claude Sonnet), CCO redirects that request to a more cost-effective model (like Claude Haiku) without any changes to your code.

## How It Works

```
Your Claude Code Request
         |
    CCO Proxy
         |
    Check: Is this model in override rules?
         |
    Yes --> Rewrite model parameter
    No  --> Pass through unchanged
         |
    Send to Anthropic API (with rewritten or original model)
         |
    Return response to Claude Code
```

Your code never changes. The override happens at the proxy before the request reaches Anthropic's API.

## Why Use Model Override

**Cost savings example (Sonnet to Haiku):**

- Before: $3.00 per 1M input tokens (Sonnet)
- After: $0.80 per 1M input tokens (Haiku)
- Savings: 73% cost reduction

For a typical 5-agent setup running 50 times per month:

| | Sonnet | Haiku |
|---|--------|-------|
| Monthly cost | ~$36 | ~$9.50 |
| Annual cost | ~$432 | ~$114 |
| **Savings** | | **$318/year** |

## Getting Started

### Prerequisites

- CCO proxy installed and built
- Claude Code configured to use CCO
- `ANTHROPIC_API_KEY` set in environment

### Step 1: Verify CCO Is Installed

```bash
ls -la config/model-overrides.toml
```

### Step 2: Start CCO with Model Overrides

```bash
cargo build --release
./target/release/cco run --port 3000
```

Expected output:

```
CCO started on http://localhost:3000
Dashboard: http://localhost:3000
Model overrides: enabled
Override rules loaded: 3
```

### Step 3: Configure Claude Code

```bash
export ANTHROPIC_API_BASE_URL=http://localhost:3000/v1
export ANTHROPIC_API_KEY=your-actual-api-key-here

# Verify
curl http://localhost:3000/health
```

### Step 4: Verify Overrides Are Active

```bash
curl http://localhost:3000/api/overrides/stats
```

Response:

```json
{
  "total_overrides": 47,
  "overrides_by_model": {
    "claude-sonnet-4.5-20250929": {
      "overridden_to": "claude-haiku-4-5-20251001",
      "count": 47
    }
  }
}
```

## Configuration Reference

Override rules are defined in `config/model-overrides.toml`. The file has four sections.

### [overrides] Section

Controls the core override functionality.

#### `enabled` (boolean, default: `true`)

Enables or disables all model overrides globally.

```toml
[overrides]
enabled = true
```

Set to `false` to temporarily disable overrides without removing rules.

#### `rules` (array of string pairs)

Each rule maps an original model name to a replacement model name. Rules are evaluated in order; the first match wins.

```toml
rules = [
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-4", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-3.5", "claude-haiku-4-5-20251001"],
]
```

**Model names are case-sensitive and must match exactly:**

- `claude-sonnet-4.5-20250929` -- correct
- `Claude-Sonnet-4.5-20250929` -- wrong (capital C)
- `claude-sonnet-4.5` -- wrong (missing date suffix)

**Adding custom rules:**

```toml
rules = [
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
    ["claude-opus-4-1-20250805", "claude-sonnet-4.5-20250929"],
]
```

**Disabling a specific rule:** Comment it out with `#`.

```toml
rules = [
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
    # ["claude-opus-4-1-20250805", "claude-sonnet-4.5-20250929"],
]
```

Place the most frequently used rules first for slight performance improvement.

### [analytics] Section

#### `log_overrides` (boolean, default: `true`)

Logs every model override to the console.

```
Model override: claude-sonnet-4.5-20250929 --> claude-haiku-4-5-20251001
Override count: 47 (cost saved: $18.50)
```

Set to `false` in production to reduce console noise.

#### `track_statistics` (boolean, default: `true`)

Tracks override statistics queryable via the `/api/overrides/stats` endpoint. Keep enabled in all environments.

#### `report_format` (string: `"json"`, `"text"`, or `"silent"`)

Controls console output format:

- `json` -- machine-readable, suitable for log aggregation
- `text` -- human-readable format
- `silent` -- no console output (statistics still tracked)

### [per_model_rules] Section

Reserved for future use. Will enable fine-grained per-model configuration such as time-window-based overrides and percentage-based routing.

### [override_statistics] Section

Populated at runtime by CCO. Do not edit manually.

## Common Configuration Scenarios

### Maximum Cost Savings

Override all expensive models to the cheapest available:

```toml
[overrides]
enabled = true
rules = [
    ["claude-opus-4-1-20250805", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
]
```

### Conservative Approach

Only override Sonnet; preserve Opus for complex tasks:

```toml
[overrides]
enabled = true
rules = [
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
]
```

### Development vs Production

Use separate configuration files per environment:

```bash
DEV_CONFIG="config/model-overrides.dev.toml"
PROD_CONFIG="config/model-overrides.prod.toml"

./target/release/cco --config $DEV_CONFIG
```

## Complete Example Configuration

```toml
[overrides]
enabled = true
rules = [
    # Sonnet --> Haiku (73% cost savings)
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-4", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-3.5", "claude-haiku-4-5-20251001"],

    # Opus --> Sonnet (80% cost savings) - uncomment to enable
    # ["claude-opus-4-1-20250805", "claude-sonnet-4.5-20250929"],
]

[analytics]
log_overrides = true
track_statistics = true
report_format = "json"
```

## Monitoring Overrides

### Dashboard

Open `http://localhost:3000` in your browser. The "Model Overrides" section shows override count, affected models, and cost savings.

### API Endpoint

```bash
curl http://localhost:3000/api/overrides/stats
```

### Console Logs

When `log_overrides = true`, watch the CCO terminal for override messages.

## Performance Impact

| Metric | Impact |
|--------|--------|
| Override lookup | Less than 1ms |
| Request latency | No additional latency |
| Cache behavior | Unchanged (uses overridden model) |
| Memory usage | Negligible |

Haiku is faster than Sonnet for most tasks, so response times may improve.

## Cache Behavior with Overrides

Cache keys use the **overridden model**, not the original:

```
Request 1: model=sonnet --> overridden to haiku --> cached as "haiku"
Request 2: model=sonnet --> overridden to haiku --> cache hit (0 cost)
```

Cache works correctly with overrides enabled, and cost tracking is accurate.

## FAQ

**Will this affect output quality?**
Not significantly. Haiku is highly capable for documentation, basic coding, and code review tasks that make up most Orchestra workloads.

**Can I override multiple models?**
Yes. Add as many rules as needed to the `rules` array.

**What happens to cached responses?**
Cache keys use the overridden model, so responses are properly cached by the actual model used.

**Can overrides fail?**
No. Model overrides are a simple string replacement before the request is sent. If the override configuration is invalid, the request is not sent (fail-safe).

**Do overrides work with Claude Code?**
Yes. As long as Claude Code points to `ANTHROPIC_API_BASE_URL=http://localhost:3000/v1`, overrides apply automatically.

## Troubleshooting

### Overrides Not Being Applied

1. Verify `enabled = true` in the `[overrides]` section
2. Confirm model names match exactly (case-sensitive)
3. Restart CCO after configuration changes
4. Confirm Claude Code uses CCO: `echo $ANTHROPIC_API_BASE_URL`
5. Check health: `curl http://localhost:3000/health`

### Claude Code Cannot Reach CCO

1. Verify CCO is running: `curl http://localhost:3000/health`
2. Check the port matches your `ANTHROPIC_API_BASE_URL`
3. Ensure no firewall blocks localhost connections

### Invalid TOML Syntax

Common mistakes:

```toml
# WRONG: missing quotes
rules = [
    [claude-sonnet, claude-haiku]
]

# RIGHT:
rules = [
    ["claude-sonnet", "claude-haiku"]
]
```

CCO reports TOML parse errors on startup. Use a TOML validator if needed.

### Configuration Best Practices

1. **Validate** TOML syntax before deploying (CCO reports errors on startup)
2. **Backup** configuration before changes: `cp model-overrides.toml model-overrides.toml.backup`
3. **Test** in development before production
4. **Comment** your rules to document why they exist
5. **Order** frequently-used rules first

---

See also:
- [Cost Analysis](Cost-Analysis) -- detailed cost breakdowns and ROI calculations
- [Model Override Operations](Model-Override-Operations) -- deployment, migration, and production management
- [API Reference](API-Reference) -- monitoring endpoints for override statistics
