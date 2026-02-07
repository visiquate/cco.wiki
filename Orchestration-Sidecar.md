# Orchestration Sidecar

Comprehensive guide to the orchestration sidecar -- the autonomous HTTP server that coordinates the 117 agents in the Claude Orchestra system. Covers architecture, API reference, agent integration, CLI commands, event system, security, and troubleshooting.

## Overview

The orchestration sidecar runs alongside the CCO daemon on port 3001 and provides three critical services:

1. **Context Injection** - Gathers and delivers relevant project context to each agent
2. **Event Coordination** - Enables agents to communicate via pub-sub messaging
3. **Result Storage** - Persists agent outputs for review and handoff

Think of it as the nervous system that allows 117 specialized agents (1 Opus, 35 Sonnet, 81 Haiku) to work together autonomously on complex development tasks.

### Why Agents Need It

Without the sidecar, agents would lack context about what other agents have done, work in isolation without coordination, duplicate effort by not sharing results, and require manual coordination from the orchestrator.

With the sidecar, agents automatically receive relevant context based on their role, coordinate via events (e.g., "architecture defined", "tests passing"), share results that other agents can build upon, and work autonomously for hours without human intervention.

### How It Differs From the CCO Daemon

| Feature | CCO Daemon | Orchestration Sidecar |
|---------|-----------|----------------------|
| Port | 3000 | 3001 |
| Purpose | API cost monitoring, TUI | Agent coordination |
| Users | Humans | Agents |
| API | Session/agent management | Context/events/results |

They work together: the daemon manages sessions, the sidecar coordinates agents within those sessions.

## Quick Start

### Prerequisites

- **CCO installed** - The sidecar is part of the CCO binary
- **Port 3001 available** - The sidecar listens on `http://localhost:3001`
- **Project directory** - A Git repository for agents to work on

### Launching the Sidecar

**Standalone (Development):**

```bash
cco orchestration-server
```

**With CCO Daemon (Production):**

```bash
cco daemon start   # Starts both daemon and sidecar
```

**Docker:**

```bash
docker run -p 3000:3000 -p 3001:3001 \
  -v $(pwd):/workspace \
  ghcr.io/visiquate/cco:latest \
  cco daemon start
```

### Verifying the Sidecar

```bash
curl http://localhost:3001/health
```

Expected response:

```json
{
  "status": "healthy",
  "service": "orchestration-sidecar",
  "version": "1.0.0",
  "uptime_seconds": 42,
  "checks": {
    "storage": "healthy",
    "event_bus": "healthy",
    "memory_usage_mb": 150,
    "active_agents": 5,
    "event_queue_size": 12
  }
}
```

### First Agent Example

**1. Start the sidecar:**

```bash
cco orchestration-server
```

**2. Spawn an agent:**

```bash
cco agent spawn \
  --type python-specialist \
  --issue issue-123 \
  --task "Add JWT authentication to the API"
```

**3. The agent automatically:**

- Requests context from the sidecar (`GET /api/context/issue-123/python-specialist`)
- Receives relevant `.py` files, tests, dependencies, and prior decisions
- Implements the feature based on context
- Stores results back to the sidecar (`POST /api/results`)
- Publishes a completion event (`POST /api/events/implementation`)

**4. View results:**

```bash
cco results list --issue issue-123
```

## Architecture

### Component Diagram

