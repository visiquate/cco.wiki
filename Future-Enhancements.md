# Future Enhancements

Planned enhancements for the Claude Orchestra system, including ccproxy integration for local LLM routing, VectorDB elimination investigation, and LanceDB Rust integration analysis.

**Status: Planned enhancements -- not yet implemented.**

## Current System Status

The Claude Orchestra currently operates with direct Claude API integration using 117 specialized agents across 3 model tiers:

- **1 agent** uses Opus 4.1 (Chief Architect)
- **35 agents** use Sonnet 4.5 (intelligent managers, reviewers, complex coding)
- **81 agents** use Haiku 4.5 (basic coders, simple documentation, utilities)

All agents coordinate through the Knowledge Manager system with zero dependencies on external routing infrastructure.

## ccproxy Integration (Planned)

The planned future enhancement is to integrate **ccproxy (LiteLLM Proxy)** for local LLM routing, which would provide cost reduction, privacy preservation, performance optimization, and extended offline capability.

### Benefits

1. **Cost Reduction**: $300-450/month estimated savings
   - Route Haiku/Sonnet agents to local Ollama models
   - Eliminate recurring Claude API costs for routine operations

2. **Privacy Preservation**: On-premise model execution
   - Local LLM execution without cloud API calls
   - Sensitive data remains on internal infrastructure
   - Compliance with strict data residency requirements

3. **Performance Optimization**: Reduced latency for basic tasks
   - Local model response times
   - No network roundtrip delays
   - Parallel local execution capabilities

4. **Autonomy**: Extended offline capability
   - Reduced dependency on cloud API availability
   - Continued operation during network outages
   - Improved resilience and reliability

### Hardware Requirements

The ccproxy deployment requires a dedicated Mac mini or similar machine with:

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| RAM | 32 GB | 64 GB |
| Storage | 100 GB+ SSD | 200 GB+ SSD |
| CPU | 8+ cores | Apple Silicon M-series |
| Network | Gigabit | Gigabit |
| OS | macOS (latest) | macOS (latest) |

**RAM allocation estimates:**
- ~20 GB for qwen2.5-coder:32b-instruct (Sonnet 4.5 equivalent)
- ~5 GB for qwen-fast:latest (Haiku 4.5 equivalent)
- ~35 GB for qwen-quality-128k:latest (complex reasoning)

### Architecture Overview

```
                Claude Orchestra - Agent Execution
                       (117 agents total)
                              |
         +--------------------+--------------------+
         |                    |                    |
    Current              Future (Phase 1)     Future (Phase 2)
  Direct Claude           ccproxy              Hybrid Fallback
     API                  Routing              to Claude
      |                    |                    |
    Direct            LiteLLM Proxy        Intelligent
    Claude            + Ollama             Fallback
    Opus/             Local LLMs           Logic
    Sonnet/
    Haiku

All models respond with Claude API-compatible interface
```

### Implementation Timeline

**Status: Pending hardware availability.**

**Phase 1: Preparation** (Completed)
- Architecture design documented
- Configuration files created (config.yaml, launchd plist)
- Deployment procedures documented
- Decision records (ADRs) completed

**Phase 2: Deployment** (Pending)
- Acquire Mac mini hardware (32 GB+ RAM, SSD)
- Install Ollama and qwen models
- Deploy ccproxy service
- Configure Traefik integration
- Test model routing

**Phase 3: Integration** (Pending)
- Integrate ccproxy routing into orchestra-meta.json
- Implement intelligent fallback logic
- Add health checks and monitoring
- Performance benchmarking

**Phase 4: Production** (Pending)
- Full production deployment
- Monitoring and alerting setup
- Cost savings validation
- Agent optimization based on local performance

### Cost Impact

| Metric | Current | With ccproxy |
|--------|---------|-------------|
| Monthly API cost | $1,800-2,400 | $300-450 savings |
| Net savings | -- | ~60-70% reduction |
| Payback period | -- | 2-3 months hardware cost recovery |

### Performance Impact

