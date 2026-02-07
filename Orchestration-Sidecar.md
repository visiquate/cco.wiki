# Orchestration Sidecar

Comprehensive guide to the orchestration sidecar -- the autonomous HTTP server that coordinates the 117 agents in the Claude Orchestra system. Covers architecture, API reference, agent integration, CLI commands, event system, security, and troubleshooting.

## Overview

The orchestration sidecar runs alongside the CCO daemon on port 3001 and provides three critical services:

1. **Context Injection** - Gathers and delivers relevant project context to each agent
2. **Event Coordination** - Enables agents to communicate via pub-sub messaging
3. **Result Storage** - Persists agent outputs for review and handoff

Think of it as the nervous system that allows 117 specialized agents (1 Opus 4.1, 35 Sonnet 4.5, 81 Haiku 4.5) to work together autonomously on complex development tasks.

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
curl http://localhost:3001/health   # Verify sidecar is running
```

**Docker:**

```bash
docker run -p 3000:3000 -p 3001:3001 \
  -v $(pwd):/workspace \
  ghcr.io/visiquate/cco:latest \
  cco daemon start
```

### First Agent Example

```bash
# Terminal 1: Launch sidecar
cco orchestration-server

# Terminal 2: Spawn Python Specialist for issue-123
cco agent spawn \
  --type python-specialist \
  --issue issue-123 \
  --task "Add JWT authentication to the API"

# View results
cco results list --issue issue-123
```

The agent automatically requests context from the sidecar, receives relevant files, implements the feature, stores results back, and publishes a completion event.

### Verifying Health

```bash
curl http://localhost:3001/health
```

Healthy response:

```json
{
  "status": "healthy",
  "service": "orchestration-sidecar",
  "version": "1.0.0",
  "uptime_seconds": 3600,
  "checks": {
    "storage": "healthy",
    "event_bus": "healthy",
    "memory_usage_mb": 150,
    "active_agents": 5,
    "event_queue_size": 12
  }
}
```

## Architecture

### High-Level Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code (Orchestrator)               │
│                                                             │
│  1. Spawns agents via Task tool                            │
│  2. Monitors sidecar events                                │
│  3. Reviews aggregated results                             │
└───────────────┬─────────────────────────────────────────────┘
                │
                │ HTTP API (port 3001)
                ▼
┌─────────────────────────────────────────────────────────────┐
│                 ORCHESTRATION SIDECAR                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Server     │  │   Broker     │  │   Event Bus  │    │
│  │  Component   │──│  Component   │──│  Component   │    │
│  │              │  │              │  │              │    │
│  │ HTTP Routes  │  │ Agent Auth   │  │ Pub-Sub     │    │
│  │ Request     │  │ Rate Limit   │  │ Topic Filter │    │
│  │ Validation  │  │ Correlation  │  │ Event Store  │    │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘    │
│         │                 │                 │             │
│  ┌──────▼────────────────▼─────────────────▼──────┐      │
│  │            Storage Component                    │      │
│  │                                                 │      │
│  │  Context Cache | Result Store | Event Log      │      │
│  │  (In-Memory)   | (JSON Files) | (Circular)     │      │
│  └──────────────────┬──────────────────────────────┘      │
│                     │                                      │
│  ┌──────────────────▼──────────────┐  ┌──────────────┐   │
│  │    Context Injector Component    │  │  CLI Wrapper │   │
│  │                                  │  │  Component   │   │
│  │  File Gatherer | Project Scanner │  │              │   │
│  │  Metadata Extractor | Truncator  │  │ Agent Launch │   │
│  └──────────────────────────────────┘  └──────────────┘   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Agent Definition Component                  │  │
│  │                                                       │  │
│  │  117 Agent Profiles | Context Requirements          │  │
│  │  Capability Matrix  | Event Subscriptions           │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                │
                │ Spawns & Coordinates
                ▼
┌─────────────────────────────────────────────────────────────┐
│                      117 AGENTS                             │
├─────────────────────────────────────────────────────────────┤
│ Chief Architect | TDD Agent | Python/Go/Rust Specialists   │
│ Security Auditor | QA Engineer | DevOps | Documentation    │
│ API Explorers | Database Architects | ML Engineers | etc.   │
└─────────────────────────────────────────────────────────────┘
```