```
+---------------------------------------------------------+
|                 ORCHESTRATION SIDECAR                    |
+---------------------------------------------------------+
|                                                         |
|  +-----------+  +-----------+  +-------------+         |
|  |  Server   |--|  Broker   |--|  Event Bus  |         |
|  | (Axum)    |  | (Auth +   |  | (Pub-Sub +  |         |
|  | HTTP API  |  |  Routing) |  |  Filtering) |         |
|  +-----+-----+  +-----+-----+  +------+------+         |
|        |              |               |                 |
|  +-----+--------------+---------------+------+          |
|  |            Storage Component              |          |
|  | Context Cache | Result Store | Event Log  |          |
|  | (In-Memory)   | (JSON Files) | (Circular) |          |
|  +-----+------------------------------------+           |
|        |                                                |
|  +-----+----------------------------+  +------------+  |
|  |    Context Injector Component     |  | CLI Wrapper|  |
|  | File Gatherer | Project Scanner   |  | Agent      |  |
|  | Metadata Extractor | Truncator    |  | Launch     |  |
|  +-----------------------------------+  +------------+  |
|                                                         |
|  +---------------------------------------------------+  |
|  |          Agent Definition Component                |  |
|  |  117 Agent Profiles | Capability Matrix            |  |
|  |  Context Requirements | Event Subscriptions        |  |
|  +---------------------------------------------------+  |
+---------------------------------------------------------+
```

### Seven Components

| Component | Technology | Responsibility |
|-----------|-----------|----------------|
| **Server** | Axum (Rust) | HTTP API, request validation, CORS, health checks, Prometheus metrics |
| **Broker** | In-process module | JWT auth, rate limiting, request routing, correlation ID tracking |
| **Event Bus** | In-memory pub-sub | Topic-based routing, long polling, event retention (24h, 10K buffer) |
| **Storage** | Filesystem + memory | Context cache (in-memory), result store (JSON files), event log (circular) |
| **Context Injector** | File scanner | Gathers project files, metadata, git history; role-based filtering; 10MB limit with truncation |
| **CLI Wrapper** | CCO binary | Agent spawning, JWT injection, environment setup |
| **Agent Definition** | JSON config | 117 agent profiles with capabilities, context requirements, event subscriptions |

### Data Persistence

| Data Type | Persistence | Storage |
|-----------|------------|---------|
| Results | Yes (JSON files on disk) | `/tmp/cco-sidecar/results/` |
| Context cache | No (in-memory, lost on restart) | In-memory |
| Events | Partial (circular buffer, 24h retention) | `/tmp/cco-sidecar/events/` |

## API Reference

**Base URL:** `http://localhost:3001/api`

All agent API requests require JWT authentication via the `Authorization: Bearer <token>` header. Tokens are automatically generated when agents are spawned and injected into the agent environment.

### Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/context/:issue_id/:agent_type` | GET | Yes | Retrieve context for an agent |
| `/api/results` | POST | Yes | Store agent results |
| `/api/events/:event_type` | POST | Yes | Publish an event |
| `/api/events/wait/:event_type` | GET | Yes | Subscribe to events (long polling) |
| `/api/agents/spawn` | POST | Yes | Spawn a new agent |
| `/api/cache/context/:issue_id` | DELETE | Yes | Clear cached context |
| `/health` | GET | No | Health check |
| `/status` | GET | No | System status |

### GET /api/context/:issue_id/:agent_type

Retrieve context for a specific agent and task. The sidecar gathers relevant project files, git history, previous agent results, and metadata based on the agent type.

**Request:**

```bash
curl -H "Authorization: Bearer $JWT_TOKEN" \
  http://localhost:3001/api/context/issue-123/python-specialist
```

**Response (200):**

```json
{
  "issue_id": "issue-123",
  "agent_type": "python-specialist",
  "context": {
    "project_structure": { "root": "/workspace", "files": [...] },
    "relevant_files": [
      { "path": "src/api.py", "content": "...", "language": "python" }
    ],
    "git_context": {
      "branch": "main",
      "recent_commits": [...]
    },
    "previous_results": [...],
    "metadata": { "framework": "FastAPI", "python_version": "3.11" }
  },
  "truncated": false,
  "file_count": 12,
  "total_size_bytes": 102400
}
```

Context has a **10MB limit**. When exceeded, the sidecar keeps highest-priority files, truncates large files, and sets `truncated: true`.

### POST /api/results

Store agent results. Agents call this when their task is complete.

**Request:**

