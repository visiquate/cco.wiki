# Knowledge Manager

## Overview

The Knowledge Manager provides persistent knowledge storage and retrieval across Claude Code compactions using LanceDB vector database. Each repository gets its own isolated knowledge context, preventing knowledge loss and enabling semantic search for relevant information.

## Key Features

- **Per-Repository Context**: Each repo has its own isolated knowledge database
- **Semantic Search**: Vector embeddings for intelligent knowledge retrieval
- **Pre-Compaction Capture**: Automatically stores critical knowledge before compaction
- **Post-Compaction Retrieval**: Restores relevant context after compaction
- **Knowledge Types**: architecture, decision, implementation, configuration, credential, issue, pattern, general
- **Agent Integration**: Works seamlessly with all 117 orchestra agents (1 Opus 4.1 + 35 Sonnet 4.5 + 81 Haiku 4.5)

## Architecture

```
 Claude Orchestra Orchestrator
 (Before/After Compaction Hooks)
          |
    +-----+-----+
    |             |
Pre-Compaction  Post-Compaction
Knowledge       Knowledge
Capture         Retrieval
    |             |
    +------+------+
           |
   LanceDB Vector Database
   Per-Repository Databases:
   - data/knowledge/statushub/
   - data/knowledge/cc-orchestra/
   - data/knowledge/slack-broker/
   Each with semantic vector embeddings
```

## Database Structure

### Per-Repository Isolation

Each repository gets its own LanceDB database:

```
data/knowledge/
├── statushub/            # StatusHub project knowledge
│   └── orchestra_knowledge/   # LanceDB table
├── cc-orchestra/         # Claude Orchestra project knowledge
│   └── orchestra_knowledge/   # LanceDB table
├── slack-broker/         # Slack Broker project knowledge
│   └── orchestra_knowledge/   # LanceDB table
└── [repo-name]/          # Other repositories...
```

### Knowledge Schema

```javascript
{
  id: "decision-1730699140123-abc123",
  vector: [0.1, -0.3, 0.5, ...],  // 384-dimensional embedding
  text: "We decided to use FastAPI...",
  type: "decision",               // Knowledge category
  project_id: "statushub",        // Repository name
  session_id: "session-xyz",      // Session identifier
  agent: "architect",             // Agent that created it
  timestamp: "2025-11-04T06:00:00.000Z",
  metadata: {
    conversationIndex: 42,
    extractedAt: "2025-11-04T06:00:00.000Z"
  }
}
```

## Configuration

In `config/orchestra-meta.json`:

```json
{
  "knowledgeManager": {
    "enabled": true,
    "perRepositoryContext": true,
    "baseDir": "data/knowledge",
    "embeddingDim": 384,
    "autoCapture": {
      "enabled": true,
      "preCompaction": true,
      "postCompaction": true,
      "triggers": {
        "contextThreshold": 0.8,
        "decisionMade": true,
        "implementationComplete": true,
        "issueResolved": true
      }
    },
    "knowledgeTypes": [
      "architecture",
      "decision",
      "implementation",
      "configuration",
      "credential",
      "issue",
      "pattern",
      "general"
    ],
    "retention": {
      "maxAgeDays": 90,
      "autoCleanup": false
    },
    "integration": {
      "mcpMemory": true,
      "hooks": true,
      "agents": ["all"]
    }
  }
}
```

## Usage

### Command Line Interface

```bash
# Run test suite
cco knowledge test

# Store knowledge
cco knowledge store "We chose Python for ML integration" --type decision

# Search knowledge
cco knowledge search "authentication" --limit 10

# View statistics
cco knowledge stats
```

### CLI Examples

```bash
# Store knowledge via CLI
cco knowledge store "We decided to use FastAPI for the REST API" --type decision --agent architect

# Search for relevant knowledge
cco knowledge search "API authentication" --limit 5

# Get all project knowledge of a specific type
cco knowledge list --type decision --limit 10

# Get statistics
cco knowledge stats
```

### HTTP API

For integration with your own code, use the following HTTP API endpoints:

```bash
# Store knowledge via HTTP
curl -X POST http://localhost:8765/api/knowledge/store \
  -H "Content-Type: application/json" \
  -d '{
    "text": "We decided to use FastAPI for the REST API",
    "type": "decision",
    "agent": "architect"
  }'

# Search knowledge via HTTP
curl -X GET "http://localhost:8765/api/knowledge/search?query=API%20authentication&limit=5"

# Get statistics via HTTP
curl -X GET http://localhost:8765/api/knowledge/stats
```

### Orchestra Conductor Integration

The Rust CLI (`cco`) handles all orchestration. Use these commands in your workflows:

```bash
# Store knowledge from orchestration
cco knowledge store "Implemented JWT with RS256" --type implementation --agent python

# Search knowledge during orchestration
cco knowledge search "database schema"

# Get stats for monitoring
cco knowledge stats
```

## Knowledge Types

### architecture

Strategic design decisions, system architecture, technology stack choices.

```javascript
{
  text: "3-tier architecture: React frontend, Go API, PostgreSQL database",
  type: "architecture",
  agent: "architect"
}
```

### decision

Important decisions made during development.

```javascript
{
  text: "We chose OAuth2 over JWT for better token revocation",
  type: "decision",
  agent: "security"
}
```

### implementation

Details about what was implemented.

```javascript
{
  text: "Implemented rate limiting with Redis, 100 requests per minute",
  type: "implementation",
  agent: "python"
}
```

### configuration

Configuration settings and parameters.

```javascript
{
  text: "Database connection pool: min=5, max=20, timeout=30s",
  type: "configuration",
  agent: "devops"
}
```

### credential

Credential management information (never store actual secrets!).

