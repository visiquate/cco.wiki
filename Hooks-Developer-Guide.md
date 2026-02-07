# Hooks Developer Guide

Comprehensive developer guide for the CCO hooks system, covering architecture, API reference, configuration, and extensibility.

## Architecture Overview

The hooks system is a multi-layered architecture designed for reliability, performance, and extensibility:

```
 Claude Code / TTY
 (Displays permission requests to user)
          |  HTTP API
          v
 CCO Daemon API Layer
   POST /api/hooks/permission-request
   GET  /api/hooks/decisions
   GET  /api/hooks/stats
   DELETE /api/hooks/cleanup
          |  Internal
          v
 Hooks Core Layer (src/daemon/hooks/)
   permissions.rs    - Permission enforcement
   audit.rs          - Audit logging
   classifier.rs     - CRUD classification
   hooks_panel.rs    - TUI panel rendering
   sqlite_audit.rs   - SQLite database
          |  Direct I/O
          v
 Storage and External Systems
   SQLite audit.db   - Decision audit trail
   Temp settings     - Configuration and state
   STDOUT/STDERR     - User feedback
```

### Design Principles

1. **Separation of Concerns** - Permissions logic isolated from classification; audit logging separate from permission enforcement; configuration management centralized.
2. **Fail-Safe Design** - Errors default to safest option (require confirmation); timeouts trigger permission request; system remains operational even with classifier failure.
3. **Auditability** - Every decision logged with timestamp and reasoning; queryable audit trail; decision reversal possible via administrator override.
4. **Performance First** - Classification happens in under 2 seconds by default; non-blocking I/O where possible; efficient database schema for frequent queries.

## Module Breakdown

### 1. permissions.rs - Permission Enforcement

**Responsibility**: Decide whether a command requires confirmation.

```rust
pub struct PermissionManager {
    auto_allow_read: bool,
    require_confirmation_cud: bool,
    skip_confirmations: bool,
}
```

| Method | Purpose | Returns |
|--------|---------|---------|
| `requires_confirmation()` | Check if command needs user approval | `bool` |
| `make_decision()` | Generate full permission decision | `PermissionDecision` |
| `set_auto_allow_read()` | Configure READ auto-approval | `()` |
| `set_skip_confirmations()` | Emergency override setting | `()` |

### 2. audit.rs - Audit Trail Management

**Responsibility**: Record all classification decisions and user responses.

```rust
pub struct AuditLogger {
    db_path: PathBuf,
    retention_days: u32,
}
```

| Method | Purpose | Parameters |
|--------|---------|------------|
| `log_decision()` | Record a classification decision | `AuditRecord` |
| `get_recent_decisions()` | Query audit trail | limit, offset |
| `get_statistics()` | Get aggregate stats | (none) |
| `cleanup_old_records()` | Remove old records | (none) |
| `search_decisions()` | Find decisions by criteria | filters |

### 3. classifier.rs - CRUD Classification

**Responsibility**: Classify commands as READ/CREATE/UPDATE/DELETE.

**Classification Process**:

1. **Pattern Matching** (fast, high-confidence)
   - Match against known command patterns (`ls`, `cat`, `git status`, etc.)
   - Instant result with 99% confidence

2. **Semantic Analysis** (accurate, moderate-confidence)
   - Analyze command structure and keywords
   - Uses embedding model if available
   - 85% confidence

3. **Conservative Default** (fallback)
   - When uncertain, default to CREATE (safest option)
   - Requests confirmation to be safe

### 4. hooks_panel.rs - TUI Display

**Responsibility**: Render permission requests to user in terminal.

```
 PERMISSION REQUEST
 Command: git commit -m "message"
 Classification: UPDATE
 Reason: Modifying existing repo
 Confidence: 96%
 Allow this operation? [Y/n]
 [?] for details | [C] to cancel
```

| Key | Action |
|-----|--------|
| Y, Enter | Approve execution |
| N | Deny execution |
| ? | Show explanation |
| C | Cancel (same as N) |
| Ctrl+C | Abort operation |

### 5. sqlite_audit.rs - Database Implementation

**Responsibility**: SQLite-specific audit trail implementation.

## Database Schema

