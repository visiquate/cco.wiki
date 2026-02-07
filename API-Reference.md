# API Reference

Complete API reference for CCO endpoints, including health checks, model override statistics, cache metrics, analytics, streaming, and the WebSocket terminal.

## Base URL

```
http://localhost:3000
```

## Authentication

No authentication required by default. In production, implement authentication and authorization as needed (see [Security](#security)).

## Endpoints

### GET /health

Check whether CCO is running and get basic status information.

**Request:**

```bash
curl http://localhost:3000/health
```

**Response:**

```json
{
  "status": "ok",
  "uptime": 3600,
  "overrides_enabled": true,
  "override_rules": 3,
  "cache_hits": 1234,
  "cache_misses": 567
}
```

**Status codes:** `200 OK`, `503 Service Unavailable`

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always `"ok"` if service is up |
| `uptime` | number | Seconds since CCO started |
| `overrides_enabled` | boolean | Whether model overrides are active |
| `override_rules` | number | Number of configured override rules |
| `cache_hits` | number | Total cache hits since startup |
| `cache_misses` | number | Total cache misses since startup |

### GET /api/overrides/stats

Get current model override statistics.

**Request:**

```bash
curl http://localhost:3000/api/overrides/stats
```

**Response (overrides active):**

```json
{
  "total_overrides": 47,
  "overrides_by_model": {
    "claude-sonnet-4.5-20250929": {
      "overridden_to": "claude-haiku-4-5-20251001",
      "count": 47,
      "percentage": 100,
      "cost_saved": "$18.50"
    }
  }
}
```

**Response (overrides disabled):**

```json
{
  "total_overrides": 0,
  "overrides_enabled": false,
  "message": "Model overrides are not enabled"
}
```

**Status codes:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `total_overrides` | number | Total overrides applied since startup |
| `overrides_enabled` | boolean | Whether overrides are globally enabled |
| `overrides_by_model` | object | Breakdown by original model |

**Per-model fields:**

| Field | Type | Description |
|-------|------|-------------|
| `overridden_to` | string | Replacement model name |
| `count` | number | Times this override was applied |
| `percentage` | number | Percentage of all overrides |
| `cost_saved` | string | Estimated cost saved |

### GET /api/cache/stats

Get cache performance metrics.

**Request:**

```bash
curl http://localhost:3000/api/cache/stats
```

**Response:**

```json
{
  "cache_hits": 1234,
  "cache_misses": 567,
  "hit_rate": 0.685,
  "total_requests": 1801,
  "memory_usage_bytes": 52428800,
  "cached_items": 342
}
```

**Status codes:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `cache_hits` | number | Successful cache hits |
| `cache_misses` | number | Cache misses |
| `hit_rate` | number | Hit rate (0-1, where 1 = 100%) |
| `total_requests` | number | Total requests processed |
| `memory_usage_bytes` | number | Memory used by cache |
| `cached_items` | number | Items currently in cache |

### GET /api/machine/stats

Get comprehensive analytics across all projects and models.

**Request:**

```bash
curl http://localhost:3000/api/machine/stats
```

**Response:**

```json
{
  "totalCost": 1234.56,
  "activeProjects": 7,
  "totalCalls": 45678,
  "totalTokens": 12345678,
  "projects": [
    {
      "name": "Project A",
      "calls": 1234,
      "inputTokens": 50000,
      "outputTokens": 30000,
      "cost": 123.45,
      "lastActivity": "2024-11-15T10:30:00Z"
    }
  ],
  "models": [
    {
      "name": "claude-opus-4.1",
      "calls": 500,
      "inputTokens": 100000,
      "outputTokens": 50000,
      "cost": 456.78
    }
  ],
  "chartData": {
    "costOverTime": [
      { "date": "2024-11-15T00:00:00Z", "cost": 45.23 }
    ],
    "costByProject": [
      { "project": "Project A", "cost": 456.78 }
    ],
    "modelDistribution": [
      { "model": "claude-opus-4.1", "count": 500 }
    ]
  }
}
```

**Status codes:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `totalCost` | number | Total cost across all projects |
| `activeProjects` | number | Number of active projects |
| `totalCalls` | number | Total API calls made |
| `totalTokens` | number | Total tokens consumed |
| `projects` | array | Per-project breakdown |
| `models` | array | Per-model breakdown |
| `chartData` | object | Formatted data for dashboard charts |

### GET /api/project/stats

Get analytics for the current project.

**Request:**

```bash
curl http://localhost:3000/api/project/stats
```

**Response:**

```json
{
  "cost": 45.67,
  "costTrend": { "value": 5.2, "period": "24h" },
  "tokens": 123456,
  "tokensTrend": { "value": -2.1, "period": "24h" },
  "calls": 89,
  "callsTrend": { "value": 12.3, "period": "24h" },
  "avgTime": 245,
  "timeTrend": { "value": -8.5, "period": "24h" }
}
```

**Status codes:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `cost` | number | Total cost for this project |
| `costTrend` | object | Percent change over period |
| `tokens` | number | Total tokens used |
| `tokensTrend` | object | Token usage trend |
| `calls` | number | Total API calls |
| `callsTrend` | object | Call count trend |
| `avgTime` | number | Average response time (ms) |
| `timeTrend` | object | Response time trend |

### GET /api/stream

Server-Sent Events (SSE) stream for real-time analytics updates.

**Request:**

```bash
curl http://localhost:3000/api/stream
```

**Event types:**

| Event | Data | Description |
|-------|------|-------------|
| `analytics` | Full stats object | Periodic analytics update |
| `model_override` | Override details | When a model override occurs |
| `cache_hit` | Cache key | When cache is hit |
| `cache_miss` | Request details | When cache is missed |
| `error` | Error message | When an error occurs |

**JavaScript client example:**

```javascript
const stream = new EventSource('http://localhost:3000/api/stream');

stream.addEventListener('model_override', (event) => {
  const data = JSON.parse(event.data);
  console.log(`Override: ${data.model} -> ${data.override_to}`);
});

stream.addEventListener('error', (event) => {
  console.error('Stream error:', event);
  stream.close();
});
```

### WS /terminal

WebSocket connection for interactive terminal commands.

**Connect:**

```bash
websocat ws://localhost:3000/terminal
```

**Request format:**

```json
{
  "type": "command",
  "command": "cache stats"
}
```

**Response format:**

```json
{
  "type": "output",
  "content": "Cache hits: 1234\nCache misses: 567"
}
```

**Available commands:**

| Command | Description |
|---------|-------------|
| `help` | Show available commands |
| `cache stats` | Show cache statistics |
| `cache clear` | Clear cache |
| `stats` | Show current statistics |
| `overrides` | Show override statistics |
| `exit` | Close connection |

## Error Responses

All endpoints return consistent error responses:

```json
{
  "error": "Error description",
  "code": "ERROR_CODE",
  "timestamp": "2024-11-15T10:30:00Z",
  "details": {}
}
```

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Request is malformed |
| `NOT_FOUND` | 404 | Resource not found |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

## Rate Limiting

No rate limiting by default. Recommended production settings:

- Standard: 100 requests/second per client IP
- Burst: 500 requests/second

## CORS

CORS is disabled by default. Enable if needed for cross-origin requests from browser clients.

## Performance

| Endpoint | Typical Latency |
|----------|----------------|
| `/health` | Less than 1ms |
| Stats endpoints | Less than 5ms |
| SSE stream events | Less than 100ms |

Supports 1,000+ requests/second with 500+ concurrent connections.

## Security

Production recommendations:

1. Require authentication for all endpoints
2. Implement rate limiting
3. Use HTTPS instead of HTTP
4. Validate all query parameters
5. Never expose API keys in responses
6. Log all API access

**Bearer token example:**

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/overrides/stats
```

## Example Workflows

### Monitor Override Activity

```bash
while true; do
  clear
  echo "Model Override Statistics"
  curl -s http://localhost:3000/api/overrides/stats | jq
  echo ""
  echo "Last updated: $(date)"
  sleep 5
done
```

### Track Cost Savings

```bash
STATS=$(curl -s http://localhost:3000/api/overrides/stats)
OVERRIDES=$(echo $STATS | jq '.total_overrides')
SAVED=$(echo $STATS | jq -r '.overrides_by_model[] | .cost_saved' | head -1)

echo "Total overrides: $OVERRIDES"
echo "Estimated savings: $SAVED"
```

### Python Integration

```python
import requests

def get_override_stats():
    response = requests.get('http://localhost:3000/api/overrides/stats')
    if response.status_code == 200:
        return response.json()
    return None

def get_health():
    response = requests.get('http://localhost:3000/health')
    if response.status_code == 200:
        return response.json()
    return None

stats = get_override_stats()
health = get_health()

print(f"CCO Status: {health['status']}")
print(f"Overrides Enabled: {health['overrides_enabled']}")
print(f"Total Overrides: {stats['total_overrides']}")
```

## API Versioning

Current API version: v1. All endpoints are backward compatible. Future breaking changes will use versioned paths (e.g., `/api/v2/...`).

## Troubleshooting

### Endpoint Returns 404

Verify CCO is running and the URL is correct:

```bash
curl http://localhost:3000/health
```

### Endpoint Returns 500

Check logs and restart:

```bash
journalctl -u cco -f
sudo systemctl restart cco
```

### SSE Stream Drops

Implement reconnection logic in the client. The server typically times out after 60 seconds of inactivity. Send keepalive comments every 30 seconds.

---

See also:
- [Model Override](Model-Override) -- configuration and usage guide
- [Model Override Operations](Model-Override-Operations) -- deployment and production management
- [Cost Analysis](Cost-Analysis) -- cost breakdowns and ROI calculations
- [API Integration Guide](API-Integration-Guide) -- Salesforce, Authentik, and third-party API agents
