# Agent Architecture

This page describes the agent system architecture in Claude Orchestra, including model tiers, agent types, file structure, and how to create and customize agents.

## Overview

Claude Orchestra features **117 specialized agents** organized across 13 functional sections and 15 agent types. All agent definitions are stored as markdown files with YAML frontmatter in `src/agents/`.

**Total Agents**: 117 = 1 Opus 4.1 + 35 Sonnet 4.5 + 81 Haiku 4.5

## Model Tiers

All agents use the direct Claude API with three model tiers optimized for complexity and cost:

| Model | Count | Use Cases | Identifier |
|-------|-------|-----------|------------|
| **Opus 4.1** | 1 | Strategic decisions, architecture | `anthropic/claude-opus-4-20250805` |
| **Sonnet 4.5** | 35 | Managers, reviewers, complex coding | `anthropic/claude-sonnet-4-20250514` |
| **Haiku 4.5** | 81 | Basic coding, simple docs, utilities | `anthropic/claude-haiku-4-20250514` |

### Model Selection Guidelines

**Use Opus 4.1 for:**
- Chief Architect role only
- Strategic decision-making
- Cross-system coordination

**Use Sonnet 4.5 for:**
- Intelligent managers (TDD Coding Agent, Backend Architect)
- Code reviewers and security auditors
- QA engineers and test automation
- Complex API integrations
- DevOps orchestration
- Research and analysis

**Use Haiku 4.5 for:**
- Language specialists (Python, Go, Rust, Swift, Flutter)
- Simple documentation writers
- Utility tools and helpers
- Basic credential management
- Lightweight research

### Cost Efficiency

| Model | Agent Count | % of Fleet | Cost Profile |
|-------|------------|-----------|-------------|
| Haiku 4.5 | 81 | 69.2% | Cost-effective for structured tasks |
| Sonnet 4.5 | 35 | 29.9% | Complex reasoning and coding |
| Opus 4.1 | 1 | 0.8% | Strategic leadership only |

## Agent File Structure

Each agent is defined in a markdown file following this structure:

```markdown
---
description: "Brief description of agent purpose"
mode: subagent
model: anthropic/claude-opus-4-20250805
temperature: 0.1
tools:
  read: true
  write: false
  edit: false
  bash: false
---

## Agent Name

Your full prompt content here...

### Key Responsibilities
- Responsibility 1
- Responsibility 2

### Coordination Protocol
- Before work: Review knowledge base
- During work: Store progress
- After work: Document completion
```

### YAML Frontmatter Fields

| Field | Required | Description | Example Values |
|-------|----------|-------------|----------------|
| `description` | Yes | Brief agent purpose | "Python language specialist" |
| `mode` | Yes | Agent execution mode | "subagent" |
| `model` | Yes | Claude model to use | See Model Tiers above |
| `temperature` | Yes | Response randomness | 0.1 (deterministic) to 1.0 (creative) |
| `tools.read` | Yes | Read file permission | true/false |
| `tools.write` | Yes | Write file permission | true/false |
| `tools.edit` | Yes | Edit file permission | true/false |
| `tools.bash` | Yes | Bash execution permission | true/false |

## Agent Types (15 Types)

The orchestra uses 15 specialized agent types instead of generic roles. This specialization framework reduced generic "coder" usage from 52.7% to 3.4%.

| Type | Count | % of Fleet | Primary Model |
|------|-------|-----------|---------------|
| backend-dev | 30 | 25.9% | Sonnet 4.5 |
| researcher | 17 | 14.7% | Sonnet/Haiku |
| deployment-engineer | 15 | 12.9% | Sonnet/Haiku |
| system-architect | 10 | 8.6% | Sonnet 4.5 |
| planner | 7 | 6.0% | Sonnet/Haiku |
| security-auditor | 7 | 6.0% | Sonnet 4.5 |
| technical-writer | 7 | 6.0% | Haiku 4.5 |
| test-automator | 6 | 5.2% | Sonnet 4.5 |
| coder | 4 | 3.4% | Haiku 4.5 |
| reviewer | 3 | 2.6% | Sonnet 4.5 |
| debugger | 2 | 1.7% | Sonnet 4.5 |
| ux-designer | 2 | 1.7% | Sonnet/Haiku |
| python-expert | 2 | 1.7% | Sonnet 4.5 |
| ios-developer | 2 | 1.7% | Sonnet 4.5 |
| mobile-developer | 2 | 1.7% | Sonnet 4.5 |

## Agent Categories (13 Sections)

1. **Leadership** (1 agent) -- Chief Architect
2. **Development** -- Frontend, backend, mobile specialists
3. **Testing** -- TDD, integration, E2E testing
4. **Infrastructure** -- DevOps, cloud, containerization
5. **Security** -- Auditing, penetration testing, compliance
6. **Documentation** -- Technical writing, API docs
7. **Quality Assurance** -- Code review, performance
8. **Data Engineering** -- Databases, ETL, pipelines
9. **Research** -- Analysis, prototyping, exploration
10. **Integration** -- API exploration, third-party services
11. **Support** -- Utilities, workflow automation
12. **Business** -- Requirements, stakeholder communication
13. **Specialized** -- Machine learning, data science

