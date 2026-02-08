# Orchestration Guide

A comprehensive guide for using the Claude Orchestra system, including invocation patterns, coordination protocols, and the rules that govern orchestrator behavior.

## Overview

Claude Orchestra is a multi-agent development system with **117 specialized agents** (1 Opus + 35 Sonnet + 81 Haiku) organized across 13 functional sections using TDD-aware coordination.

All agents use the direct Claude API. Agent definitions are stored as markdown files in `src/agents/`.

## Autopilot Mode

Autopilot Mode enables the Chief Architect to work autonomously for extended periods with minimal human intervention.

### Starting Autopilot

```
/autopilot Build a REST API with JWT authentication and Docker deployment
```

The Chief Architect will:
1. Analyze the goal and break it into phases
2. Strategically spawn agents based on task needs
3. Make technical decisions autonomously
4. Report progress every 2 minutes
5. Complete the entire task end-to-end

### Control Commands

| Command | Description |
|---------|-------------|
| `/autopilot <goal>` | Start autonomous session with a goal |
| `/autopilot-resume` | Resume after natural pause |
| `/autopilot-stop` | Stop and show completion summary |
| `/autopilot-status` | Check progress without interrupting |

### Natural Interruption

Send any message during autopilot to pause execution. The Chief Architect will:
- Complete the current agent's work
- Save progress to Knowledge Manager
- Present a status update
- Wait for your instructions

Resume with `/autopilot-resume` or redirect with a new `/autopilot <new-goal>`.

### Safety Features

- **Max Runtime:** 4-hour limit (configurable)
- **Approval Gates:** Destructive operations require user confirmation
- **Decision Audit Trail:** All decisions logged in Knowledge Manager
- **Progress Updates:** Every 2 minutes with current status and completed items
- **Error Recovery:** Automatic retry with escalation for persistent failures

## The Primary Rule: Delegate Everything

**The orchestrator is a coordinator, not a coder.**

### What the Orchestrator Does

- Analyze user requirements
- Break down tasks into agent assignments
- Spawn agents using the Task tool in parallel
- Review agent results
- Synthesize outputs into a final response
- Coordinate between agents via shared memory
- Make decisions about which agents to use

### What the Orchestrator Does NOT Do

- Write code directly
- Implement features
- Create implementation files
- Read/edit implementation files
- Install packages
- Run tests
- Any work that an agent should do

### Verification Checklist

Before doing ANY work, ask:
- Am I about to write code? --> **DELEGATE TO CODING AGENT**
- Am I about to create a file? --> **DELEGATE TO APPROPRIATE AGENT**
- Am I about to install a package? --> **DELEGATE TO CODING AGENT**
- Am I about to read implementation code? --> **DELEGATE TO RESEARCH AGENT**
- Am I about to run tests? --> **DELEGATE TO QA ENGINEER**

If the answer is YES to any question, **STOP and DELEGATE**.

### When the Orchestrator Can Act Directly

Only in these rare cases:
1. Creating coordination documents
2. Updating orchestra configuration
3. Reading delegation strategy docs
4. Simple git operations (git status, git log) for context
5. Directory listing (ls) to understand structure

## Invoking the Orchestra

### Single Message Invocation

Spawn ALL agents in ONE message using the Task tool:

```javascript
Task("Chief Architect", "Analyze requirements and design architecture.", "system-architect", "opus")
Task("TDD Coding Agent", "Write failing tests BEFORE implementation.", "tdd-coding-agent", "sonnet")
Task("Python Specialist", "Implement API with FastAPI.", "python-expert", "haiku")
Task("Security Auditor", "Review authentication security.", "security-auditor", "sonnet")
Task("Test Engineer", "Validate test coverage.", "test-automator", "sonnet")
Task("Technical Writer", "Document API endpoints.", "documentation-expert", "haiku")

TodoWrite({ todos: [
  {content: "Analyze requirements", status: "in_progress", activeForm: "Analyzing requirements"},
  {content: "Design API architecture", status: "pending", activeForm: "Designing API architecture"},
  {content: "Write authentication tests", status: "pending", activeForm: "Writing authentication tests"},
  {content: "Implement authentication", status: "pending", activeForm: "Implementing authentication"},
  {content: "Security audit", status: "pending", activeForm: "Performing security audit"},
  {content: "Document endpoints", status: "pending", activeForm: "Documenting endpoints"}
]})
```