### Component Details

**Server Component** - Axum web framework (Rust). Handles async requests with Tokio, request validation and sanitization, CORS support, graceful shutdown, health check endpoints, and Prometheus metrics export.

**Broker Component** - In-process Rust module. Handles JWT validation for agent authentication, rate limiting per agent type, request correlation tracking, circuit breaker pattern for resilience, and audit logging.

**Event Bus Component** - In-memory event store with Tokio channels. Topic-based event routing, event filtering by agent type, 24-hour event retention, replay capability for debugging, dead letter queue for failed events, and event ordering guarantees per topic.

**Storage Component** - Hybrid approach (in-memory + JSON files). In-memory context cache (LRU, 1GB limit), JSON file result storage (project-isolated), circular event log (last 10,000 events), automatic cleanup of old data, and atomic write operations.

**Context Injector Component** - Rust file system operations. Project structure analysis, Git history extraction, relevant file identification, smart truncation strategies, metadata enrichment, and caching of frequently accessed context.

**CLI Wrapper Component** - Shell script generation. Agent spawn scripts, environment variable injection, process monitoring, graceful termination, and log aggregation.

**Agent Definition Component** - JSON configuration files. 117 agent profiles, context requirements per agent type, event subscription definitions, capability matrices, model routing rules, and authority levels.

### Storage Layout

```
/tmp/cco-sidecar/
├── results/
│   ├── project-abc/
│   │   ├── issue-123/
│   │   │   ├── chief-architect.json
│   │   │   ├── python-specialist.json
│   │   │   └── test-engineer.json
│   │   └── issue-124/
│   │       └── ...
│   └── project-def/
│       └── ...
├── context-cache/
│   └── ... (LRU cache files)
└── events/
    └── event-log.jsonl (circular buffer)
```

### Design Decisions

- **Why Rust?** Performance for 117 concurrent agents, memory safety in long-running daemon, world-class async with Tokio, easy integration with existing Rust codebase.
- **Why Hybrid Storage?** Context cache in-memory for speed (LRU eviction), results as JSON files for persistence and debugging, events in circular buffer to prevent unbounded growth.
- **Why JWT Authentication?** Stateless (no session management needed), standard and well-understood, flexible claims and permissions, debuggable (can decode tokens for troubleshooting).
- **Why Event-Driven?** Agents work independently (scalability), failures don't cascade (resilience), easy to add new agent types (flexibility), event log provides audit trail (debugging).

## API Reference

### Base URL and Authentication

**Base URL:** `http://localhost:3001/api`

All agent API requests require JWT authentication:

```
Authorization: Bearer <jwt-token>
```

JWT tokens are automatically generated when spawning agents. Token TTL is 1 hour with automatic refresh 5 minutes before expiry.

**Permission Model:**

| Permission | Description | Agent Types |
|-----------|-------------|-------------|
| `read_context` | Retrieve project context | All agents |
| `write_results` | Store agent outputs | Coding, QA, Security |
| `publish_events` | Publish to event bus | All except Documentation |
| `spawn_agents` | Create new agents | Chief Architect only |

### Endpoints

#### GET /api/context/:issue_id/:agent_type

Retrieve context for a specific agent and task.

```bash
curl -H "Authorization: Bearer eyJhbGci..." \
  http://localhost:3001/api/context/issue-123/python-specialist
```

**Response:**