| Metric | Improvement |
|--------|------------|
| Latency | 50-75% reduction for routine operations |
| Throughput | 2-3x increase with local parallelization |
| Concurrency | Unlimited local agent execution |

### Intelligent Fallback

When implemented, the system will use intelligent fallback logic:
- Try local Ollama model first
- Fall back to Claude API if model unavailable
- Automatically adjust retry logic based on availability
- Migration will be transparent to users and agents

## VectorDB Elimination Investigation

Investigation into eliminating the VectorDB external dependency from CCO to achieve zero-dependency shipping.

### Problem Statement

VectorDB dependency (Node.js + LanceDB) complicates CCO shipping:
- Requires external Node.js runtime (150 MB+)
- Adds npm package dependencies
- Increases distribution complexity
- Creates maintenance overhead

### Current Usage Analysis

```
Data Volume:       6.5 MB
Entry Count:       ~1,000
Repositories:      2
Dependencies:      Node.js + vectordb
Distribution Size: ~205 MB
Performance:       50-230ms per operation
Search Type:       Hash-based (not semantic)
```

Key finding: The current implementation uses **hash-based embeddings**, not true semantic search. The VectorDB infrastructure is underutilized for the actual data volume and query patterns.

### Recommendation: Embedded SQLite

Replace Node.js + LanceDB with embedded SQLite in the CCO daemon. Zero external dependencies, better performance, simpler shipping.

**Why SQLite:**
1. SQLite already in CCO daemon (for metrics)
2. Zero external dependencies
3. Better performance (10-20x faster)
4. Single binary distribution
5. Full-text search via SQLite FTS5

**Proposed schema:**

```sql
CREATE TABLE knowledge_store (
    id TEXT PRIMARY KEY,
    text TEXT NOT NULL,
    entry_type TEXT NOT NULL,
    project_id TEXT NOT NULL,
    agent TEXT,
    timestamp INTEGER NOT NULL,
    metadata TEXT
);

CREATE VIRTUAL TABLE knowledge_fts USING fts5(text);
```

### Performance Comparison (SQLite vs LanceDB)

| Operation | LanceDB (Current) | SQLite FTS5 | Improvement |
|-----------|--------------------|-------------|-------------|
| Store | 50 ms | 2 ms | **25x faster** |
| Search | 230 ms | 5-10 ms | **23-46x faster** |
| Stats | 150 ms | 1 ms | **150x faster** |

### Shipping Impact

| Metric | Current (LanceDB) | Proposed (SQLite) | Change |
|--------|--------------------|-------------------|--------|
| Distribution size | ~205 MB | ~5 MB | 97% reduction |
| External dependencies | Node.js + npm | None (embedded) | Zero dependencies |
| Search type | Hash-based | FTS5 full-text | Better capability |
| Performance | 50-230 ms/op | 2-10 ms/op | 10-20x faster |

### Implementation Roadmap (SQLite)

**Total effort:** 15-22 hours over 4 weeks.

| Phase | Hours | Work |
|-------|-------|------|
| 1. Schema Extension | 2 | Add knowledge_store table, FTS5 virtual table, indexes |
| 2. Persistence Methods | 3 | Implement store, search, get_project, get_stats |
| 3. Daemon API | 3 | Add /api/knowledge/store, /search, /stats endpoints |
| 4. CLI Integration | 2 | Add `cco knowledge` subcommand |
| 5. Migration Tool | 3 | Read existing LanceDB data, convert, verify |
| 6. Cleanup | 2 | Remove vectordb dependency, knowledge-manager.js, update docs |
| **Total** | **15** | Core work |
| **Buffer** | **7** | Testing, debugging |

### Migration Strategy

**Step 1:** Implement SQLite knowledge store (run in parallel with existing system for verification)

**Step 2:** One-time data migration
```bash
cco migrate-knowledge \
  --from ~/git/cc-orchestra/data/knowledge/ \
  --to ~/.cco/daemon.db \
  --verify
```

**Step 3:** Cutover -- update all references, remove knowledge-manager.js, remove vectordb dependency

**Step 4:** Cleanup after 30 days -- remove archived LanceDB data, update documentation