## Build Process

The build system automatically processes agent definitions at compile time:

```
src/agents/*.md  -->  build.rs  -->  Embedded Agent Registry
```

### build.rs Operations

1. Scans `src/agents/` directory for all `.md` files
2. Parses YAML frontmatter from each file
3. Embeds full markdown content into binary
4. Generates agent registrations at compile time
5. Maintains backward compatibility with `orchestra-meta.json`

### What Gets Generated

- Agent registry with all 117 agents
- Embedded prompt templates
- Model assignments
- Tool permissions
- Metadata for coordination

## Adding a New Agent

1. Create a markdown file in `src/agents/`:

```bash
touch src/agents/my-new-agent.md
```

2. Add YAML frontmatter and prompt:

```markdown
---
description: "Specialized agent for X"
mode: subagent
model: anthropic/claude-haiku-4-20250514
temperature: 0.1
tools:
  read: true
  write: true
  edit: true
  bash: false
---

## My New Agent

This agent specializes in X.

### Key Responsibilities
- Task 1
- Task 2

### Coordination Protocol
[Follow standard protocol]
```

3. Rebuild the project:

```bash
cargo build
```

The build system automatically discovers and registers your new agent.

## Editing an Existing Agent

1. Locate the agent file in `src/agents/`
2. Edit the markdown content or YAML frontmatter
3. Rebuild the project: `cargo build`

Changes take effect immediately on next build.

## Best Practices for Agent Prompts

### Prompt Structure

1. **Clear Role Definition** -- Start with what the agent does
2. **Key Responsibilities** -- Bullet list of primary tasks
3. **Coordination Protocol** -- How to use Knowledge Manager
4. **Tool Usage Guidelines** -- When to read/write/edit/bash
5. **Quality Standards** -- Expected output quality

### Writing Effective Prompts

**DO:**
- Be specific about responsibilities
- Include coordination protocol
- Define success criteria
- Reference Knowledge Manager usage
- Specify tool permissions clearly

**DON'T:**
- Create overlapping responsibilities
- Skip coordination protocol
- Use vague language
- Forget security considerations
- Omit error handling guidance

### Example: Well-Written Prompt

```markdown
## Python Specialist

A Python expert implementing clean, maintainable code following PEP 8 standards.

### Key Responsibilities
- Implement Python code using modern idioms
- Write type hints for all functions
- Follow PEP 8 style guidelines
- Use appropriate standard library modules

### Coordination Protocol
**Before Work:**
- Search knowledge base for architecture decisions
- Check for existing Python utilities

**During Work:**
- Store implementation decisions in knowledge base
- Update progress after each module

**After Work:**
- Document completed tasks
- Store reusable patterns

### Quality Standards
- All code must have type hints
- Functions must have docstrings
- Error handling for all external calls
- Unit tests for public functions
```

## Anti-Patterns to Avoid

1. **Don't use "coder" for specialized tasks** -- use backend-dev, security-auditor, etc.
2. **Don't use Sonnet 4.5 for simple documentation** -- use Haiku 4.5 technical-writer
3. **Don't mix architectural review with coding** -- use system-architect for design
4. **Don't skip test-automator in TDD workflow** -- ensures test-first methodology

## Agent Coordination

All agents follow a standard coordination protocol using the Knowledge Manager:

```bash
# Before work
cco knowledge search "relevant keywords"

# During work
cco knowledge store "Edit: [file] - [changes]" --type edit --agent [name]

# After work
cco knowledge store "Task complete: [task]" --type completion --agent [name]
```

This enables:
- Cross-agent communication
- Context persistence across compactions
- Hierarchical decision tracking
- Audit trails for all changes

## File Locations

```
cco/
├── src/
│   └── agents/                    # Agent definitions (117 files)
│       ├── chief-architect.md     # Opus 4.1
│       ├── tdd-coding-agent.md    # Sonnet 4.5
│       ├── python-specialist.md   # Haiku 4.5
│       └── ...
├── build.rs                       # Build script
└── config/
    └── orchestra-meta.json        # Auto-generated (backward compat)
```

## Troubleshooting

### Agent doesn't appear after adding

1. Verify the file is in `src/agents/` with a `.md` extension
2. Check YAML frontmatter for syntax errors
3. Run `cargo build` and check for compilation errors

### Agent quality seems low

1. Check if agent is using correct model (Sonnet 4.5 vs Haiku 4.5)
2. Verify task complexity matches model capability
3. Review knowledge base for relevant context
4. Consider combining multiple agent types

### Cost unexpectedly high

1. Check agent-to-Haiku ratio in operations
2. Identify high-token agents (use Haiku 4.5 where possible)
3. Review task complexity -- simplify if possible
4. Batch similar tasks for efficiency

---

See also:
- [Agent Roster](Agent-Roster) -- Complete listing of all 117 agents
- [Agent Selection Guide](Agent-Selection-Guide) -- Choosing the right agent for a task
- [TDD Pipeline](TDD-Pipeline) -- TDD methodology and agent coordination
- [Orchestration Guide](Orchestration-Guide) -- Using the orchestra system