```json
{
  "issue_id": "issue-123",
  "agent_type": "python-specialist",
  "context": {
    "project_structure": {
      "files": ["src/main.py", "tests/test_main.py"],
      "directories": ["src", "tests", "docs"]
    },
    "relevant_files": [
      {
        "path": "src/main.py",
        "content": "def main():\n    pass",
        "last_modified": "2025-11-18T10:00:00Z",
        "size": 1024,
        "language": "python"
      }
    ],
    "git_context": {
      "branch": "main",
      "recent_commits": [
        { "hash": "abc123", "message": "Initial commit", "author": "developer" }
      ]
    },
    "previous_agent_outputs": [
      {
        "agent": "chief-architect",
        "decision": "Use FastAPI for the backend"
      }
    ],
    "metadata": {
      "project_type": "python",
      "dependencies": ["fastapi", "pytest"],
      "test_coverage": 85.5
    }
  },
  "truncated": false,
  "total_size_bytes": 102400,
  "file_count": 12,
  "cache_hit": true
}
```

**Status Codes:** 200 (OK), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 500 (Internal Error)

#### POST /api/results

Store agent execution results.

```bash
curl -X POST \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "python-specialist-uuid",
    "agent_type": "python-specialist",
    "issue_id": "issue-123",
    "project_id": "project-abc",
    "result": {
      "status": "success",
      "files_created": ["src/api.py", "tests/test_api.py"],
      "files_modified": ["requirements.txt"],
      "decisions": ["Implemented REST API with FastAPI"],
      "metrics": { "execution_time_ms": 4500, "test_coverage": 92.3 },
      "warnings": ["Consider adding rate limiting"]
    }
  }' \
  http://localhost:3001/api/results
```

**Response:**

```json
{
  "id": "result-uuid-456",
  "stored": true,
  "next_agents": [
    { "agent_type": "test-engineer", "priority": "high" },
    { "agent_type": "security-auditor", "priority": "medium" }
  ],
  "event_published": true
}
```

**Status Codes:** 201 (Created), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 500 (Internal Error)

#### POST /api/events/:event_type

Publish events to the event bus.

```bash
curl -X POST \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "agent_completed",
    "publisher": "python-specialist-uuid",
    "topic": "implementation",
    "data": { "issue_id": "issue-123", "status": "success" },
    "correlation_id": "session-789",
    "ttl_seconds": 86400
  }' \
  http://localhost:3001/api/events/agent_completed
```

**Response:**

```json
{
  "event_id": "evt-uuid-789",
  "published": true,
  "subscribers_notified": ["test-engineer-uuid", "qa-engineer-uuid"],
  "subscriber_count": 2
}
```

**Status Codes:** 202 (Accepted), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 500 (Internal Error)

#### GET /api/events/wait/:event_type

Long-polling subscription for events.

```bash
curl -H "Authorization: Bearer eyJhbGci..." \
  "http://localhost:3001/api/events/wait/agent_completed?timeout=30000&filter=issue_id:issue-123"
```

**Response (when event arrives):**

```json
{
  "events": [
    {
      "event_id": "evt-uuid-789",
      "event_type": "agent_completed",
      "publisher": "python-specialist-uuid",
      "data": { "issue_id": "issue-123", "status": "success" },
      "timestamp": "2025-11-18T10:06:00Z"
    }
  ],
  "more_available": false,
  "next_cursor": "evt-uuid-790"
}
```

**Response (on timeout):**

```json
{ "events": [], "more_available": false, "timeout": true }
```

#### POST /api/agents/spawn

Spawn a new agent with context. Requires `spawn_agents` permission (Chief Architect only).

```json
{
  "agent_type": "python-specialist",
  "issue_id": "issue-124",
  "task": "Implement user authentication",
  "context_requirements": ["project_structure", "previous_decisions"],
  "priority": "high"
}
```

#### DELETE /api/cache/context/:issue_id

Clear cached context for an issue.

#### GET /health

Health check endpoint (no authentication required). Returns 200 if healthy, 503 if unhealthy.

#### GET /status

Detailed system status (authentication required). Returns agent counts, storage metrics, event queue stats, and performance data.

### Error Codes