### Agent Selection Quick Reference

| User Request | Agents to Spawn |
|-------------|-----------------|
| "Implement X in Python" | Python Specialist, QA Engineer, Documentation Lead |
| "Build iOS app" | Swift Specialist, UX Designer, QA Engineer |
| "Add authentication" | Architect, Language Specialist, Security Auditor, QA |
| "Deploy to AWS" | DevOps Engineer, Security Auditor |
| "Integrate Salesforce" | Architect, Salesforce Specialist, QA Engineer |
| "Fix security issue" | Security Auditor, relevant coding specialist, QA |
| "Improve UX" | UX Designer, relevant coding specialist, QA |
| "Write docs" | Technical Writer or Documentation Lead |

## Coordination Protocol

### Before Work

```bash
# Review knowledge base for context
cco knowledge search "task keywords"
cco knowledge search "architect decisions"
```

### During Work

```bash
# CRITICAL: Always read files COMPLETELY
Read /path/to/file.py  # CORRECT

# Store progress in knowledge base
cco knowledge store "Edit: filename.py - added authentication" --type edit --agent python-specialist
cco knowledge store "Progress: tests passing" --type status --agent test-engineer
```

### After Work

```bash
# Document completion
cco knowledge store "Task complete: authentication implemented" --type completion --agent python-specialist
```

## How to Delegate

### Step 1: Analyze Request

```
User: "Build a REST API with authentication"

Orchestrator thinks:
- Need architecture    --> Chief Architect
- Need Python API      --> Python Specialist
- Need security review --> Security Auditor
- Need tests           --> QA Engineer
- Need docs            --> Technical Writer + Documentation Lead
```

### Step 2: Spawn ALL Agents in ONE Message

```javascript
[Single Message with all Task calls]:
  Task("Chief Architect", "Design API architecture...", "backend-architect", "opus")
  Task("Python Specialist", "Implement API...", "python-pro", "sonnet")
  Task("Security Auditor", "Review security...", "security-auditor", "sonnet")
  Task("QA Engineer", "Create tests...", "test-automator", "sonnet")
  Task("Technical Writer", "Write API guide...", "technical-writer", "sonnet")
  Task("Documentation Lead", "Add code docs...", "fullstack-developer", "haiku")

  TodoWrite({ todos: [...all tasks...] })
```

### Step 3: Review Results

After agents complete:
- Read agent reports
- Synthesize into final response
- Identify any issues
- Spawn follow-up agents if needed

### Step 4: Respond to User

```
"I've coordinated the team to build your REST API:

- Chief Architect designed the architecture
- Python Specialist implemented the API
- Security Auditor reviewed and approved
- QA Engineer created comprehensive tests
- Documentation team completed guides

The API is ready at /api/v1/"
```

## Knowledge Manager Usage

### Search Knowledge

```bash
cco knowledge search "authentication"
cco knowledge search "API design decisions"
cco knowledge stats
cco knowledge list --limit 20
```

### Store Knowledge

```bash
# Store decisions
cco knowledge store "Decision: Use JWT for authentication" --type decision --agent architect

# Store edits
cco knowledge store "Edit: auth.py - implemented JWT validation" --type edit --agent python-specialist

# Store status
cco knowledge store "Progress: 80% complete, testing remaining" --type status --agent test-engineer

# Store completion
cco knowledge store "Task complete: authentication system ready" --type completion --agent python-specialist
```

## Credential Management

### Basic Commands

```bash
cco credentials store api_key "secret_value" --credential-type api-token --service github
cco credentials retrieve api_key
cco credentials list
cco credentials check-rotation
cco credentials delete api_key
```

### Security Features

- OS Keyring Integration (macOS Keychain, Linux Secret Service, Windows DPAPI)
- FIPS 140-2 Compliant Encryption (AES-256-GCM)
- Secure Memory Management (SecretString zeroization)
- Comprehensive Audit Logging
- Rate Limiting (10 attempts per 60 seconds)
- Automatic Rotation Tracking

**NEVER hardcode credentials in source code.**

## TDD-Aware Coordination Flow