```sql
CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    command TEXT NOT NULL,
    classification TEXT NOT NULL CHECK(
        classification IN ('READ', 'CREATE', 'UPDATE', 'DELETE')
    ),
    decision_requires_confirmation INTEGER NOT NULL DEFAULT 0,
    user_response TEXT NOT NULL CHECK(
        user_response IN ('APPROVED', 'DENIED', 'TIMEOUT')
    ),
    execution_happened INTEGER NOT NULL DEFAULT 0,
    error_message TEXT,
    confidence REAL,
    classification_method TEXT,
    response_time_ms INTEGER,
    metadata JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE audit_stats (
    id INTEGER PRIMARY KEY,
    total_commands INTEGER DEFAULT 0,
    read_commands INTEGER DEFAULT 0,
    create_commands INTEGER DEFAULT 0,
    update_commands INTEGER DEFAULT 0,
    delete_commands INTEGER DEFAULT 0,
    approved_confirmations INTEGER DEFAULT 0,
    denied_confirmations INTEGER DEFAULT 0,
    timeout_confirmations INTEGER DEFAULT 0,
    avg_response_time_ms REAL DEFAULT 0,
    last_updated DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE classification_patterns (
    id INTEGER PRIMARY KEY,
    pattern TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    confidence REAL NOT NULL,
    last_verified DATETIME
);
```

### Common Queries

```sql
-- Get most recent decisions
SELECT * FROM audit_log ORDER BY timestamp DESC LIMIT 50;

-- Count by classification
SELECT classification, COUNT(*) as count FROM audit_log
GROUP BY classification;

-- Get approval rate
SELECT
    (COUNT(CASE WHEN user_response = 'APPROVED' THEN 1 END)
     * 100.0 / COUNT(*)) as approval_rate
FROM audit_log
WHERE created_at > datetime('now', '-1 day');

-- Cleanup old records (older than 30 days)
DELETE FROM audit_log WHERE created_at < datetime('now', '-30 days');
```

## Data Flow

### Complete Request-Response Cycle

1. **Capture Phase** - Claude Code intercepts command text and sends `POST /api/hooks/permission-request`.
2. **Classification Phase** - Daemon receives request; `CommandClassifier.classify()` executes pattern match, identifies CRUD type, generates confidence score.
3. **Permission Phase** - `PermissionManager.make_decision()` checks configuration rules.
4. **Response Phase** - Daemon sends 200 OK with decision, classification, reasoning, and confidence.
5. **UI Display Phase** - If confirmation needed, Claude Code displays PermissionPanel and waits for user input.
6. **Approval/Denial Path** - Command executes (if approved) or is blocked (if denied).
7. **Audit Logging Phase** - `AuditLogger.log_decision()` records everything to SQLite.

## API Reference

**Base URL**: `http://localhost:3000/api/hooks`

### POST /api/hooks/permission-request

Classify a command and determine whether it requires user confirmation.

**Request**:
```json
{
  "command": "git commit -m 'Fix bug in parser'",
  "context": "git"
}
```

| Field | Type | Required | Max Length | Description |
|-------|------|----------|------------|-------------|
| command | string | yes | 10000 | The full command text to classify |
| context | string | no | 100 | Optional context (e.g., "git", "npm") |

**Success Response (200 OK)**:
```json
{
  "decision": "REQUIRES_CONFIRMATION",
  "classification": "UPDATE",
  "reasoning": "Modifying existing git repository state",
  "confidence": 0.96,
  "explanation": "The 'git commit' command records changes to the repository.",
  "classification_method": "pattern_match",
  "timestamp": "2025-11-17T10:30:00Z"
}
```

| Field | Type | Values | Description |
|-------|------|--------|-------------|
| decision | string | REQUIRES_CONFIRMATION, AUTO_ALLOWED | Whether confirmation is needed |
| classification | string | READ, CREATE, UPDATE, DELETE | Command type classification |
| confidence | number | 0.0 - 1.0 | Classifier confidence |
| classification_method | string | pattern_match, semantic, fallback | How classification was determined |

**Error Responses**:

| Code | Condition | Error Code |
|------|-----------|------------|
| 400 | Invalid JSON | INVALID_JSON |
| 400 | Missing field | MISSING_FIELD |
| 400 | Field too long | FIELD_TOO_LONG |
| 408 | Classification timeout | TIMEOUT |
| 429 | Rate limited | RATE_LIMITED |
| 503 | Classifier not ready | CLASSIFIER_NOT_READY |
| 500 | Internal error | INTERNAL_ERROR |

**Rate Limits**: 100 requests per minute per IP, rolling 60-second window.

### GET /api/hooks/decisions

Retrieve classification decisions from the audit trail.