| Custom Code | Description |
|-------------|-------------|
| `AUTH_001` | Invalid JWT token |
| `AUTH_002` | Expired JWT token |
| `AUTH_003` | Insufficient permissions |
| `CTX_001` | Context generation failed |
| `CTX_002` | Context too large (>10MB) |
| `EVT_001` | Event bus unavailable |
| `EVT_002` | Invalid event schema |
| `STR_001` | Storage write failed |
| `STR_002` | Storage read failed |
| `AGT_001` | Agent spawn failed |
| `AGT_002` | Unknown agent type |

### Rate Limits

| Agent Type | Requests/Minute | Burst |
|-----------|-----------------|-------|
| Chief Architect | Unlimited | - |
| Coding Specialists | 60 | 10 |
| QA/Security | 60 | 10 |
| Documentation | 30 | 5 |
| Support Agents | 30 | 5 |

Rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

## Agent Integration

### Agent Lifecycle

When the sidecar spawns an agent, it generates a JWT token, injects environment variables, launches the agent process, and provides a context URL.

**Injected Environment Variables:**

```bash
AGENT_ID="python-specialist-uuid"
AGENT_TYPE="python-specialist"
ISSUE_ID="issue-123"
PROJECT_ID="project-abc"
SIDECAR_URL="http://localhost:3001/api"
JWT_TOKEN="eyJhbGciOiJIUzI1NiIs..."
```

### Agent Workflow

1. **Initialize** - Read environment variables, set up HTTP client
2. **Get Context** - `GET /api/context/{issue_id}/{agent_type}`
3. **Execute Work** - Implement feature using context
4. **Store Results** - `POST /api/results`
5. **Publish Event** - `POST /api/events/{event_type}`

### Context by Agent Type

**Architecture Agents** (Chief Architect, Backend Architect): Full project structure, all architectural decisions, technology stack details.

**Coding Specialists** (Python, Go, Rust, etc.): Language-specific source files, test files for the module, dependencies and imports, previous code reviews.

**QA/Security Agents**: All test files, security policies, previous vulnerabilities, test coverage reports, CI/CD configurations.

**Documentation Agents**: README files, API specifications, previous documentation, code comments, architecture diagrams.

### Result Statuses

- **success** - Task completed fully
- **partial** - Basic implementation done, some features pending
- **failed** - Cannot implement due to blockers or errors

The sidecar automatically suggests next agents based on results (e.g., `test-engineer` and `security-auditor` after implementation).

### Error Handling

Agents should implement retry logic with exponential backoff for network errors, handle 401 responses by refreshing JWT tokens, respect 429 rate limit responses by waiting the `Retry-After` duration, and check sidecar health at startup before beginning work.

## CLI Reference

### Server Commands

```bash
# Start sidecar
cco orchestration-server
cco orchestration-server --port 4000 --cache-size-mb 2048 --log-level debug
cco orchestration-server --host 0.0.0.0 --storage /var/lib/cco-sidecar --daemon

# Stop sidecar
cco orchestration-server stop
cco orchestration-server stop --force

# Restart sidecar
cco orchestration-server restart

# Check status
cco orchestration-server status
```

### Context Commands

```bash
# Get context for an agent
cco context get issue-123 python-specialist
cco context get issue-123 python-specialist --output context.json --format yaml

# Refresh cached context
cco context refresh --issue issue-123 --force

# Clear context cache
cco context clear --issue issue-123
cco context clear --all
```

### Results Commands

```bash
# Store results
cco results store \
  --agent python-specialist-uuid \
  --agent-type python-specialist \
  --issue issue-123 --project project-abc \
  --status success \
  --files-created "src/api.py,tests/test_api.py" \
  --decisions "Implemented REST API;Added tests"

# Store from file
cco results store --input result.json

# List results
cco results list --issue issue-123
cco results list --agent-type python-specialist --format json

# Get specific result
cco results get issue-123 python-specialist --output result.json
```

### Event Commands

