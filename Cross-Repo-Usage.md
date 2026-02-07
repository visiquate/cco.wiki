# Cross-Repository Usage

## Overview

Claude Orchestra works from **any directory** on your system. You do not need to be inside the `cc-orchestra` repository to deploy agents. The orchestra configuration lives in one place, but agents operate wherever you invoke them.

## Three-Tier Configuration

### Tier 1: Global CLAUDE.md

**Location:** `~/.claude/CLAUDE.md`

Applied to every Claude Code session. Contains:

- Auto-detection rules for orchestra activation
- Trigger and bypass patterns
- References to the orchestra config location
- Default coordination protocol

### Tier 2: Orchestra Config

**Location:** `langstons/cco` repository

- 117 agent definitions (1 Opus 4.1, 35 Sonnet 4.5, 81 Haiku 4.5)
- Direct Anthropic Claude API integration
- Coordination protocols via Knowledge Manager
- Single source of truth for the orchestra

### Tier 3: Project CLAUDE.md (Optional)

**Location:** `<your-project>/CLAUDE.md`

- Project-specific agent preferences
- Custom trigger patterns
- Technology stack documentation
- Overrides for a specific project only

## How It Works

```
1. User navigates to any project directory
2. User describes task in Claude Code
3. Claude Code reads configuration:
   - Global ~/.claude/CLAUDE.md (orchestra auto-detection rules)
   - Project ./CLAUDE.md (if it exists)
   - Orchestra config from cc-orchestra
4. Auto-detection logic analyzes task complexity
5. If triggered, agents are spawned in parallel
6. Agents coordinate via Knowledge Manager
7. All files are created in the user's project directory
```

## Trigger Patterns

### Activate Orchestra For

**Full-Stack Applications:**
```
"Build a mobile app with Flutter frontend and Go backend"
"Create a full-stack application with authentication"
```

**Multi-Technology Projects:**
```
"Build with Python and Go"
"Create microservices in multiple languages"
```

**Complex Features:**
```
"Build authentication with OAuth2"
"Create an API with Salesforce integration"
```

**DevOps and Deployment:**
```
"Deploy to AWS ECS with auto-scaling"
"Set up Kubernetes cluster"
"Create CI/CD pipeline with GitHub Actions"
```

**Enterprise Integration:**
```
"Integrate with Salesforce API"
"Set up Authentik SAML SSO"
```

### Bypass Orchestra For

**Single-File Changes:**
```
"Fix typo in README.md"
"Update version in package.json"
```

**Simple Queries:**
```
"What does calculateTotal do?"
"Explain this code section"
```

**Basic Operations:**
```
"Run the tests"
"Check git status"
```

## Agent Selection Logic

The orchestra selects agents based on keywords in the request:

| Keyword Category | Examples | Agent(s) Selected |
|------------------|----------|-------------------|
| Technology | "Python", "Flutter", "Go", "Rust", "Swift" | Corresponding language specialist |
| Integration | "Salesforce", "Authentik", "OAuth2" | Integration specialist |
| Infrastructure | "Docker", "Kubernetes", "AWS", "CI/CD" | DevOps Engineer |
| Quality | "tests", "security", "audit" | QA Engineer, Security Auditor |

**Always included** for any complex task:

- Chief Architect (Opus 4.1) -- coordinates everything
- Security Auditor (Sonnet 4.5) -- security is always critical
- QA Engineer (Sonnet 4.5) -- quality is always critical

### Manual Override

Explicitly request agents if needed:

```
"Use the Claude Orchestra to refactor this module"
"Deploy the full orchestra for this task"
```

## Project-Specific Customization

Create a `CLAUDE.md` in your project root to customize agent selection:

```markdown
## Claude Orchestra Configuration

### Agent Preferences
- [x] Python Expert - All backend development
- [x] Authentik API Expert - OAuth2 authentication
- [ ] Salesforce API Expert - Not needed

### Custom Trigger Patterns
**Activate for:**
- "Update any API endpoint"
- "Add new authentication flow"

**Bypass for:**
- "Quick fix to config"
```

## Coordination Protocol

All agents communicate through the Knowledge Manager:

```
1. Architect analyzes task
   -> Stores architecture in Knowledge Manager

2. Coding agents retrieve architecture
   -> Implement features
   -> Store progress in Knowledge Manager

3. Support agents search for completed work
   -> QA tests completed features
   -> Security audits code
   -> Docs documents APIs
   -> DevOps deploys when ready

4. All agents store status
   -> Architect reviews and approves
```

## Performance

| Metric | Value |
|--------|-------|
| Speed improvement | 2.8-4.4x faster than sequential |
| Token reduction | ~32% via shared memory |
| Agent spawn | Instant (parallel execution) |

**Sequential Development:** ~10 hours (design, code, test, review, docs, deploy)

**Orchestra Parallel:** ~4 hours (architect leads, all specialists work in parallel)

## Troubleshooting

**Orchestra not activating:**
- Check global `~/.claude/CLAUDE.md` trigger patterns
- Make requests more specific (e.g., "Build a REST API with FastAPI and JWT auth")
- Override explicitly: "Use the Claude Orchestra for this task"

**Wrong agents selected:**
- Create a project-specific `CLAUDE.md`
- Define which agents are needed
- Add custom bypass patterns

**Files created in wrong location:**
- Ensure you run Claude Code from your project root directory
- Agents inherit the current working directory from the Claude Code session

**Knowledge Manager not working:**
- Verify the CCO daemon is running: `cco daemon status`
- Check knowledge stats: `cco knowledge stats`

## Best Practices

1. **Always run from the project root** -- agents create files relative to your current directory
2. **Write clear task descriptions** -- the richer the description, the better the agent selection
3. **Create a project CLAUDE.md** -- customize per project for focused agent selection
4. **Let the Architect lead** -- describe what you want, not which agents to use
5. **Use Knowledge Manager** -- enables cross-agent communication and context persistence

---

See also: [Architecture](Architecture) | [Distribution](Distribution) | [Version-and-Release](Version-and-Release)