**Query Parameters**:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| limit | integer | 50 | Number of records (max 1000) |
| offset | integer | 0 | Starting position |
| classification | string | (all) | Filter by CRUD type |
| response | string | (all) | Filter by user response |
| since | ISO8601 | (all) | Only decisions after this time |
| until | ISO8601 | (now) | Only decisions before this time |
| command_filter | string | (all) | Text search in command field |

**Success Response (200 OK)** includes `decisions` array, `stats` object with aggregate counts, and `pagination` metadata.

### GET /api/hooks/stats

Get aggregate statistics about all decisions.

**Success Response (200 OK)**:
```json
{
  "total_decisions": 5432,
  "classifications": {
    "read": 3421, "create": 892, "update": 756, "delete": 363
  },
  "user_responses": {
    "approved": 2198, "denied": 287, "timeouts": 45
  },
  "performance": {
    "avg_response_time_ms": 892,
    "p50_response_time_ms": 645,
    "p95_response_time_ms": 1852,
    "p99_response_time_ms": 1998
  },
  "confidence": {
    "avg_confidence": 0.94,
    "high_confidence_count": 5201,
    "low_confidence_count": 231
  }
}
```

### DELETE /api/hooks/cleanup

Delete old audit records to reclaim space.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| days | integer | 30 | Delete records older than N days |
| force | boolean | false | Force deletion without confirmation |

## Configuration

### Complete Configuration Structure

```json
{
  "hooks": {
    "enabled": true,
    "llm": {
      "model_type": "tinyllama",
      "model_name": "tinyllama-1.1b-chat-v1.0.Q4_K_M",
      "model_path": "~/.cco/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf",
      "inference_timeout_ms": 2000,
      "temperature": 0.1,
      "max_tokens": 10,
      "top_k": 40,
      "top_p": 0.95,
      "repeat_penalty": 1.1
    },
    "permissions": {
      "auto_allow_read": true,
      "require_confirmation_cud": true,
      "dangerously_skip_confirmations": false
    },
    "audit": {
      "enabled": true,
      "db_path": "~/.cco/hooks/audit.db",
      "retention_days": 30,
      "auto_cleanup": true
    },
    "performance": {
      "cache_decisions": true,
      "cache_ttl_seconds": 3600,
      "max_cache_size": 10000
    },
    "advanced": {
      "confidence_threshold": 0.5,
      "explain_decisions": true
    }
  }
}
```

### Key Configuration Options

#### hooks.permissions

| Setting | Default | Description |
|---------|---------|-------------|
| `auto_allow_read` | `true` | Auto-allow READ operations without confirmation |
| `require_confirmation_cud` | `true` | Require confirmation for CREATE/UPDATE/DELETE |
| `dangerously_skip_confirmations` | `false` | Skip ALL confirmations (CI/CD only) |

#### hooks.llm

| Setting | Default | Description |
|---------|---------|-------------|
| `inference_timeout_ms` | `2000` | Maximum classification wait time (100-30000) |
| `temperature` | `0.1` | Model creativity (keep low for classification) |
| `max_tokens` | `10` | Response tokens (classification needs only one word) |

#### hooks.audit

| Setting | Default | Description |
|---------|---------|-------------|
| `retention_days` | `30` | How long to keep records (1-365) |
| `auto_cleanup` | `true` | Auto-delete records older than retention period |

### Environment Variables

| Variable | Type | Default | Section |
|----------|------|---------|---------|
| `CCO_HOOKS_ENABLED` | bool | true | hooks |
| `CCO_LLM_MODEL_TYPE` | string | tinyllama | llm |
| `CCO_LLM_TIMEOUT` | int | 2000 | llm |
| `CCO_LLM_TEMPERATURE` | float | 0.1 | llm |
| `CCO_AUTO_ALLOW_READ` | bool | true | permissions |
| `CCO_REQUIRE_CONFIRMATION_CUD` | bool | true | permissions |
| `CCO_DANGEROUSLY_SKIP_CONFIRMATIONS` | bool | false | permissions |
| `CCO_AUDIT_DB_PATH` | path | ~/.cco/hooks/audit.db | audit |
| `CCO_AUDIT_RETENTION_DAYS` | int | 30 | audit |
| `CCO_CACHE_DECISIONS` | bool | true | performance |
| `CCO_CACHE_TTL` | int | 3600 | performance |
| `CCO_CONFIDENCE_THRESHOLD` | float | 0.5 | advanced |

### Example Configurations

**Development (Default)** - Safe, fast, audited. READ auto-allowed, C/U/D require confirmation. 30-day retention.