```bash
# Publish events
cco events publish --type agent_completed --topic implementation \
  --data '{"issue_id": "issue-123", "status": "success"}'
cco events publish --input event.json

# Subscribe to events
cco events subscribe agent_completed --timeout 60000
cco events subscribe agent_completed --filter "issue_id:issue-123" --continuous
cco events subscribe agent_completed --format json --limit 10

# List events
cco events list --topic implementation --limit 50
cco events list --type agent_completed --since "2025-11-18T10:00:00Z"
```

### Agent Commands

```bash
# Spawn agent
cco agent spawn --type python-specialist --issue issue-123 \
  --task "Implement JWT authentication" --priority high

# List agents
cco agent list
cco agent list --status active --type python-specialist

# Kill agent
cco agent kill python-specialist-abc123
cco agent kill python-specialist-abc123 --force
```

### Configuration

Default config file: `~/.cco/config.json`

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
    "max_concurrent": 10
  },
  "events": {
    "retention_seconds": 86400,
    "max_queue_size": 10000
  }
}
```

### Environment Variables

**Server Configuration:**

| Variable | Description | Default |
|----------|-------------|---------|
| `CCO_SIDECAR_PORT` | HTTP port | `3001` |
| `CCO_SIDECAR_HOST` | Bind address | `127.0.0.1` |
| `CCO_SIDECAR_STORAGE` | Storage path | `/tmp/cco-sidecar` |
| `CCO_SIDECAR_CACHE_SIZE_MB` | Cache size (MB) | `1024` |
| `CCO_SIDECAR_JWT_SECRET` | JWT secret | auto-generated |
| `CCO_SIDECAR_LOG_LEVEL` | Log level | `info` |

**Agent Environment (auto-injected):**

| Variable | Description |
|----------|-------------|
| `AGENT_ID` | Unique agent identifier |
| `AGENT_TYPE` | Agent type |
| `ISSUE_ID` | Issue/task identifier |
| `PROJECT_ID` | Project identifier |
| `SIDECAR_URL` | Sidecar API URL |
| `JWT_TOKEN` | Authentication token |

## Event System

### Standard Topics

| Topic | Purpose | Publishers | Subscribers |
|-------|---------|------------|-------------|
| `architecture` | Design decisions | Chief Architect | All coding agents |
| `implementation` | Code completed | Coding specialists | QA, Security, DevOps |
| `testing` | Test results | QA agents | DevOps, Architect |
| `security` | Security findings | Security auditor | Architect, DevOps |
| `deployment` | Deployment status | DevOps | All agents |
| `documentation` | Docs updated | Doc agents | Architect |
| `error` | Error reporting | All agents | Architect, DevOps |
| `coordination` | Agent coordination | All agents | All agents |

### Standard Event Types

**Architecture:** `architecture_defined`, `design_updated`, `technology_selected`

**Implementation:** `implementation_started`, `implementation_complete`, `code_review_requested`

**Testing:** `tests_written`, `tests_passing`, `tests_failing`

**Security:** `security_audit_started`, `security_audit_complete`, `vulnerability_found`

**Deployment:** `deployment_started`, `deployment_complete`, `deployment_failed`

**Error:** `error_encountered`, `agent_failed`

**Coordination:** `agent_spawned`, `agent_completed`, `phase_complete`, `review_requested`, `review_complete`

### Event Flow Example

```
1. Chief Architect publishes to 'architecture':
   {event: "design_complete", data: {api_design: "REST"}}

2. Python Specialist receives event, implements API

3. Python Specialist publishes to 'implementation':
   {event: "api_implemented", data: {files: ["api.py"]}}

4. Test Engineer receives event, writes tests

5. Test Engineer publishes to 'testing':
   {event: "tests_passing", data: {coverage: 95%}}

6. Security Auditor receives event, audits code

7. Security Auditor publishes to 'security':
   {event: "audit_complete", data: {issues: []}}

8. DevOps Engineer receives all clear, deploys
```

### Filtering

Filters use `field:value` syntax. Multiple filters are ANDed: `field1:value1,field2:value2`.

```bash
# Filter by issue
cco events subscribe agent_completed --filter "issue_id:issue-123"

