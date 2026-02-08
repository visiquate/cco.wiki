# CCO - Claude Code Orchestrator

**CCO** is a multi-agent development system for [Claude Code](https://claude.ai/code) that enhances your workflow with persistent memory, intelligent command classification, cost monitoring, secure credential management, and orchestrated multi-agent collaboration.

## Key Features

- **Multi-Agent Orchestration** -- 117 specialized AI agents organized across 13 functional categories, coordinated by a Chief Architect
- **Intelligent Command Classification** -- Embedded LLM auto-approves safe READ operations, reducing friction by 60-80%
- **Persistent Knowledge Manager** -- Semantic search powered memory that survives conversation compactions with zero data loss
- **Secure Credential Management** -- OS keyring integration with AES-256-GCM encryption, audit logging, and automatic rotation tracking
- **Autopilot Mode** -- Autonomous agent coordination with natural interruption, progress updates, and safety gates
- **Real-Time Cost Monitoring** -- Track API usage, per-agent costs, and session spending across all model tiers
- **Embedded Plugin System** -- All 137 plugin files compiled into a single binary for zero-dependency distribution

## Agent Distribution

| Model | Agent Count | Role |
|-------|-------------|------|
| **Opus** | 1 | Chief Architect -- strategic decisions, architecture design, coordination |
| **Sonnet** | 35 | Intelligent managers, code reviewers, security auditors, QA engineers, complex implementations |
| **Haiku** | 81 | Language specialists, basic coding, simple documentation, lightweight utilities |
| **Total** | **117** | |

## Quick Start

```bash
# Install CCO (requires Rust toolchain)
cargo install --path .

# Or install from a release binary
curl -fsSL https://raw.githubusercontent.com/visiquate/cco/main/scripts/install_from_github.sh | bash

# Launch enhanced Claude Code
cco

# View available agents
cco agent list

# Store a credential
cco credentials store MY_API_KEY "secret-value"

# Search knowledge base
cco knowledge search "authentication"

# View orchestra stats
cco orchestra stats

# Launch autopilot for autonomous development
/autopilot Build a REST API with JWT authentication
```

## Wiki Navigation

| Section | Description |
|---------|-------------|
| [Installation](Installation) | System requirements, installation methods, updating, and uninstalling |
| [Configuration](Configuration) | Configuration file format, options reference, environment variables, and examples |
| [Commands Reference](Commands-Reference) | Complete reference for all CCO commands and subcommands |
| [Features Overview](Features-Overview) | Detailed look at all CCO capabilities and performance benchmarks |
| [Autopilot Mode](Orchestration-Guide#autopilot-mode) | Autonomous multi-agent coordination with natural interruption |
| [Troubleshooting](Troubleshooting) | Solutions for common issues, error messages, and diagnostic commands |

## Architecture Overview

```
+---------------------------------------------------------+
|         Chief Architect (Opus)                      |
|    Strategic Decisions & Coordination                   |
+---------------------------+-----------------------------+
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
     +-------------+  +-------------+  +-------------+
     |   Sonnet    |  |   Haiku     |  |   Haiku     |
     |   4.5       |  |   4.5       |  |   4.5       |
     |  (35 agents)|  |  (81 agents)|  |   (Docs &   |
     |             |  |             |  |  Utilities)  |
     |  Managers   |  |  Basic      |  +-------------+
     |  Reviewers  |  |  Coders     |
     |  Architects |  |  Language   |
     |  Security   |  |  Specialists|
     |  QA/Testing |  +-------------+
     |  DevOps     |
     |  Research   |
     +-------------+

Total: 117 agents (1 Opus + 35 Sonnet + 81 Haiku)
```

## TDD-Aware Pipeline

CCO follows a Test-Driven Development workflow:

1. **Requirements Analysis** -- Chief Architect designs the system (Opus)
2. **Test-First Development** -- TDD Agent writes failing tests first (Sonnet)
3. **Parallel Implementation** -- Language specialists implement features (Haiku)
4. **Quality Assurance** -- Security auditors and test engineers validate (Sonnet)
5. **Documentation** -- Documentation agents update docs in parallel (Haiku)

With **Autopilot Mode**, the entire pipeline runs autonomously with progress updates every 2 minutes and natural interruption support.

---

See also: [Installation](Installation) | [Configuration](Configuration) | [Commands Reference](Commands-Reference) | [Features Overview](Features-Overview) | [Troubleshooting](Troubleshooting)