**Production/Audited** - Maximum safety. All operations confirmed. 365-day retention. Longer timeout (5000ms).

**CI/CD Pipeline** - Automated, no user interaction. `dangerously_skip_confirmations: true`. 7-day retention.

**Low-Resource Systems** - Longer timeout (5000ms), aggressive caching (2-hour TTL), shorter retention (7 days).

## Adding New Hook Types

### Hook Trait

```rust
pub trait Hook: Send + Sync {
    fn name(&self) -> &str;
    fn can_execute(&self, context: &HookContext) -> Result<bool>;
    fn post_execute(&self, context: &ExecuteContext) -> Result<()>;
}
```

### Steps to Add a New Hook

1. **Implement the Hook trait**:
```rust
pub struct MyCustomHook { /* fields */ }

impl Hook for MyCustomHook {
    fn name(&self) -> &str { "my_custom_hook" }
    fn can_execute(&self, context: &HookContext) -> Result<bool> {
        // Your logic here
    }
}
```

2. **Register in HookRegistry**:
```rust
registry.register(Box::new(MyCustomHook::new()))?;
```

3. **Add to configuration**:
```json
{
  "hooks": {
    "active_hooks": ["command_classifier", "my_custom_hook"]
  }
}
```

4. **Add tests** in a new test file.

### Future Hook Types (Planned)

- **file_access** - Restrict file system access by path
- **network_access** - Restrict network operations by domain
- **process_control** - Restrict process management
- **custom_rules** - User-defined classification rules

## Performance Considerations

### Classification Performance

**Target**: < 500ms per classification (default timeout: 2000ms)

| Path | Latency | Coverage |
|------|---------|----------|
| Pattern matching | < 1ms | 85% of commands |
| Semantic analysis | 400-800ms | Remaining commands |
| Timeout fallback | 2000ms max | Edge cases |

### Optimization Strategies

1. **Pattern-First Approach** - Pre-compute common command patterns; cache pattern matches; use trie-based matching for O(1) lookup.
2. **Lazy Loading** - Don't load classifier until first use; keep model in memory across requests.
3. **Caching** - Cache identical commands with TTL-based expiration (1 hour default, max 10,000 entries).

### Audit Performance

- Logging: < 10ms per decision (synchronous)
- Query recent: < 50ms (indexed by timestamp)
- Cleanup: Background task, non-blocking

## Known Limitations

1. **No Context Awareness** - Classification doesn't understand working directory or environment.
2. **No Command Pipelining** - Pipe chains treated as single command.
3. **Model Limitations** - TinyLLaMA may misclassify complex or domain-specific commands.
4. **First-Run Latency** - First classification takes 3-5 seconds for model loading.
5. **Memory Usage** - Model requires 500-600MB when loaded.

## Error Handling Best Practices

### Handling Rate Limits

```javascript
async function classifyWithRetry(command, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(
      'http://localhost:3000/api/hooks/permission-request',
      { method: 'POST', body: JSON.stringify({ command }) }
    );
    if (response.status === 429) {
      const retryAfter = response.headers.get('retry-after');
      await sleep((parseInt(retryAfter) || 60) * 1000);
      continue;
    }
    return await response.json();
  }
}
```

### Handling Timeouts

If the classifier times out, the system defaults to CREATE classification (safest option) and requires user confirmation.

## Testing Strategy

### Test Organization

```
tests/
  hooks_permission_tests.rs      # Permission logic tests
  hooks_classifier_tests.rs      # Classification accuracy tests
  hooks_audit_tests.rs           # Audit trail tests
  hooks_api_tests.rs             # API endpoint tests
  hooks_integration_tests.rs     # End-to-end tests
  hooks_performance_tests.rs     # Performance benchmarks
```

### Running Hooks Tests

```bash
# All hooks tests
cargo test hooks

# Specific test file
cargo test --test hooks_classifier_tests

# With verbose output
RUST_LOG=debug cargo test hooks -- --nocapture
```

## Troubleshooting

### Check Current Configuration

```bash
cat /tmp/.cco-orchestrator-settings | jq '.hooks'
```

### Check if Hooks Are Running

```bash
curl http://localhost:3000/health | jq '.hooks'
```

### Model Download Issues

```bash
cd ~/.cco/models/
curl -o tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  "https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF/resolve/main/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf"
```

---

See also:
- [Home](Home)
- [Hooks User Guide](Hooks-User-Guide)
- [Commands Reference](Commands-Reference)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
