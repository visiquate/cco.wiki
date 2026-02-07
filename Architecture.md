# Architecture

## Executive Summary

Claude Orchestra is a multi-agent development system that transforms sequential software development into parallel execution. Instead of one developer or AI working through tasks one at a time, the Orchestra coordinates **117 specialized agents** organized in a TDD-aware pipeline with three model tiers optimized for cost and capability.

**Key numbers:**

| Metric | Value |
|--------|-------|
| Total agents | 117 |
| Opus 4.1 agents | 1 (Chief Architect) |
| Sonnet 4.5 agents | 35 (managers, reviewers, complex coding) |
| Haiku 4.5 agents | 81 (basic coders, docs, utilities) |
| Speed improvement | 2.8-4.4x vs. sequential |
| Token reduction | ~32% via shared memory |
| Cost savings | 44% vs. all-Sonnet approach |

The system operates from any project directory. Configuration lives in one place (`langstons/cco`), but agents run wherever you invoke them. Auto-detection determines when the full team is needed versus when a simple task should be handled directly.

## High-Level System Architecture

```mermaid
graph TD
    User[User Request] --> CC[Claude Code]
    CC --> Arch[Chief Architect<br/>Opus 4.1<br/>Strategic Leadership]

    Arch --> Intelligent[Intelligent Managers<br/>35 Agents - Sonnet 4.5]
    Arch --> Basic[Basic Specialists<br/>81 Agents - Haiku 4.5]

    Intelligent --> Reviewers[Code Review & Quality]
    Intelligent --> Security[Security & Compliance]
    Intelligent --> Testing[Testing & QA]
    Intelligent --> Architecture[Architecture & Design]
    Intelligent --> Integration[API Integration]

    Basic --> Coders[Language Specialists]
    Basic --> Docs[Documentation]
    Basic --> Utils[Utilities]
    Basic --> Research[Basic Research]

    Arch -.-> KM[Knowledge Manager<br/>LanceDB Vector DB]
    Intelligent -.-> KM
    Basic -.-> KM
```

**Components:**
- **Chief Architect** (1 agent): Strategic leadership using Opus 4.1 -- architecture design, technology selection, agent coordination
- **Intelligent Managers** (35 agents): Complex reasoning using Sonnet 4.5 -- code review, security auditing, testing strategy, API integration
- **Basic Specialists** (81 agents): Simple tasks using Haiku 4.5 -- language-specific coding, documentation, utilities, basic research
- **Knowledge Manager**: Persistent memory with LanceDB vector search for cross-agent coordination

All agents use the direct Anthropic Claude API. No proxy layer or local LLM routing is required.

## Agent Coordination Flow

```mermaid
sequenceDiagram
    participant User
    participant CC as Claude Code
    participant Arch as Chief Architect
    participant KM as Knowledge Manager
    participant TDD as TDD Agent
    participant Code as Coding Agents
    participant QA as QA Engineer
    participant Sec as Security Auditor
    participant Docs as Docs Lead

    User->>CC: Describe requirement
    CC->>Arch: Analyze & design system
    Arch->>KM: Store architecture decisions

    par Phase 1: Implementation
        Arch->>TDD: Write failing tests first
        TDD->>KM: Store test specs
        TDD->>Code: Tests ready
        Code->>KM: Store implementation
    end

    par Phase 2: Quality Assurance
        Code->>QA: Implementation complete
        QA->>KM: Store review findings
        Code->>Sec: Security review needed
        Sec->>KM: Store security findings
        Code->>Docs: Documentation needed
        Docs->>KM: Store documentation
    end

    Arch->>KM: Review all agent outputs
    Arch->>CC: Synthesis complete
    CC->>User: Deliver solution
```

## Model Assignment Strategy

| Model | Count | % of Fleet | Selection Criteria | Examples |
|-------|-------|------------|-------------------|----------|
| **Opus 4.1** | 1 | 0.9% | Strategic leadership, architecture design | Chief Architect |
| **Sonnet 4.5** | 35 | 29.9% | Complex reasoning, code review, security analysis, testing | Code Reviewer, Security Auditor, TDD Agent, Backend Architect, DevOps Engineer |
| **Haiku 4.5** | 81 | 69.2% | Simple coding, documentation, utilities, basic research | Python Specialist, Technical Writer, Git Flow Manager |

**Cost optimization:** 69.2% of agents use the most cost-effective model (Haiku 4.5), achieving 44% cost savings compared to running all agents on Sonnet.

## Agent Categories

### Leadership (Opus 4.1 -- 1 agent)

The Chief Architect:
- Analyzes user requirements
- Designs system architecture
- Makes technology stack decisions
- Coordinates all agents
- Manages compaction lifecycle
- Has final approval authority over all agent work