```javascript
{
  text: "API keys stored in environment variables, rotated monthly",
  type: "credential",
  agent: "security"
}
```

### issue

Problems encountered and their solutions.

```javascript
{
  text: "Fixed memory leak in WebSocket handler by adding cleanup on disconnect",
  type: "issue",
  agent: "go"
}
```

### pattern

Reusable patterns and best practices.

```javascript
{
  text: "Repository pattern: interface in domain, implementation in infrastructure",
  type: "pattern",
  agent: "architect"
}
```

### general

General information that doesn't fit other categories.

```javascript
{
  text: "Project uses semantic versioning: major.minor.patch",
  type: "general",
  agent: "devops"
}
```

## Pre-Compaction Workflow

When context reaches 80% capacity:

1. **Automatic Trigger**: Orchestra detects high context usage
2. **Knowledge Extraction**: Analyzes conversation for critical information
3. **Type Classification**: Categorizes knowledge by type
4. **Agent Attribution**: Identifies which agent created the knowledge
5. **Embedding Generation**: Creates vector embeddings for semantic search
6. **Storage**: Persists to repository-specific LanceDB
7. **MCP Backup**: Also stores in MCP memory as backup
8. **Confirmation**: Returns count of stored items

## Post-Compaction Workflow

After compaction, when resuming work:

1. **Task Analysis**: Analyzes current task description
2. **Semantic Search**: Searches for relevant knowledge using vectors
3. **Project History**: Retrieves recent project knowledge
4. **Context Synthesis**: Combines search results with recent activity
5. **Summary Generation**: Creates actionable summary
6. **Context Restoration**: Provides relevant context to agents

## Best Practices

### 1. Store Knowledge Frequently

Store knowledge after major decisions, implementations, and issue resolutions. The more context you persist, the less knowledge is lost during compaction.

### 2. Use Descriptive Text

```javascript
// Good: Specific and actionable
{
  text: "API rate limiting: 100 req/min per IP, 1000 req/min per API key, using Redis for counter storage",
  type: "implementation"
}

// Bad: Too vague
{
  text: "Added rate limiting",
  type: "implementation"
}
```

### 3. Include Context in Metadata

Attach version numbers, file paths, and timestamps to knowledge entries to make them easier to locate and understand later.

### 4. Search Before Implementing

Before starting a new feature, search the knowledge base for relevant decisions and patterns that may already exist.

### 5. Regular Statistics Review

Periodically check the knowledge base health with `cco knowledge stats` to ensure knowledge is being captured correctly.

## Integration with Agent Workflows

### Architect Agent

```bash
cco knowledge store "Microservices architecture: API Gateway -> Auth Service -> Business Services" \
  --type architecture --agent architect
```

### Coding Agents (Python, Go, Swift, Rust, Flutter)

```bash
cco knowledge store "Implemented retry logic with exponential backoff: 1s, 2s, 4s, 8s max" \
  --type implementation --agent python
```

### Security Auditor

```bash
cco knowledge store "All API endpoints require JWT authentication, public endpoints explicitly marked" \
  --type decision --agent security
```

### DevOps Engineer

```bash
cco knowledge store "Docker image uses multi-stage build, final size 150MB, deploys to ECS Fargate" \
  --type configuration --agent devops
```

## Troubleshooting

### Knowledge Not Persisting

```bash
# Check if Knowledge Manager is enabled
grep -A 5 '"knowledgeManager"' config/orchestra-meta.json

# Check database directory
ls -la data/knowledge/
```

### Search Returns No Results

```bash
# Check if knowledge exists for project
cco knowledge stats

# Try broader search
cco knowledge search "API"
```

### Performance Issues

```bash
# Check number of records
cco knowledge stats

# If too many records, consider cleanup
# Note: Automatic cleanup not yet implemented
```

## Performance Characteristics

- **Storage**: ~1KB per knowledge item
- **Search**: ~10-50ms for semantic search
- **Capacity**: Tested up to 1000 items per repository
- **Embeddings**: 384 dimensions (1.5KB per item)
- **Database**: LanceDB (columnar format, compressed)

## Roadmap

### Implemented

- Per-repository knowledge isolation
- Vector-based semantic search
- Pre/post-compaction hooks
- Knowledge types and categorization
- Agent attribution
- Statistics and monitoring

### Planned

- **Real Embedding Models**: Replace hash-based embeddings with sentence-transformers
- **Automatic Cleanup**: Implement retention policy enforcement
- **Cross-Repository Search**: Search knowledge across multiple related repos
- **Knowledge Export**: Export knowledge to markdown for documentation
- **Knowledge Import**: Import existing docs into knowledge base
- **Advanced Filters**: Filter by date range, multiple agents, etc.
- **Knowledge Visualization**: Web UI for browsing knowledge base
- **Similarity Clustering**: Group related knowledge items

## Summary

The Knowledge Manager provides a robust, scalable solution for knowledge retention across Claude Code compactions. With per-repository isolation, semantic search, and automatic capture/retrieval, it ensures that critical project knowledge is never lost and is always accessible when needed.

**Key Benefits:**
- Zero knowledge loss across compactions
- Intelligent semantic search
- Per-repository context isolation
- Automatic capture and retrieval
- Complete knowledge statistics
- Seamless orchestra integration

**Getting Started:**
1. Enable Knowledge Manager in `config/orchestra-meta.json`
2. Use `cco knowledge store` to capture critical decisions
3. Let pre/post-compaction hooks work automatically
4. Search knowledge with `cco knowledge search` when needed

---

See also:
- [Credential Management](Credential-Management)
- [Hooks User Guide](Hooks-User-Guide)
- [Terminal UI](Terminal-UI)
- [Auto-Update](Auto-Update)
