# Delegation Strategy

A comprehensive guide to delegation patterns and autonomous operations in the Claude Orchestra. This covers the "delegate everything" principle, knowledge retention across compactions, autonomous error recovery, decision authority boundaries, and the framework for extended multi-hour operation.

## Core Principle: Delegate Everything, Coordinate Only

### What the Orchestrator Should Do
- Understand user requirements
- Break down into tasks
- Spawn specialized agents
- Review agent results
- Synthesize final output
- Coordinate between agents

### What the Orchestrator Should NOT Do
- Write code directly
- Read large files
- Implement features
- Search codebases extensively
- Run tests
- Generate documentation
- Any task that consumes significant context

## Delegation Rules

### Rule 1: Always Use Agents for Work

**Instead of:**
```javascript
Read("app.py")
Write("app.py", updatedCode)  // WRONG
```

**Do this:**
```javascript
Task("Python Specialist",
  "Read app.py, analyze the authentication flow, and add rate limiting. Report what you changed.",
  "python-pro")
```

### Rule 2: Batch Related Tasks to Same Agent

**Instead of** multiple separate tasks, give one agent comprehensive instructions:

```javascript
Task("Python Specialist",
  "Complete the following tasks:
  1. Add rate limiting to login endpoint
  2. Implement password reset flow
  3. Add email verification
  4. Write tests for all new features
  Report: What you implemented, any issues, test results.",
  "python-pro")
```

### Rule 3: Use Research Agents for Exploration

**Instead of** the orchestrator exploring the codebase:

```javascript
Task("Code Researcher",
  "Explore the Python codebase and summarize:
  - Authentication implementation
  - API endpoint structure
  - Database models
  Return a concise summary with file paths and key functions.",
  "technical-researcher")
```

### Rule 4: Let Agents Make Implementation Decisions

Give agents requirements, not implementation details:

```javascript
Task("Python Specialist",
  "Implement user authentication with:
  - JWT tokens
  - Password hashing
  - Email verification
  - Rate limiting
  You decide framework choices, file organization, libraries.
  Report: Your architectural decisions and why.",
  "python-pro")
```

### Rule 5: Request Results, Not Step-by-Step Updates

Let agents work autonomously and report when done:

```javascript
Task("Python Specialist",
  "Implement complete user authentication feature:
  - Models, controllers, routes
  - Tests, documentation
  - Database migrations
  Work autonomously. Report when done with:
  what you built, files changed, test results, any issues.",
  "python-pro")
```

## Knowledge Retention Strategy

### The Problem: Context Loss from Compaction

When Claude's context fills up, compaction summarizes the conversation, losing:
- Detailed architectural decisions
- Implementation patterns discovered
- Configuration details
- Credential locations
- Bug fixes and their reasons

### Solution: Multi-Layer Knowledge Preservation

#### Layer 1: Knowledge Manager

Store critical decisions before compaction:

```bash
cco knowledge store \
  "Architecture: JWT auth with refresh tokens, 30-day key rotation" \
  --type decision --agent architect

cco knowledge store \
  "Config: PostgreSQL with connection pooling, Alembic migrations" \
  --type decision --agent architect

cco knowledge store \
  "Pattern: Custom exceptions with error codes, using RFC 7807" \
  --type decision --agent architect
```

Retrieve knowledge after compaction:

```bash
cco knowledge search "architecture decisions"
cco knowledge search "configuration"
cco knowledge search "patterns"
```

#### Layer 2: LanceDB RAG Integration

The Knowledge Manager uses LanceDB for semantic search across all stored knowledge:
- Vector database with 384-dimension embeddings
- Fast similarity search (~10-50ms)
- Persistent storage across sessions and compactions
- Per-repository context isolation

#### Layer 3: Persistent Documentation

Technical Writer maintains live documentation as a persistent record that survives compactions:

```javascript
Task("Technical Writer",
  "Update architecture documentation with:
  - Decision: [decision]
  - Implementation: [implementation]
  - Reasoning: [reasoning]
  Store in: docs/architecture/decisions.md",
  "technical-writer")
```

### Pre-Compaction Protocol

Runs automatically before compaction:

```javascript
await orchestra.preCompactionHook(conversation, context);
// Knowledge Manager extracts and stores:
// - Architecture decisions and patterns
// - Implementation details and code changes
// - Configuration and setup information
// - Credentials and integration configs
// - Issues, bugs, and resolutions
// - Agent activities and decisions
// - Test results and coverage
```

### Post-Compaction Protocol

Runs immediately after compaction:

```javascript
await orchestra.postCompactionHook(currentTask, context);
// Knowledge Manager retrieves:
// - Semantic search for knowledge related to current task
// - Recent project knowledge
// - Context summary for agents
```

## Autonomous Operation Framework

### Model Fallback System

Ensures continuity when primary models hit limits:

| Trigger | Action |
|---------|--------|
| Token Limit (80%) | Proactive switch from Opus 4.1 to Sonnet 4.5 |
| Rate Limit | Reactive switch to fallback model |
| Availability | Switch if primary model unavailable |

Fallback is automatic, transparent to agents, and logged for metrics. Previous context is preserved via Knowledge Manager.

### Error Recovery System

The orchestra autonomously recovers from common errors:

| Error Type | Autonomous Recovery | Escalation Trigger |
|-----------|---------------------|-------------------|
| API timeout | Retry 3x with exponential backoff | All retries fail |
| Test failure | Re-run tests, check for race conditions | Consistent failure after 2 runs |
| Dependency conflict | Try compatible versions | No compatible version found |
| Build failure | Clean build, check logs | Unknown error pattern |
| File not found | Search for file, check if renamed | File genuinely missing |
| Rate limit | Wait and retry | Persistent rate limiting |
| Auth failure | Refresh tokens, check credentials | Invalid credentials |

**Recovery Strategy: Exponential Backoff**

```javascript
async function retryWithBackoff(operation, maxAttempts = 3) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxAttempts) throw error;
      const delay = Math.pow(2, attempt) * 1000; // 2s, 4s, 8s
      await sleep(delay);
    }
  }
}
```

**Recovery Strategy: Graceful Degradation**

If full feature fails, implement a minimal viable version first, then iterate.

### Decision Authority Matrix

Clear guidelines on what agents can decide autonomously:

| Risk Level | Examples | Authority | User Approval |
|-----------|----------|-----------|---------------|
| **Low** | Code formatting, minor version updates, test strategies, file organization | Any agent | Never needed |
| **Medium** | Technology within approved stack, API design, DB schema, security approach | Architect + specialist | No -- document in Knowledge Manager |
| **High** | New external service, major architecture change, breaking API change, production deploy | Architect | Yes -- checkpoint required |

### Progress Checkpointing

The orchestra creates checkpoints at defined milestones:

1. Discovery complete
2. Architecture design complete
3. Each major component implemented
4. Tests passing for each component
5. Security audit complete
6. Documentation complete
7. Deployment scripts ready
8. Full integration tests passing

**Checkpoint Protocol:**

```javascript
async function createCheckpoint(milestone) {
  const state = {
    milestone, timestamp, percentComplete,
    agentStates, completedTasks, pendingTasks,
    artifacts, testResults
  };
  await storeInMemory({ key: `checkpoints/${milestone}/${Date.now()}`, value: state });
  await broadcastProgress({ milestone, percentComplete, estimatedTimeRemaining });
}
```

### Heartbeat and Coordination

For long-running operations (2+ hours):

- **Heartbeat Protocol**: Agents check in every 10 minutes
- **State Refresh**: Agents refresh shared memory every 30 minutes
- **Timeout Recovery**: Automatic agent respawn if heartbeat stops after 15 minutes
- **Coordination Refresh**: Re-sync all agents every hour

### Autonomous Testing and Quality

The QA Engineer automatically handles test failures:

| Failure Pattern | Autonomous Fix |
|----------------|----------------|
| Timing issue | Add wait statements |
| Flaky test | Stabilize test |
| Outdated assertion | Update assertions |
| Code change needed | Request fix from coding agent |

## Critical Information to Persist

The following state must survive compactions:

```
architect/
  specification          - Complete project spec from discovery
  decisions              - All architecture decisions with rationale
  definition-of-done     - Acceptance criteria and success metrics
  current_phase          - Which workflow phase we're in

credentials/
  inventory              - All credentials needed
  access_methods         - How to access each system
  rotation_schedule      - When credentials need updating

integrations/
  salesforce/            - OAuth tokens, instance URLs
  authentik/             - Provider configs, flow IDs
  apis/                  - Rate limits, endpoints, auth patterns

agents/
  [agent-name]/
    completed_tasks      - What this agent finished
    in_progress          - Current work
    pending              - Queued work
    blockers             - What's blocking progress

testing/
  test_results           - All test outcomes
  coverage               - Code coverage metrics
  failed_tests           - Tests that need attention
```

## Success Metrics

### Autonomous Operation Duration
- **Target (1 month)**: 2-4 hours autonomous operation
- **Target (3 months)**: 8+ hours autonomous operation

### User Intervention Frequency
- **Target (1 month)**: Every 2-4 hours
- **Target (3 months)**: Only for high-risk decisions

### Error Recovery Rate
- **Target (1 month)**: 70% errors recovered autonomously
- **Target (3 months)**: 90% errors recovered autonomously

### Decision Autonomy
- **Target (1 month)**: 80% decisions made autonomously
- **Target (3 months)**: 95% decisions made autonomously

### Delegation Targets
- 90%+ of work delegated to agents
- Orchestrator uses less than 20% of context
- Zero knowledge loss across compactions

## Risks and Mitigations

### Risk: Autonomous Decisions Diverge from User Intent
**Mitigation:** Strong initial specification from discovery, document all decisions, user can review decision log, rollback capability

### Risk: Runaway Token Usage
**Mitigation:** Token monitoring and budgets, automatic fallback to cheaper models, hard limits on total spend

### Risk: Compounding Errors
**Mitigation:** Checkpoint frequently, rollback to last good state, escalate after N failed recovery attempts, test suite catches regressions

### Risk: Security Issues from Autonomous Decisions
**Mitigation:** Security agent reviews all changes, predefined security policies, no autonomous production deployments, security scan before each checkpoint

## Safety Mechanisms

### Automatic Rollback
If critical quality issues are detected, roll back to the last good checkpoint and notify the user.

### Budget Limits
If token usage approaches 90% of budget, notify the user and optimize for efficiency.

### Security Gates
The Security Auditor can block deployment if critical vulnerabilities are found. No autonomous production deployments are permitted.

## Complete Delegation Workflow Example

```
1. User: "Add OAuth2 authentication with Google and GitHub"

2. Orchestrator analyzes (minimal context use):
   - Needs: Architecture, Python implementation, security review, docs
   - Spawn: Architect, Python Expert, Security, Technical Writer

3. Spawn ALL agents in ONE message:
   Task("Chief Architect", "Design OAuth2 flow...", "backend-architect", "opus")
   Task("Python Specialist", "Implement OAuth2...", "python-pro")
   Task("Security Auditor", "Review OAuth2...", "security-auditor")
   Task("Technical Writer", "Document OAuth2...", "technical-writer")

4. Orchestrator reviews results (minimal context):
   - Architect: "Designed OAuth2 flow, stored in memory"
   - Python: "Implemented in app/auth/oauth.py, tests pass"
   - Security: "Found 2 issues, fixed by Python Expert"
   - Writer: "Docs at docs/authentication/oauth.md"

5. Orchestrator synthesizes:
   "OAuth2 authentication complete:
    - Architecture: Secure token flow with refresh
    - Implementation: app/auth/oauth.py
    - Security: Reviewed and approved
    - Documentation: Complete
    - Tests: Passing"

6. Store knowledge for future:
   cco knowledge store "OAuth2 Google+GitHub implemented" --type completion
```

---

See also:
- [Orchestration Guide](Orchestration-Guide) -- How to use the orchestra system
- [Example Workflows](Example-Workflows) -- Real workflow examples
- [TDD Pipeline](TDD-Pipeline) -- TDD methodology guide
- [Agent Architecture](Agent-Architecture) -- How agents work and model tiers