### Intelligent Managers (Sonnet 4.5 -- 35 agents)

| Category | Examples |
|----------|----------|
| Code Review & Quality | Code Reviewer, Architect Review, Error Detective |
| Security & Compliance | Security Auditor, API Security Audit, Penetration Tester |
| Testing & QA | TDD Coding Agent, Test Engineer, Test Automator |
| Architecture & Design | Backend Architect, Frontend Architect, Database Architect |
| Performance | Performance Engineer, Performance Profiler |
| Infrastructure | DevOps Engineer, Cloud Architect, Terraform Specialist |
| Data & ML | Data Engineer, Data Scientist |
| API Integration | API Explorer, Salesforce API Expert, Authentik API Expert |

### Basic Specialists (Haiku 4.5 -- 81 agents)

| Category | Examples |
|----------|----------|
| Language Specialists | Python, Swift, Go, Rust, Flutter, and more |
| Documentation | Technical Writer, API Documenter, Changelog Generator |
| Utilities | DX Optimizer, Git Flow Manager, CLI tools |
| Research | Technical Researcher, Search Specialist |

## TDD-Aware Pipeline

The system enforces true Test-Driven Development:

```
1. Chief Architect designs system architecture
   -> Stores decisions in Knowledge Manager

2. TDD Coding Agent writes comprehensive failing tests
   -> RED phase: all tests fail
   -> Stores test specifications in Knowledge Manager

3. Language specialists implement code to pass tests
   -> GREEN phase: minimal code to pass
   -> REFACTOR phase: improve while keeping tests green

4. QA Engineer reviews and enhances testing
   -> Adds edge cases and integration tests
   -> Target: 90%+ coverage

5. Security Auditor reviews implementation
   -> OWASP compliance check
   -> Can block deployment for critical issues

6. Documentation Lead creates technical docs
   -> Architecture reasoning, API reference, deployment guides
```

**Key principle:** Tests are written BEFORE implementation by a dedicated agent, then a separate QA Engineer reviews and enhances them. This separation ensures genuine test-first development.

## Knowledge Manager

The Knowledge Manager provides persistent, searchable memory across conversation compactions using LanceDB with 384-dimensional vector embeddings.

### Features

- **Vector search:** Semantic retrieval of relevant knowledge
- **Per-repository isolation:** Each project gets its own database
- **Compaction resilience:** Zero data loss across conversation resets
- **8 knowledge types:** architecture, decision, implementation, configuration, credential, issue, pattern, general

### Agent Coordination Protocol

**Before work:**
```bash
cco knowledge search "architect decisions"
cco knowledge search "[task keywords]"
```

**During work:**
```bash
cco knowledge store "Edit: auth.py - Implemented JWT" --type edit --agent python-specialist
```

**After work:**
```bash
cco knowledge store "Task complete: Authentication ready" --type completion --agent python-specialist
```

### Compaction Resilience

At 80% context usage, a pre-compaction hook automatically extracts and stores critical knowledge. After compaction, a post-compaction hook restores relevant context via semantic search. All architecture decisions, implementation status, test results, security findings, and credential inventory are preserved.

## Autonomous Operation

The orchestra supports 4-8 hours of autonomous operation:

| Feature | Detail |
|---------|--------|
| Checkpoints | Every 30-60 minutes for progress tracking |
| Heartbeat | Every 10 minutes for agent health monitoring |
| Error recovery | 90%+ errors handled autonomously (3 retry attempts with exponential backoff) |
| Model fallback | Automatic Opus to Sonnet 4.5 at 80% token usage |
| Compaction resilience | Zero data loss via Knowledge Manager hooks |

### Decision Authority Matrix

| Risk Level | Approval | Documentation | Examples |
|------------|----------|---------------|----------|
| Low | None | None | Code formatting, minor updates, test strategies |
| Medium | Architect | Store in Knowledge Manager | API design, database schema, technology choices |
| High | User checkpoint | Full Architecture Decision Record | New external services, breaking API changes, production deploys |

Three consecutive errors escalate to the next authority level.

## Cross-Repository Deployment

```mermaid
graph TB
    subgraph "Global Configuration"
        GlobalCLAUDE[~/.claude/CLAUDE.md<br/>Trigger patterns, agent roster]
        OrchestraRepo[cc-orchestra/<br/>Agent definitions, Knowledge Manager]
    end

    subgraph "Project Directories"
        ProjA[~/git/project-a/]
        ProjB[~/git/project-b/]
    end

    User[User Request] --> CC[Claude Code]
    CC --> Trigger{Complex task?}
    Trigger -->|Yes| GlobalCLAUDE
    GlobalCLAUDE --> OrchestraRepo
    OrchestraRepo -->|Deploy agents| ProjA
    OrchestraRepo -->|Deploy agents| ProjB
    Trigger -->|No| Direct[Direct execution]
```

