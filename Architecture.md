# Architecture

## Executive Summary

Claude Orchestra is a multi-agent development system that transforms sequential software development into parallel execution. Instead of one developer or AI working through tasks one at a time, the Orchestra coordinates **117 specialized agents** organized in a TDD-aware pipeline with three model tiers optimized for cost and capability.

**Key numbers:**

| Metric | Value |
|--------|-------|
| Total agents | 117 (1 Opus + 35 Sonnet + 81 Haiku) |
| Opus agents | 1 (Chief Architect) |
| Sonnet agents | 35 (managers, reviewers, complex coding) |
| Haiku agents | 81 (basic coders, docs, utilities) |
| Speed improvement | 2.8-4.4x vs. sequential |
| Token reduction | ~32% via shared memory |
| Cost savings | 44% vs. all-Sonnet approach |

The system operates from any project directory. Configuration lives in one place, but agents run wherever you invoke them. Auto-detection determines when the full team is needed versus when a simple task should be handled directly.

**Key innovation:** A dedicated TDD Coding Agent ensures tests are written BEFORE implementation, maintaining true test-driven development practices while achieving 2.8-4.4x speed improvements through parallel execution.

## High-Level System Architecture

```mermaid
graph TD
    User[User Request] --> CC[Claude Code]
    CC --> Arch[Chief Architect<br/>Opus<br/>Strategic Leadership]

    Arch --> Intelligent[Intelligent Managers<br/>35 Agents - Sonnet]
    Arch --> Basic[Basic Specialists<br/>81 Agents - Haiku]

    Intelligent --> Reviewers[Code Review & Quality<br/>Reviewers, Debuggers]
    Intelligent --> Security[Security & Compliance<br/>Auditors, Pen Testers]
    Intelligent --> Testing[Testing & QA<br/>TDD, Test Engineers]
    Intelligent --> ArchDesign[Architecture & Design<br/>Backend, Frontend, Data]
    Intelligent --> Integration[API Integration<br/>Salesforce, Authentik]

    Basic --> Coders[Language Specialists<br/>Python, Swift, Go, Rust, etc.]
    Basic --> Docs[Documentation<br/>Writers, API Docs]
    Basic --> Utils[Utilities<br/>DevOps Tools, Monitoring]
    Basic --> Research[Basic Research<br/>Search, Fact-checking]

    Arch -.-> KM[Knowledge Manager<br/>LanceDB Vector DB<br/>Persistent Memory]
    Intelligent -.-> KM
    Basic -.-> KM
```