```bash
curl -X POST -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  http://localhost:3001/api/results \
  -d '{
    "agent_id": "python-specialist-uuid",
    "agent_type": "python-specialist",
    "issue_id": "issue-123",
    "project_id": "project-abc",
    "result": {
      "status": "success",
      "files_created": ["src/auth.py", "tests/test_auth.py"],
      "files_modified": ["src/main.py"],
      "decisions": ["Used PyJWT library", "Added refresh token support"],
      "metrics": { "test_coverage": 95.0, "execution_time_ms": 4500 }
    }
  }'
```

**Response (201):** `{ "stored": true, "result_id": "result-uuid" }`

### POST /api/events/:event_type

Publish an event to the event bus.

**Request:**

```bash
curl -X POST -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  http://localhost:3001/api/events/implementation \
  -d '{
    "topic": "implementation",
    "data": {
      "issue_id": "issue-123",
      "status": "complete",
      "next_phase": "testing"
    },
    "correlation_id": "session-456"
  }'
```

**Response (200):** `{ "event_id": "evt-uuid", "topic": "implementation", "subscribers_notified": 3 }`

### GET /api/events/wait/:event_type

Subscribe to events using long polling. The request blocks until a matching event arrives or the timeout expires.

**Parameters:**

| Parameter | Type | Description | Default |
|-----------|------|-------------|---------|
| `timeout` | Query | Timeout in milliseconds | 30000 |
| `filter` | Query | Filter expression (e.g., `issue_id:issue-123`) | none |

**Request:**

```bash
curl -H "Authorization: Bearer $JWT_TOKEN" \
  "http://localhost:3001/api/events/wait/agent_completed?timeout=60000&filter=issue_id:issue-123"
```

**Response (200):**

```json
{
  "events": [
    {
      "event_id": "evt-uuid",
      "event_type": "agent_completed",
      "topic": "implementation",
      "publisher": "python-specialist-uuid",
      "data": { "issue_id": "issue-123", "status": "success" },
      "timestamp": "2025-11-18T10:06:00Z"
    }
  ]
}
```

### JWT Authentication

**Token structure:**

```json
{
  "sub": "agent-uuid-12345",
  "agent_type": "python-specialist",
  "project_id": "project-abc",
  "permissions": ["read_context", "write_results", "publish_events"],
  "exp": 1700000000,
  "iat": 1699990000
}
```

**Permission model:**

| Permission | Description | Agent Types |
|-----------|-------------|-------------|
| `read_context` | Retrieve project context | All agents |
| `write_results` | Store agent outputs | Coding, QA, Security |
| `publish_events` | Publish to event bus | All except Documentation |
| `spawn_agents` | Create new agents | Chief Architect only |

Tokens expire after 1 hour and auto-refresh 5 minutes before expiry.

### Error Codes

| Code | Meaning | Common Cause |
|------|---------|--------------|
| 400 | Bad Request | Invalid JSON, missing fields |
| 401 | Unauthorized | Missing, invalid, or expired JWT |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Unknown issue, agent type, or resource |
| 409 | Conflict | Duplicate result or event |
| 429 | Too Many Requests | Rate limit exceeded (check `Retry-After` header) |
| 500 | Internal Error | Server-side failure |

### Rate Limiting

Rate limits are per agent type:

| Agent Type | Requests/Minute |
|------------|----------------|
| Coding specialists | 60 |
| Documentation | 30 |
| All others | 60 |

When rate limited, the response includes a `Retry-After` header.

## Agent Integration

### Agent Lifecycle

1. **Spawn** - Orchestrator calls `cco agent spawn` or `POST /api/agents/spawn`
2. **Initialize** - Agent receives JWT token and sidecar URL via environment
3. **Get context** - Agent calls `GET /api/context/:issue/:type`
4. **Work** - Agent performs its task using the context
5. **Store results** - Agent calls `POST /api/results`
6. **Publish event** - Agent calls `POST /api/events/:type`
7. **Exit** - Agent terminates; sidecar records completion