# Filter by agent type
cco events subscribe agent_completed --filter "agent_type:python-specialist"

# Multiple filters (AND)
cco events subscribe agent_completed --filter "issue_id:issue-123,status:success"
```

### Event Correlation

Link related events using `correlation_id`:

```json
{
  "event_type": "review_requested",
  "correlation_id": "review-session-123",
  "data": {"findings": ["Missing error handling"]}
}

{
  "event_type": "review_addressed",
  "correlation_id": "review-session-123",
  "data": {"changes": ["Added error handling"]}
}
```

### Event Patterns

**Multi-Round Feedback Loop** - Implement work, publish completion, wait for review, address feedback, repeat until approved.

**Phased Workflow** - Execute phases sequentially (architecture, implementation, testing, security), publishing `phase_complete` events and waiting for next agents at each stage.

**Dependency Chain** - Wait for all prerequisite agents to complete before starting work.

**Fan-Out** - Assign tasks to multiple agents in parallel and collect results.

**Request-Response** - Publish a request event, wait for a response event filtered by `correlation_id`.

## Security

### Authentication

JWT tokens use RSA-256 signing with 1-hour expiration and automatic refresh. Token structure:

```json
{
  "sub": "agent-uuid",
  "agent_type": "python-specialist",
  "project_id": "project-abc",
  "permissions": ["read_context", "write_results", "publish_events"],
  "exp": 1700000000,
  "iat": 1699990000
}
```

### Authorization Rules

| Agent Type | Read Context | Write Results | Publish Events | Spawn Agents |
|-----------|--------------|---------------|----------------|--------------|
| Chief Architect | Yes | Yes | Yes | Yes |
| Coding Specialists | Yes | Yes | Yes | No |
| QA/Security | Yes | Yes | Yes | No |
| Documentation | Yes | Yes | No | No |
| Support Agents | Yes | No | No | No |

### Project Isolation

Each agent is restricted to its assigned project. Enforcement mechanisms include JWT project_id claims, storage paths scoped by project, event topics scoped by project, context cache keyed by project+issue, and rate limits per project.

### Security Audit Findings

A pre-implementation security audit identified the following:

| Severity | Count | Key Findings |
|----------|-------|-------------|
| CRITICAL | 3 | Token secret management, event spoofing prevention, cross-project data leakage |
| HIGH | 7 | Token refresh security, per-endpoint authorization, topic access control, input validation, DoS prevention, cache poisoning, file permissions |
| MEDIUM | 8 | Permission granularity, replay attacks, CORS config, credential sanitization, network exposure, security headers, dependency audit, audit logging |
| LOW | 4 | TLS for localhost, information disclosure in errors, optional enhancements |

### Threat Model

| Threat | Risk | Mitigation |
|--------|------|------------|
| Unauthorized agent access | High | JWT authentication required |
| Event spoofing | Medium | Publisher verification via JWT, HMAC signing |
| Context tampering | Medium | Read-only context, checksums |
| Resource exhaustion | High | Rate limiting, memory limits |
| Cross-project leakage | High | Strict project isolation |
| Replay attacks | Low | Event timestamps, nonces |

### Security Best Practices

- Generate RSA-2048 keys on startup; never hardcode secrets
- Validate JWT on every endpoint
- Enforce project isolation in all storage operations
- Validate all input using regex patterns and size limits
- Set file permissions to 0700 (directories) and 0600 (files)
- Bind to localhost (127.0.0.1) by default
- Implement multi-level rate limiting (global, per-agent, per-project)
- Sign events with HMAC-SHA256 to prevent spoofing
- Sanitize sensitive data from logs and context (passwords, API keys, bearer tokens)
- Run `cargo audit` before each release

## Troubleshooting

### Quick Diagnostics

```bash
# Check if sidecar is running
curl http://localhost:3001/health

# Get detailed status
curl -H "Authorization: Bearer $JWT_TOKEN" http://localhost:3001/status

# View logs
tail -f /tmp/cco-sidecar/logs/orchestration.log