**Components:**
- **Chief Architect** (1 agent): Strategic leadership using Opus -- architecture design, technology selection, agent coordination
- **Intelligent Managers** (35 agents): Complex reasoning using Sonnet -- code review, security auditing, testing strategy, API integration
- **Basic Specialists** (81 agents): Simple tasks using Haiku -- language-specific coding, documentation, utilities, basic research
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
    participant Creds as Credential Manager
    participant QA as QA Engineer
    participant Sec as Security Auditor
    participant Docs as Docs Lead

    User->>CC: Describe requirement
    CC->>Arch: Analyze & design system
    Arch->>KM: Store architecture decisions

    par Phase 1: Implementation
        Arch->>TDD: Write failing tests first
        TDD->>KM: Search architect/decisions
        TDD->>TDD: Create comprehensive test suite
        TDD->>KM: Store tdd/failing-tests/*

        TDD->>Code: Tests ready
        Code->>KM: Search tdd/failing-tests/*
        Code->>Code: Implement features
        Code->>Code: Run tests until green
        Code->>KM: Store coder/implementation/*

        Arch->>Creds: Manage secrets
        Creds->>KM: Search all agents' needs
        Creds->>Creds: Encrypt & store credentials
        Creds->>KM: Store credentials/inventory
    end

    par Phase 2: Quality Assurance
        Code->>QA: Implementation complete
        QA->>KM: Search implementation data
        QA->>QA: Add edge cases & integration tests
        QA->>KM: Store qa/review/*

        Code->>Sec: Security review needed
        Sec->>KM: Search implementation data
        Sec->>Sec: Vulnerability scan & OWASP check
        Sec->>KM: Store security/findings/*

        Code->>Docs: Documentation needed
        Docs->>KM: Search architect/decisions
        Docs->>Docs: Generate technical docs
        Docs->>KM: Store docs/*
    end

    Arch->>KM: Review all agent outputs
    Arch->>Arch: Final quality check
    Arch->>CC: Synthesis complete
    CC->>User: Deliver solution
```

**Coordination highlights:**
- All agents query Knowledge Manager before starting work
- Phase 1 runs concurrently (coding agents + credential manager)
- Phase 2 runs concurrently (QA, security, and documentation)
- Architect oversees the entire lifecycle

## Model Assignment Strategy

```mermaid
graph TD
    subgraph "Claude Orchestra - 117 Agents"
        CC[Claude Code<br/>Spawns all agents in parallel]
    end

    CC --> OpusAgent[Chief Architect<br/>1 Agent<br/>Opus]
    CC --> SonnetAgents[Intelligent Managers<br/>35 Agents<br/>Sonnet]
    CC --> HaikuAgents[Basic Specialists<br/>81 Agents<br/>Haiku]

    OpusAgent --> OpusAPI[Claude Opus API<br/>Strategic Leadership<br/>Architecture Design]

    SonnetAgents --> SonnetAPI[Claude Sonnet API<br/>Complex Reasoning<br/>Code Review, Security, Testing]

    HaikuAgents --> HaikuAPI[Claude Haiku API<br/>Simple Tasks<br/>Language Coding, Docs, Utils]
```

| Model | Count | % of Fleet | Selection Criteria | Examples |
|-------|-------|------------|-------------------|----------|
| **Opus** | 1 | 0.9% | Strategic leadership, architecture design | Chief Architect |
| **Sonnet** | 35 | 29.9% | Complex reasoning, code review, security analysis, testing | Code Reviewer, Security Auditor, TDD Agent, Backend Architect, DevOps Engineer |
| **Haiku** | 81 | 69.2% | Simple coding, documentation, utilities, basic research | Python Specialist, Technical Writer, Git Flow Manager |

**Cost optimization:** 69.2% of agents use the most cost-effective model (Haiku), achieving 44% cost savings compared to running all agents on Sonnet.

### Enforcement (v2026.2.20)

The orchestrator now includes a mandatory model tier lookup table in its system prompt. Before spawning any agent, it must verify the correct model tier:

- **Opus**: Only Chief Architect (1 agent)
- **Sonnet**: Managers, reviewers, security, QA, DevOps (35 agents)
- **Haiku**: Language specialists, documentation, utilities (81 agents)

Incorrect model assignment (e.g., running a Python Specialist on Sonnet) is flagged as a violation.

## Agent Categories

### Leadership (Opus -- 1 agent)

The Chief Architect:
- Analyzes user requirements and designs system architecture
- Makes technology stack decisions
- Coordinates all agents
- Manages compaction lifecycle
- Runs requirements discovery and generates specifications
- Has final approval authority over all agent work
- Automatic fallback to Sonnet at 80% token usage

### Intelligent Managers (Sonnet -- 35 agents)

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

### Basic Specialists (Haiku -- 81 agents)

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

```mermaid
graph TB
    subgraph "Knowledge Manager System"
        KM[Knowledge Manager CLI]

        subgraph "Storage Layer"
            Lance[LanceDB Vector DB<br/>384-dim embeddings]
            Files[Flat File Store<br/>JSON entries]
        end

        subgraph "Repository Isolation"
            Repo1[Project A]
            Repo2[Project B]
            Repo3[cc-orchestra]
        end

        subgraph "Agent Integration"
            Pre[Pre-operation:<br/>search & retrieve]
            During[During operation:<br/>store progress]
            Post[Post-operation:<br/>store completion]
        end
    end

    KM --> Lance
    KM --> Files
    Lance --> Repo1
    Lance --> Repo2
    Lance --> Repo3
```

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

At 80% context usage, a pre-compaction hook automatically extracts and stores critical knowledge. After compaction, a post-compaction hook restores relevant context via semantic search. Preserved data includes:

- Architecture decisions and patterns
- Implementation status and progress
- Test results and coverage metrics
- Security findings and recommendations
- Integration configurations (Salesforce, Authentik, APIs)
- Credential inventory (encrypted)
- Agent states (completed, in_progress, blocked)

## Embedded Plugin System

As of v2026.2.20, all plugin files are embedded directly into the CCO binary at compile time:

### What's Embedded

| Category | Count | Purpose |
|----------|-------|---------|
| Agent definitions | 117 | Specialized agent prompts (markdown with YAML frontmatter) |
| Skills | ~10 | User-invocable skills (/autopilot, /autopilot-resume, etc.) |
| Commands | ~10 | CLI commands and hooks |
| **Total** | **137** | All in `cco-plugin/` directory |

### Benefits

- **Single binary distribution** -- No need to ship or manage external plugin directories
- **Works from any directory** -- Skills and agents available regardless of working directory
- **Compile-time validation** -- Build fails if plugin files are malformed
- **No version mismatch** -- Plugin version always matches binary version

### How It Works

1. `cco-plugin/` directory contains all skills, commands, and agent definitions
2. `build.rs` reads and embeds all files at compile time using Rust's `include_str!`
3. At runtime, CCO writes embedded files to a temporary directory when needed
4. Claude Code receives the plugin directory via `--plugin-dir` flag

## Autonomous Operation

The orchestra supports 4-8 hours of autonomous operation with the following capabilities:

```mermaid
graph TD
    Start[User Request] --> Discover[Phase 1: Requirements Discovery<br/>60-80 adaptive questions]

    Discover --> Spec[Phase 2: Specification Generation]

    Spec --> Design[Phase 3: Architecture Design<br/>Chief Architect leads]

    Design --> Checkpoint1{Checkpoint 1<br/>30 min}
    Checkpoint1 -->|Continue| Impl[Phase 4: Implementation<br/>TDD-first approach]
    Checkpoint1 -->|User Review| UserReview1[High-risk decision approval]
    UserReview1 --> Impl

    Impl --> Test[Phase 5: Testing<br/>QA Engineer]

    Test --> Checkpoint2{Checkpoint 2<br/>60 min}
    Checkpoint2 -->|Continue| Audit[Phase 6: Security Audit<br/>OWASP compliance]
    Checkpoint2 -->|User Review| UserReview2[Security findings review]
    UserReview2 --> Audit

    Audit --> Doc[Phase 7: Documentation]

    Doc --> Deploy[Phase 8: Deployment<br/>DevOps Engineer]

    Deploy --> Complete[Delivery]
```

| Feature | Detail |
|---------|--------|
| Checkpoints | Every 30-60 minutes for progress tracking |
| Heartbeat | Every 10 minutes for agent health monitoring |
| Error recovery | 90%+ errors handled autonomously (3 retry attempts with exponential backoff) |
| Model fallback | Automatic Opus to Sonnet at 80% token usage |
| Compaction resilience | Zero data loss via Knowledge Manager hooks |

### Autonomous Error Recovery

| Error Type | Recovery Strategy | Success Rate |
|------------|-------------------|--------------|
| API timeout | Retry 3x with backoff | 95% |
| Rate limit | Switch to fallback model | 98% |
| File not found | Create with defaults | 85% |
| Missing dependency | Install automatically | 90% |
| Test failure | Re-run, then fix | 70% |
| Syntax error | Fix and re-validate | 80% |
| Network error | Retry with timeout | 90% |

Escalation only occurs for: invalid user credentials, unclear requirements, blocked external services, security-critical decisions, and high-risk architecture changes.

### Decision Authority Matrix

```mermaid
graph TD
    Decision[Agent Makes Decision] --> Assess[Assess Risk Level]

    Assess --> Low{Low Risk?}
    Assess --> Medium{Medium Risk?}
    Assess --> High{High Risk?}

    Low -->|Yes| LowExecute[Execute Immediately<br/>No approval needed]

    Medium -->|Yes| ArchitectReview{Architect Approval?}
    ArchitectReview -->|Approved| MediumExecute[Execute & Document in KM]
    ArchitectReview -->|Rejected| MediumRevise[Revise Approach]

    High -->|Yes| UserCheckpoint[User Checkpoint Required]
    UserCheckpoint --> UserReview{User Approval?}
    UserReview -->|Approved| HighExecute[Execute with Full ADR]
    UserReview -->|Rejected| HighRevise[Revise with User Input]
```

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

    KM[Knowledge Manager<br/>Per-repo context]
    ProjA --> KM
    ProjB --> KM
```

- **Global config** (`~/.claude/CLAUDE.md`) applies to all sessions
- **Project CLAUDE.md** overrides defaults for a specific project
- **Auto-detection** activates the orchestra for complex tasks and bypasses it for simple ones
- **Knowledge Manager** maintains per-repository context isolation

### Trigger Patterns

**Activate orchestra for:** full-stack applications, multi-technology projects, complex features (Salesforce/Authentik integration), DevOps tasks, enterprise integrations, production systems.

**Bypass orchestra for:** single-file changes, simple queries, basic operations (run tests, check git status), small additions.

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

The Security Auditor (Sonnet) reviews all implementations for:
- OWASP Top 10 compliance
- Vulnerability assessment
- Threat modeling
- Security best practices

The Security Auditor has authority to **block deployment** for critical vulnerabilities.

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Orchestration | Claude Code (Sonnet) | Task coordination |
| Chief Architect | Claude Opus | Strategic decisions |
| Intelligent Agents (35) | Claude Sonnet | Complex reasoning, review, security |
| Basic Agents (81) | Claude Haiku | Coding, docs, utilities |
| Knowledge Store | LanceDB | Vector database (384-dim embeddings) |
| Embedded Plugins | Rust (build.rs) | 137 files compiled into binary at build time |
| API | Direct Anthropic API | Cloud-based model access |
| CLI | Rust | Application binary |

## File Organization

```
cc-orchestra/
  src/
    agents/                    # 117 agent markdown definitions
      chief-architect.md       # Opus
      python-specialist.md     # Haiku
      security-auditor.md      # Sonnet
      ...
    lib.rs, router.rs, ...     # Rust application code
  cco-plugin/                  # Embedded plugin system (NEW)
    skills/                    # User-invocable skills
    commands/                  # CLI commands and hooks
    agents/                    # Agent spawn configurations
  config/
    orchestra-meta.json        # Auto-generated from markdown
  data/
    knowledge/                 # Per-repository LanceDB stores
  build.rs                     # Embeds agents + plugins at compile time
```

Agent definitions are stored as markdown files with YAML frontmatter in `src/agents/`. The `build.rs` script automatically parses all files and registers agents at compile time.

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

See also:
- [Agent Architecture](Agent-Architecture) -- how agents are defined and customized
- [Agent Roster](Agent-Roster) -- complete list of all 117 agents
- [TDD Pipeline](TDD-Pipeline) -- test-driven development methodology
- [Knowledge Manager](Knowledge-Manager) -- persistent memory system
- [Cross-Repo Usage](Cross-Repo-Usage) -- multi-project deployment
- [Cost Analysis](Cost-Analysis) -- model distribution and cost optimization