### Context by Agent Type

Each agent type receives context tailored to its role:

| Agent Type | Context Includes |
|------------|-----------------|
| Python Specialist | `.py` files, `requirements.txt`, tests, previous arch decisions |
| Go Specialist | `.go` files, `go.mod`, tests, previous arch decisions |
| Security Auditor | All source files, dependency manifests, previous security findings |
| Test Engineer | Test files, source files, coverage reports |
| DevOps Engineer | Dockerfiles, CI/CD configs, infrastructure code |
| Chief Architect | Full project overview, all previous results and decisions |

### Result Schema

```json
{
  "agent_id": "string (UUID)",
  "agent_type": "string",
  "issue_id": "string",
  "project_id": "string",
  "result": {
    "status": "success | failed | partial",
    "files_created": ["string"],
    "files_modified": ["string"],
    "decisions": ["string"],
    "metrics": {
      "test_coverage": "number (optional)",
      "execution_time_ms": "number (optional)"
    }
  }
}
```

### Error Handling in Agents

Agents should handle sidecar errors gracefully:

- **Connection refused** - Sidecar not running; log warning and continue without coordination
- **401 Unauthorized** - Token expired; request new token
- **429 Too Many Requests** - Back off using `Retry-After` header
- **500 Server Error** - Retry with exponential backoff (max 3 retries)

## CLI Reference

### Server Commands

| Command | Description |
|---------|-------------|
| `cco orchestration-server` | Start the sidecar server |
| `cco orchestration-server stop` | Stop the sidecar server |
| `cco orchestration-server restart` | Restart the sidecar server |
| `cco orchestration-server status` | Check server status |

**Server options:**

| Option | Default | Description |
|--------|---------|-------------|
| `--port` | 3001 | HTTP port |
| `--host` | 127.0.0.1 | Bind address |
| `--storage` | `/tmp/cco-sidecar` | Storage directory |
| `--cache-size-mb` | 1024 | Context cache size (MB) |
| `--jwt-secret` | auto-generated | JWT signing secret |
| `--log-level` | info | Log level (error, warn, info, debug) |
| `--daemon` | false | Run as background daemon |

### Context Commands

```bash
# Get context for an agent
cco context get <ISSUE_ID> <AGENT_TYPE> [--output file.json] [--format json|yaml|text]

# Refresh cached context
cco context refresh [--issue <ID>] [--force]

# Clear cached context
cco context clear [--issue <ID>] [--all]
```

### Results Commands

```bash
# Store agent results
cco results store --agent <ID> --agent-type <TYPE> --issue <ID> --project <ID> --status success

# List results
cco results list [--issue <ID>] [--agent-type <TYPE>] [--format table|json|csv]

# Get specific result
cco results get <ISSUE_ID> <AGENT_TYPE> [--output file.json]
```

### Event Commands

```bash
# Publish an event
cco events publish --type <TYPE> --topic <TOPIC> [--data '<JSON>'] [--correlation-id <ID>]

# Subscribe to events (long polling)
cco events subscribe <EVENT_TYPE> [--timeout <MS>] [--filter <EXPR>] [--continuous]

# List recent events
cco events list [--topic <TOPIC>] [--type <TYPE>] [--limit <N>]
```

### Agent Commands

```bash
# Spawn an agent
cco agent spawn --type <TYPE> --issue <ID> --task "<DESCRIPTION>" [--priority low|normal|high]

# List agents
cco agent list [--status active|completed|failed] [--type <TYPE>]

# Stop an agent
cco agent kill <AGENT_ID> [--force]
```

## Events and Streaming

### Event Topics

Events are organized into eight standard topics:

| Topic | Purpose | Publishers | Subscribers |
|-------|---------|------------|-------------|
| `architecture` | Design decisions | Chief Architect, Backend Architect | All coding agents |
| `implementation` | Code completed | Coding specialists | QA, Security, DevOps |
| `testing` | Test results | QA agents | DevOps, Architect |
| `security` | Security findings | Security Auditor | Architect, DevOps |
| `deployment` | Deployment status | DevOps | All agents |
| `documentation` | Docs updated | Doc agents | Architect |
| `error` | Error reporting | All agents | Architect, DevOps |
| `coordination` | Agent coordination | All agents | All agents |

### Subscription Model

Agents automatically subscribe to topics based on their type:

| Agent Type | Subscribes To |
|------------|---------------|
| Coding specialists | `architecture`, `coordination`, `error` |
| Test engineers | `implementation`, `coordination`, `error` |
| Security auditors | `implementation`, `coordination`, `error` |
| DevOps engineers | `testing`, `security`, `coordination`, `error` |
| Chief Architect | All topics |

### Long Polling

Agents subscribe to events using long polling:

```bash
# Wait up to 30 seconds for an event
curl -H "Authorization: Bearer $JWT_TOKEN" \
  "http://localhost:3001/api/events/wait/agent_completed?timeout=30000"
```

- The request blocks until a matching event arrives or the timeout expires
- Events are retained for 24 hours in a circular buffer (10,000 events)
- Missed events can be retrieved by timestamp
- Correlation IDs link related events across a workflow

### Event Filtering

```bash
# Filter by issue
cco events subscribe agent_completed --filter "issue_id:issue-123"

# Filter by topic
cco events list --topic implementation
```

### Multi-Round Workflow Example

A typical orchestration workflow progresses through phases coordinated by events:

1. Chief Architect publishes `architecture_defined` on the `architecture` topic
2. Coding agents receive the event, implement features, publish `implementation_complete`
3. Test engineers receive the event, run tests, publish `tests_passing`
4. Security auditor receives the event, audits code, publishes `security_approved`
5. DevOps receives the event, deploys, publishes `deployment_complete`

Each phase waits for the previous phase's events before proceeding.

## Security

### Security Model

- **JWT Authentication** - RSA-256 signed tokens; 1-hour expiry; auto-refresh; unique per agent
- **Project Isolation** - Agents can only access context and results for their assigned project
- **Rate Limiting** - Per agent type; prevents DoS; `Retry-After` header on 429
- **Input Validation** - All inputs sanitized; size limits enforced
- **Localhost Binding** - Default bind to 127.0.0.1 (no remote access)

### Design Audit Findings

A pre-implementation security audit identified the following categories of findings:

| Severity | Count | Status |
|----------|-------|--------|
| Critical | 3 | Design mitigations required |
| High | 7 | Implementation guidance provided |
| Medium | 8 | Best practices recommended |
| Low | 4 | Optional enhancements |

Key areas addressed: JWT secret management (never hardcode), token scope validation, input sanitization, SSRF prevention, rate limiting, and secure defaults.

### Best Practices

- Never expose the sidecar directly to the internet; use SSH tunnels, reverse proxies, or VPNs for remote access
- Do not store secrets in source code or `.env` files; use `cco credentials` instead
- Keep access token lifetime short (1 hour default)
- Monitor failed authentication attempts
- Review active agents and revoke tokens when no longer needed

## Troubleshooting

### Quick Diagnostics

```bash
# Check sidecar is running
curl http://localhost:3001/health

# Check port availability
lsof -i :3001

# Check system status
curl http://localhost:3001/status | jq

# Check memory usage
curl http://localhost:3001/health | jq '.checks.memory_usage_mb'
```

### Common Issues

**Sidecar won't start:**

```bash
# Port in use
lsof -i :3001
pkill -f orchestration-server

# Use different port
cco orchestration-server --port 4000
```

**Agents can't connect:**

```bash
# Verify sidecar is listening
curl http://localhost:3001/health

# Check agent environment
echo $SIDECAR_URL   # should be http://localhost:3001/api
echo $JWT_TOKEN      # should be a valid JWT
```