# Check process and port
ps aux | grep orchestration-server
lsof -i :3001
```

### Server Issues

**Sidecar won't start:**

```bash
# Check if port is in use
lsof -i :3001

# Kill existing process and restart
pkill -f orchestration-server
cco orchestration-server

# Or use a different port
cco orchestration-server --port 4000
```

**High memory usage:**

```bash
# Check memory
curl http://localhost:3001/health | jq '.checks.memory_usage_mb'

# Reduce cache and clear
cco orchestration-server --cache-size-mb 512
curl -X DELETE http://localhost:3001/api/cache/all
```

### Authentication Issues

**JWT token rejected (401):**

```bash
# Decode and check token expiration
echo $JWT_TOKEN | jwt decode - | jq '.exp'

# Respawn agent to get new token
cco agent spawn --type python-specialist --issue issue-123
```

**Permission denied (403):**

```bash
# Check token permissions and agent type
echo $JWT_TOKEN | jwt decode - | jq '.permissions'
echo $JWT_TOKEN | jwt decode - | jq '.agent_type'
```

### Context Issues

**Context not loading or empty:**

```bash
cco context clear --issue issue-123
cco context refresh --issue issue-123 --force
cco context get issue-123 python-specialist
```

**Context truncated:** The 10MB limit causes automatic truncation. Check `truncated` and `truncation_strategy` fields in the response. High-priority files (task requirements, recent decisions, modified files) are always included first.

### Event Issues

**Events not delivered:**

```bash
# Check event was published
cco events list --type agent_completed

# Verify filter syntax (correct: "issue_id:issue-123", wrong: "issue_id==issue-123")
# Test without filter first
cco events subscribe agent_completed --timeout 60000
```

**Event queue full (>9000 events):**

```bash
# Events auto-expire after 24h, or restart sidecar to clear queue
cco orchestration-server restart

# Check for runaway publishers
cco events list --limit 100
```

### Debug Mode

```bash
# Enable debug logging
cco orchestration-server --log-level debug

# Or via environment variable
export CCO_SIDECAR_LOG_LEVEL=debug
cco orchestration-server

# Trace specific components
export RUST_LOG=orchestration::context=trace
cco orchestration-server
```

## Performance and Scalability

### Performance Targets

- Support 117 concurrent agents
- Handle 100 requests/second
- Sub-100ms response time (p99)
- 1GB memory footprint
- 10,000 events in circular buffer

### Resource Requirements

**Minimum:** 2 CPU cores, 2 GB RAM, 5 GB disk

**Recommended:** 4+ CPU cores, 4+ GB RAM, 20+ GB SSD

### Resource Planning

Per-session disk usage:
- Small project (<10 agents): 50-100 MB
- Medium project (10-50 agents): 100-500 MB
- Large project (50+ agents): 500-2000 MB

Context cache is limited to 1GB by default.

### Horizontal Scaling Path (Future)

- Redis for distributed cache
- PostgreSQL for result storage
- Kafka for event bus
- Kubernetes deployment

## Frequently Asked Questions

**Is the sidecar required?**
For autonomous multi-agent operation, yes. Without it, you can still use Claude Code manually, but you cannot spawn multiple coordinating agents.

**How much does it cost?**
The sidecar itself is free and open-source. It only uses local resources. Agent API calls to Claude (via ccproxy) are the only cost.

**How long can agents run?**
The sidecar supports 4-8 hour autonomous operation through token refresh and compaction resilience.

**Can I run it on a remote server?**
Yes, bind to `0.0.0.0` and configure your firewall. Use HTTPS via a reverse proxy for production.

**Can I run multiple sidecars?**
Not yet supported. Planned for future horizontal scaling.

**Can I extend agent types?**
Yes, edit `config/orchestra-meta.json` to add custom agent definitions.

---

See also:
- [Home](Home)
- [Features Overview](Features-Overview)
- [Agent System](Agent-System)
- [Development Guide](Development-Guide)
- [Troubleshooting](Troubleshooting)