- **Global config** applies to all sessions
- **Project CLAUDE.md** overrides defaults for a specific project
- **Auto-detection** activates the orchestra for complex tasks and bypasses it for simple ones
- **Knowledge Manager** maintains per-repository context isolation

## Performance Characteristics

### Speed

```
Sequential Development:           ~8 hours
  Design (30 min) -> Tests (45 min) -> Implement (4 hr)
  -> Test (1 hr) -> Security (45 min) -> Docs (1 hr)

Claude Orchestra:                  ~2 hours (2.8-4.4x faster)
  Phase 0: Architecture (10 min)
  Phase 1: TDD + Implementation, parallel (40 min)
  Phase 2: QA + Security + Docs, parallel (40 min)
```

### Scalability

| Project Size | Agents Used | Time |
|--------------|-------------|------|
| Single API endpoint | ~6 | ~20 min |
| REST API with auth | ~8 | ~45 min |
| Full-stack mobile app | ~11 | ~1.5 hr |
| Enterprise integration | All 117 | ~2 hr |

### Token Efficiency

- **32% token reduction** via shared Knowledge Manager context
- Semantic search replaces full-context passing
- Agents do not repeat information already stored

## Security and Credentials

### Credential Manager

- **Encryption:** AES-256-GCM (FIPS 140-2 compliant)
- **Storage:** OS-native keyring (macOS Keychain, Linux Secret Service, Windows DPAPI)
- **Memory:** SecretString with zeroization prevents memory attacks
- **Audit:** All operations logged with timestamps and user context
- **Rate limiting:** 10 attempts per 60 seconds per credential

```bash
cco credentials store <key> <value>
cco credentials retrieve <key>
cco credentials list
cco credentials check-rotation
```

### Security Auditor

The Security Auditor (Sonnet 4.5) reviews all implementations for:
- OWASP Top 10 compliance
- Vulnerability assessment
- Threat modeling
- Security best practices

The Security Auditor has authority to **block deployment** for critical vulnerabilities.

## File Organization

```
cc-orchestra/
  src/
    agents/                    # 117 agent markdown definitions
      chief-architect.md       # Opus 4.1
      python-specialist.md     # Haiku 4.5
      security-auditor.md      # Sonnet 4.5
      ...
    orchestra-conductor.js     # Main orchestration
    knowledge-manager.js       # Knowledge base integration
    lib.rs, router.rs, ...     # Rust application code
  config/
    orchestra-meta.json        # Auto-generated from markdown
  data/
    knowledge/                 # Per-repository LanceDB stores
  build.rs                     # Processes agent markdown at compile time
```

Agent definitions are stored as markdown files with YAML frontmatter in `src/agents/`. The `build.rs` script automatically parses all files and registers agents at compile time.

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Orchestration | Claude Code (Sonnet 4.5) | Task coordination |
| Chief Architect | Claude Opus 4.1 | Strategic decisions |
| Intelligent Agents (35) | Claude Sonnet 4.5 | Complex reasoning, review, security |
| Basic Agents (81) | Claude Haiku 4.5 | Coding, docs, utilities |
| Knowledge Store | LanceDB | Vector database (384-dim embeddings) |
| API | Direct Anthropic API | Cloud-based model access |
| CLI | Rust | Application binary |

## Use Cases

### Simple Feature (6 agents, ~30 min)

**Request:** "Add JWT authentication to a Python API"

- Architect designs auth flow
- TDD Agent writes auth tests
- Python Specialist implements JWT
- Security Auditor reviews for vulnerabilities
- QA Engineer validates test coverage
- Documentation Lead updates API reference

### Complex Multi-Language Project (11+ agents, ~2 hr)

**Request:** "Build a mobile app with Flutter frontend, Go backend, and Python ML service"

- Architect designs three-tier architecture
- Flutter Expert builds mobile interface
- Go Specialist creates REST API
- Python Expert implements ML service
- API Explorer coordinates integration
- DevOps Engineer containerizes and deploys
- QA, Security, and Documentation run in parallel

### Enterprise Integration (all agents, ~2 hr)

**Request:** "Sync customer data from Salesforce to our application"

- Architect designs integration patterns
- Salesforce API Expert implements OAuth and SOQL queries
- Python Specialist creates sync service
- Security Auditor validates credential handling
- Credential Manager secures tokens
- Full QA and documentation coverage

---

See also: [Cross-Repo-Usage](Cross-Repo-Usage) | [Distribution](Distribution) | [Version-and-Release](Version-and-Release) | [macOS-Code-Signing](macOS-Code-Signing)