1. User provides requirement
2. Initialize Knowledge Manager
3. All agents spawn in parallel (ONE message)
4. Architect analyzes and designs (Opus)
5. TDD Agent writes tests FIRST (Sonnet)
6. Language specialists implement (Haiku)
7. Test engineers validate coverage (Sonnet)
8. Security auditors review (Sonnet)
9. Documentation writers update docs (Haiku)
10. Architect reviews and approves (Opus)

**Key Principle**: Tests written BEFORE implementation.

## Common Violations to Avoid

### Violation 1: Reading Implementation Files
- Wrong: Orchestrator reads `src/app.py` to understand code
- Right: Delegate to a specialist agent to analyze and explain

### Violation 2: Writing Code
- Wrong: Orchestrator writes `src/new_feature.py`
- Right: Delegate to the appropriate coding specialist

### Violation 3: Installing Packages
- Wrong: Orchestrator runs `npm install lancedb`
- Right: Delegate to coding agent to add dependency and integrate

### Violation 4: Running Tests
- Wrong: Orchestrator runs `pytest tests/`
- Right: Delegate to QA Engineer to run tests and report results

### Violation 5: Creating Documentation Files
- Wrong: Orchestrator writes `docs/API_GUIDE.md`
- Right: Delegate to Technical Writer to create documentation

## Common CLI Commands

```bash
# View orchestra configuration
cco orchestra stats

# Generate workflow
cco orchestra generate "Build REST API with auth"

# Generate complete workflow with todos
cco orchestra workflow "Build REST API with auth"

# Estimate cost before running
cco orchestra estimate "Build REST API with auth"

# Export workflow to JSON
cco orchestra export "Build REST API with auth" --output workflow.json

# Import previously exported workflow
cco orchestra import workflow.json

# Knowledge operations
cco knowledge search "query"
cco knowledge store "text" --type decision --agent architect
cco knowledge stats

# Credential operations
cco credentials store <key> <value>
cco credentials retrieve <key>
cco credentials list
cco credentials check-rotation
```

## Best Practices

1. **Spawn agents in parallel** -- One message with all Task calls
2. **Let the Architect lead** -- Strategic decisions first
3. **Use Knowledge Manager** -- Enable cross-agent communication
4. **Store decisions persistently** -- Knowledge survives compactions
5. **Security first** -- Always include Security Auditor
6. **Never hardcode credentials** -- Use `cco credentials` CLI
7. **Read files completely** -- No limits or offsets
8. **TDD principle** -- Tests written BEFORE implementation
9. **Document as you build** -- Documentation agents run in parallel
10. **Test everything** -- QA agents ensure quality

## Model Tier Enforcement

The orchestrator enforces correct model tier assignment for every agent spawn. A mandatory lookup table prevents accidentally running Haiku-tier agents on expensive Opus/Sonnet models.

### Model Tier Reference

| Agent Type | Model | Examples |
|-----------|-------|----------|
| Chief Architect | Opus | Strategic decisions, architecture design |
| Managers/Reviewers | Sonnet | Code Review, Security Audit, TDD, DevOps, QA |
| Language Specialists | Haiku | Python, Go, Rust, Swift, Flutter coding |
| Documentation | Haiku | Technical Writer, API Documenter |
| Utilities | Haiku | Git Flow, DX Optimizer, Research |

### Verification

Before spawning any agent, the orchestrator checks:
- [ ] Is the model tier correct per the lookup table?
- [ ] Am I not using Opus for a Haiku-tier task?
- [ ] Am I not using Sonnet for simple coding?

## Performance Characteristics

| Metric | Value |
|--------|-------|
| Agent Spawn | Instant (parallel execution) |
| Speed | 2.8-4.4x faster than sequential |
| Token Reduction | ~32% with Knowledge Manager |
| Coordination Overhead | Minimal |
| Success Rate | High with built-in QA and security |

---

See also:
- [Agent Selection Guide](Agent-Selection-Guide) -- Choosing the right agents
- [Example Workflows](Example-Workflows) -- Real workflow examples
- [TDD Pipeline](TDD-Pipeline) -- TDD methodology guide
- [Delegation Strategy](Delegation-Strategy) -- Delegation patterns and autonomous operations