**Rollback plan:** Keep LanceDB data backup for 30 days. Can export SQLite to JSON and re-import to LanceDB if needed.

### Alternatives Considered

| Option | Pros | Cons | Decision |
|--------|------|------|----------|
| **A. File-Based JSON** | Simple, human-readable, zero deps | Slow search O(n), no indexing | Not recommended |
| **B. Embedded SQLite** | Fast, embedded, FTS5, scalable | Requires Rust implementation | **Recommended** |
| **C. Eliminate Persistence** | Zero complexity | Loses all knowledge between sessions | Too extreme |
| **D. In-Memory Inverted Index** | Fast, pure Rust | Reinvents SQLite, limited scalability | Not needed |

### When to Use VectorDB Instead

Only if ALL of these conditions are met:
- 10,000+ knowledge entries per repository
- True semantic search required (not hash-based)
- Cross-project knowledge synthesis
- Real embedding model integration

Current reality: 6.5 MB data (too small), hash-based embeddings (not semantic), single-project queries, no embedding model. SQLite is the right choice for current needs.

## LanceDB Rust Integration (Alternative)

An alternative approach to the SQLite recommendation: embed LanceDB directly in the CCO daemon using the official Rust SDK, achieving single-binary distribution while retaining vector search capabilities.

### Quick Facts

| Question | Answer |
|----------|--------|
| Official Rust SDK? | Yes -- `lancedb = "0.22.3"` on crates.io |
| Production ready? | Yes -- 444K+ downloads, active development |
| Feature parity? | Better than Node.js (SQL, FTS, GPU) |
| License? | Apache 2.0 |
| Binary size impact? | +10 MB |
| Implementation effort? | ~3 weeks (53 hours) |
| Data migration? | Direct file copy (same Arrow format) |
| Performance? | 2-4x faster than Node.js (zero-copy, Rust native) |

### Architecture Comparison

**Before (Node.js):**
```
Agent --> subprocess spawn --> node knowledge-manager.js --> LanceDB
          (50-200ms)           (Node.js runtime)
```

**After (Rust Embedded):**
```
Agent --> HTTP API --> CCO Daemon (Rust) --> LanceDB (embedded)
          (1-5ms)     (single process)
```

### Feature Comparison: Rust vs Node.js SDK

| Feature | Node.js | Rust | Winner |
|---------|---------|------|--------|
| Vector search | Yes | Yes | Tie |
| Metadata filtering | Post-filter | SQL WHERE | **Rust** |
| Full-text search | No | Yes | **Rust** |
| SQL queries | No | Yes | **Rust** |
| Batch operations | Loop | Native | **Rust** |
| GPU acceleration | No | Yes | **Rust** |
| Zero-copy | No | Yes | **Rust** |

### Performance Projections

| Operation | Node.js | Rust | Improvement |
|-----------|---------|------|-------------|
| Vector search (10K) | 100-200 ms | 30-60 ms | **3x faster** |
| Batch insert (100) | 200-500 ms | 50-100 ms | **4x faster** |
| Startup time | 50-200 ms | 0 ms | Eliminated |
| Memory overhead | 50-100 MB | 10-20 MB | **5x less** |

### Implementation Timeline

**Total effort:** 53 hours over 3 weeks.

**Week 1: Foundation (20 hours)**
- Add dependencies
- Implement data models
- Implement VectorStore
- Implement EmbeddingGenerator
- Implement basic search

**Week 2: Integration (20 hours)**
- HTTP API endpoints
- KnowledgeManager orchestration
- Daemon integration
- Data migration script
- Integration testing

**Week 3: Rollout (13 hours)**
- Agent CLI wrapper (backward compatibility)
- Agent instruction updates
- Documentation
- Performance benchmarking
- Production deployment

### Data Migration

The Rust SDK can read existing Node.js LanceDB data directly -- both use the same Arrow/Parquet format:

```bash
cp -r data/knowledge/* ~/.cco/knowledge/
```

No conversion needed.

### What Changes for Agents

**Option 1: Keep CLI Interface (Recommended)**