**Context is empty:**

```bash
# Force refresh
cco context refresh --issue issue-123 --force

# Clear cache
cco context clear --issue issue-123

# Verify project directory
echo $PROJECT_ROOT
```

**Events not delivered:**

```bash
# Check event queue
curl http://localhost:3001/status | jq '.events.queue_depth'

# Verify event was published
cco events list --type agent_completed

# Check filter syntax (correct: "issue_id:issue-123")
```

**High memory usage:**

```bash
# Check memory
curl http://localhost:3001/health | jq '.checks.memory_usage_mb'

# Clear caches
curl -X DELETE http://localhost:3001/api/cache/all

# Reduce cache size
cco orchestration-server --cache-size-mb 512
```

### Debug Mode

Enable debug logging for detailed diagnostics:

```bash
cco orchestration-server --log-level debug
```

## FAQ

**Is the sidecar required?**
For autonomous multi-agent operation, yes. Without it, agents work in isolation without coordination. You can still use Claude Code manually without the sidecar.

**How many agents can it handle?**
Designed for 117 concurrent agents (the full orchestra). Tested smooth at 50 agents.

**How long do agents run?**
Agents run until task completion, error, manual kill, or token expiry. The sidecar supports 4-8 hour autonomous sessions through token refresh.

**Can I run multiple sidecars?**
Not yet supported. Future enhancement for high availability and load balancing.

**What storage backends are supported?**
Currently filesystem only. Redis, PostgreSQL, and Kafka backends are planned.

**How much disk space is needed?**
Small projects (under 10 agents): 50-100 MB. Medium (10-50 agents): 100-500 MB. Large (50+ agents): 500-2000 MB.

**Can agents access each other's data?**
No. Each agent can only read context and write results for their assigned issue. Events are visible to all agents (pub-sub model), and project-level isolation prevents cross-project access.

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CCO_SIDECAR_PORT` | 3001 | HTTP port |
| `CCO_SIDECAR_HOST` | 127.0.0.1 | Bind address |
| `CCO_SIDECAR_STORAGE` | `/tmp/cco-sidecar` | Storage directory |
| `CCO_SIDECAR_CACHE_SIZE_MB` | 1024 | Context cache size (MB) |
| `CCO_SIDECAR_JWT_SECRET` | auto-generated | JWT signing secret |
| `CCO_SIDECAR_LOG_LEVEL` | info | Log level |

### Agent Environment (Auto-Injected)

| Variable | Description |
|----------|-------------|
| `AGENT_ID` | Unique agent identifier |
| `AGENT_TYPE` | Agent type |
| `ISSUE_ID` | Issue/task identifier |
| `PROJECT_ID` | Project identifier |
| `SIDECAR_URL` | Sidecar API URL (`http://localhost:3001/api`) |
| `JWT_TOKEN` | Authentication token |

### Configuration File

Default location: `~/.cco/config.json`

```json
{
  "sidecar": {
    "port": 3001,
    "host": "127.0.0.1",
    "storage_path": "/tmp/cco-sidecar",
    "cache_size_mb": 1024,
    "log_level": "info"
  },
  "agents": {
    "default_timeout_seconds": 3600,
    "max_concurrent": 10,
    "rate_limits": {
      "coding_specialists": 60,
      "documentation": 30
    }
  },
  "events": {
    "retention_seconds": 86400,
    "max_queue_size": 10000
  }
}
```

### Resource Requirements

| | Minimum | Recommended |
|--|---------|-------------|
| CPU | 2 cores | 4+ cores |
| RAM | 2 GB | 4+ GB |
| Disk | 5 GB free | 20+ GB free (SSD) |

---

**See also:** [Features Overview](Features-Overview) | [Architecture](Architecture) | [Commands Reference](Commands-Reference) | [Configuration](Configuration) | [Security Audit](Security-Audit) | [Troubleshooting](Troubleshooting)