Agents do not need to change. A shell wrapper handles HTTP calls internally, providing backward compatibility.

**Option 2: Direct HTTP API**

More powerful, but requires agent instruction updates:
```bash
curl -X POST http://127.0.0.1:3000/api/knowledge/store \
  -H "Authorization: Bearer $(cat ~/.cco/api_token)" \
  -H "Content-Type: application/json" \
  -d '{"text": "...", "knowledge_type": "decision", "agent": "architect"}'
```

### Risks and Mitigation

| Risk | Impact | Mitigation | Status |
|------|--------|-----------|--------|
| Embedding quality | Different model behavior | Benchmark quality before rollout, fallback to API embeddings | Low risk |
| Data migration | Corruption or data loss | Test on copy first, validate integrity, keep Node.js backup 1 month | Low risk |
| Binary size | LanceDB + Arrow might bloat binary | Release profile optimizations, accept larger binary for single-binary benefits | Low risk |

## SQLite vs LanceDB Rust: Decision Summary

Both approaches achieve the core goal of eliminating the Node.js dependency. Here is a comparison:

| Factor | SQLite (Option B) | LanceDB Rust |
|--------|-------------------|-------------|
| Effort | 15-22 hours | 53 hours |
| Timeline | 4 weeks | 3 weeks |
| Binary size impact | Minimal (already embedded) | +10 MB |
| Performance gain | 10-20x over current | 2-4x over current |
| Vector search | No (FTS5 keyword search) | Yes (similarity search) |
| Future scalability | Millions of entries (FTS5) | Millions of vectors (GPU, SQL) |
| Complexity | Low | Medium |
| Dependencies added | None | lancedb crate + Arrow |

**SQLite** is recommended for current needs (small data, hash-based embeddings, no true semantic search). **LanceDB Rust** is the better choice if true vector search and embedding-based retrieval become requirements in the future.

## Planned Documentation

When ccproxy is implemented, documentation will be added covering:

**Routing Documentation:**
- LLM Routing Guide -- Complete routing strategy between Claude API and local models
- Hybrid Routing Setup -- Intelligent fallback configuration
- Model Discovery Summary -- Available Ollama models and capabilities
- Routing Table -- Comprehensive agent-to-model routing table

**Qwen Model Documentation:**
- Usage examples and best practices
- Performance metrics and capabilities analysis
- Model version tracking and updates

**Bearer Authentication:**
- Bearer token authentication configuration
- Implementation details for secure token handling

**Deployment and Operations:**
- Deployment status and readiness
- Completion checklist
- Health check optimization

## FAQ

### When will ccproxy be deployed?
Timeline is dependent on hardware availability. Documentation is complete and ready for immediate deployment once a Mac mini with 32 GB+ RAM is procured.

### Will the system change after ccproxy deployment?
No. The Claude API interface will remain identical. The change will be transparent to users -- agents will simply route requests to local models instead of Claude API without changing their behavior.

### Can I opt into local models now?
Not yet. The infrastructure is documented but not deployed. Once hardware is available, local model routing will be optional, with automatic fallback to Claude API for edge cases.

### Why not keep VectorDB for semantic search?
Current implementation uses hash-based embeddings, not true semantic search. No benefit over SQLite FTS5. If true semantic search is needed in future, can add pgvector or Qdrant.

### What about data loss during VectorDB migration?
Migration tool preserves all data. Verification step confirms 100% migration. Keep LanceDB backup for 30 days as rollback option.

### How does VectorDB elimination affect shipping timeline?
Accelerates shipping. Eliminates the Node.js dependency blocker. Single binary is easier to distribute and test.

### What if we need more than 6.5 MB of knowledge later?
SQLite scales to millions of entries. FTS5 handles gigabytes efficiently. No concerns up to 1 GB+ datasets.

---

See also:
- [Home](Home)
- [Features Overview](Features-Overview)
- [Agent System](Agent-System)
- [Configuration](Configuration)
- [Development Guide](Development-Guide)
- [Orchestration Sidecar](Orchestration-Sidecar)
