# Agent Selection Guide

A practical guide for choosing the right agents from the Claude Orchestra's **117 specialized agents** (1 Opus 4.1 + 35 Sonnet 4.5 + 81 Haiku 4.5). Smart agent selection is key to efficient, high-quality development.

## Quick Selection Process

```
1. Identify project type (web app, mobile, API, ML, etc.)
   |
2. Determine complexity level (simple, moderate, complex, enterprise)
   |
3. Select core agents (always needed)
   |
4. Add specialized agents (based on requirements)
   |
5. Include support agents (QA, security, docs)
   |
6. Spawn all agents in parallel
```

## Core Agents (Always Include)

These agents should be part of almost every project:

| Agent | Model | Why Always Include |
|-------|-------|-------------------|
| **Chief Architect** | Opus 4.1 | Strategic decisions, coordinates agents |
| **TDD Coding Agent** | Sonnet 4.5 | Ensures tests written before implementation |
| **QA Engineer** | Sonnet 4.5 | Integration testing, E2E tests |
| **Security Auditor** | Sonnet 4.5 | Security review, vulnerability scanning |
| **Documentation Lead** | Haiku 4.5 | Technical documentation, keeps docs updated |

**Minimum viable team: 5 agents**

## Selection by Project Type

### Web Application (Full Stack)

**Simple (6-8 agents):**
- Chief Architect, TDD Coding Agent, Frontend Developer, Backend Architect
- Database Architect, QA Engineer, Security Auditor, Documentation Lead

**Production-Ready (12-15 agents):**
Add: DevOps Engineer, Cloud Architect, Monitoring Specialist, Performance Engineer, API Documenter, Credential Manager, Load Testing Specialist

**Enterprise (20+ agents):**
Add: Security Engineer, Compliance Specialist, Network Engineer, Incident Responder, Business Analyst, Technical Writer, Content Marketer

### Mobile Application

**iOS (7-9 agents):**
- Chief Architect, TDD Coding Agent, Swift Specialist, Backend Architect
- API Explorer, QA Engineer, Security Auditor, UI/UX Designer, Documentation Lead

**Cross-Platform Flutter (8-10 agents):**
Replace Swift Specialist with Flutter Specialist and Mobile Developer

**With Backend (12-15 agents):**
Add: Python/Go/Rust Specialist, Database Architect, DevOps Engineer, Monitoring Specialist

### API / Microservices

**Single API (6-8 agents):**
- Chief Architect, TDD Coding Agent, Backend Architect, Python Specialist
- Database Architect, QA Engineer, Security Auditor, API Documenter

**Microservices (15-20 agents):**
Add: Go Specialist, Rust Specialist, Cloud Architect, DevOps Engineer, Monitoring Specialist, API Security Audit, Network Engineer, Database Optimizer

**GraphQL API (add 2 agents):**
GraphQL Architect, GraphQL Performance Optimizer

### Data Pipeline / ETL

**Basic Pipeline (8-10 agents):**
- Chief Architect, TDD Coding Agent, Data Engineer, Python Specialist
- Database Architect, Cloud Architect, QA Engineer, Monitoring Specialist
- Security Auditor, Documentation Lead

**ML Pipeline (add 4-6 agents):**
ML Engineer, MLOps Engineer, Data Scientist, Model Evaluator, AI Engineer

### AI/ML Project

**Model Training (10-12 agents):**
- Chief Architect, TDD Coding Agent, Data Scientist, ML Engineer
- MLOps Engineer, Data Engineer, Python Specialist, Model Evaluator
- QA Engineer, Security Auditor, Documentation Lead, Technical Writer

**LLM Integration (add 3-5 agents):**
AI Engineer, Prompt Engineer, API Explorer, Backend Architect

### Security Audit / Compliance

**Security Audit (8-10 agents):**
- Chief Architect, Security Auditor, Security Engineer, Penetration Tester
- API Security Audit, Compliance Specialist, Code Reviewer
- QA Engineer, Documentation Lead, Technical Writer

### DevOps / Infrastructure

**CI/CD Pipeline (8-10 agents):**
- Chief Architect, DevOps Engineer, Cloud Architect, Terraform Specialist
- Security Engineer, Monitoring Specialist, QA Engineer, Network Engineer
- Documentation Lead, Deployment Engineer

### MCP Server Development

**Basic MCP Server (8-10 agents):**
- Chief Architect, TDD Coding Agent, MCP Server Architect, MCP Protocol Specialist
- Backend Architect, TypeScript Pro, QA Engineer, Security Auditor
- API Documenter, Documentation Lead

### Research Project

**Literature Review (6-8 agents):**
- Research Coordinator, Academic Researcher, Technical Researcher
- Fact Checker, Research Synthesizer, Report Generator
- Documentation Lead, Technical Writer

## Complexity-Based Selection

| Complexity | Agents | Characteristics |
|-----------|--------|-----------------|
| **Simple** | 5-8 | Single stack, clear requirements, days timeline |
| **Moderate** | 10-15 | 2-3 technologies, some ambiguity, weeks timeline |
| **Complex** | 15-25 | Multiple technologies, evolving requirements, months |
| **Enterprise** | 25+ | Enterprise-scale, compliance, long-term |

## Decision Trees

### Web Application
```
Is it a web application?
+-- Yes: Frontend + Backend needed?
|   +-- Yes (Full Stack)
|   |   +-- Simple: 6-8 agents
|   |   +-- Production: Add DevOps, Cloud, Monitoring
|   |   +-- Enterprise: Add Security team, Compliance, Business
|   +-- No (API only)
|       +-- Single API: 6-8 agents
|       +-- Microservices: 15-20 agents
+-- No: See other project types
```

### Mobile Application
```
Is it a mobile application?
+-- Yes: Platform?
|   +-- iOS: Swift Specialist + core team (7-9 agents)
|   +-- Cross-platform: Flutter Specialist + core team (8-10 agents)
|   +-- Multiple platforms: Per-platform specialists (12-15 agents)
+-- Backend needed?
    +-- Yes: Add Backend team (4-6 more agents)
    +-- No: Continue with mobile-only
```

### Data/ML
```
Is it a data or ML project?
+-- Data Pipeline
|   +-- Basic ETL: 8-10 agents
|   +-- Real-time: Add streaming specialists (3-4)
|   +-- ML Pipeline: Add ML team (4-6)
+-- ML Model Development
|   +-- Training: 10-12 agents
|   +-- LLM Integration: Add AI team (3-5)
|   +-- Production: Add DevOps/Ops team (5-7)
+-- Data Analysis: Research team (6-8 agents)
```

## Common Agent Combinations

### Combo 1: "Basic Web App" (8 agents)
```javascript
Task("Chief Architect", "Design app", "backend-architect")
Task("TDD Coding Agent", "Tests first", "fullstack-developer")
Task("Frontend Developer", "React UI", "fullstack-developer")
Task("Backend Architect", "REST API", "backend-architect")
Task("Python Specialist", "FastAPI", "python-pro")
Task("Database Architect", "PostgreSQL schema", "backend-architect")
Task("QA Engineer", "Integration tests", "test-automator")
Task("Security Auditor", "Security review", "security-auditor")
```

### Combo 2: "Mobile + Backend" (12 agents)
```javascript
Task("Chief Architect", "Design system", "backend-architect")
Task("TDD Coding Agent", "Tests first", "fullstack-developer")
Task("Flutter Specialist", "Cross-platform app", "mobile-developer")
Task("Go Specialist", "Backend API", "backend-architect")
Task("Database Architect", "Data model", "backend-architect")
Task("API Explorer", "Third-party APIs", "technical-researcher")
Task("QA Engineer", "Testing", "test-automator")
Task("Security Auditor", "Security", "security-auditor")
Task("DevOps Engineer", "Deployment", "deployment-engineer")
Task("UI/UX Designer", "User experience", "ui-ux-designer")
Task("Documentation Lead", "Documentation", "fullstack-developer")
Task("Credential Manager", "API keys", "fullstack-developer")
```

### Combo 3: "ML Pipeline" (14 agents)
```javascript
Task("Chief Architect", "ML architecture", "backend-architect")
Task("TDD Coding Agent", "Tests", "fullstack-developer")
Task("Data Scientist", "Analysis", "technical-researcher")
Task("ML Engineer", "Model training", "fullstack-developer")
Task("MLOps Engineer", "ML pipeline", "deployment-engineer")
Task("Data Engineer", "Feature engineering", "fullstack-developer")
Task("Python Specialist", "Implementation", "python-pro")
Task("Model Evaluator", "Evaluation", "fullstack-developer")
Task("Cloud Architect", "ML infrastructure", "backend-architect")
Task("Database Architect", "Feature store", "backend-architect")
Task("QA Engineer", "ML testing", "test-automator")
Task("Security Auditor", "Model security", "security-auditor")
Task("Monitoring Specialist", "Model monitoring", "fullstack-developer")
Task("Documentation Lead", "ML docs", "fullstack-developer")
```

## Project Templates

### Template 1: "Startup MVP" (10-12 agents)
Chief Architect, TDD Coding Agent, Frontend Developer, Backend Architect, Python/Go Specialist, Database Architect, DevOps Engineer, QA Engineer, Security Auditor, Documentation Lead, UI/UX Designer (optional), Credential Manager

### Template 2: "Enterprise Feature Addition" (15-20 agents)
All Template 1 agents plus: Code Reviewer, Security Engineer, Compliance Specialist, Performance Engineer, Monitoring Specialist, Technical Writer, Business Analyst, Load Testing Specialist

### Template 3: "Open Source Library" (8-10 agents)
Chief Architect, TDD Coding Agent, Language Specialist, QA Engineer, Code Reviewer, Security Auditor, API Documenter, Technical Writer, Test Automator, Documentation Lead

### Template 4: "Data Science Project" (14-16 agents)
Chief Architect, TDD Coding Agent, Data Scientist, ML Engineer, MLOps Engineer, Data Engineer, Python Specialist, Model Evaluator, Cloud Architect, Database Architect, DevOps Engineer, QA Engineer, Security Auditor, Monitoring Specialist, Documentation Lead, Technical Writer

## Quick Reference Table

| Project Type | Minimum | Optimal | Must-Have Specialists |
|-------------|---------|---------|----------------------|
| Web App (Simple) | 5 | 8 | Frontend, Backend, DB |
| Web App (Production) | 8 | 13 | + DevOps, Cloud, Monitoring |
| Mobile (iOS) | 5 | 9 | Swift, Backend, UI/UX |
| Mobile (Cross-platform) | 5 | 10 | Flutter, Backend, UI/UX |
| API/Microservices | 6 | 12 | Backend, DB, API Docs |
| Data Pipeline | 8 | 12 | Data Engineer, DB, Cloud |
| ML Project | 10 | 16 | Data Scientist, ML Eng, MLOps |
| Integration | 6 | 10 | API Explorer, relevant specialist |
| Security Audit | 8 | 12 | Security team, Compliance |
| DevOps/Infrastructure | 8 | 12 | DevOps, Cloud, Monitoring |
| MCP Server | 8 | 12 | MCP specialists, TypeScript |

## Anti-Patterns to Avoid

### Too Few Agents
Using only 1-2 agents for complex projects. Match agent count to complexity.

### Too Many Agents
Using 20+ agents for simple tasks. A typo fix does not need the full orchestra.

### Wrong Specialists
Using Python Specialist for Go projects. Match the specialist to the language/framework.

### Missing Core Agents
Skipping QA or Security Auditor for production code. Always include core agents.

### Sequential Spawning
Spawning agents one at a time across multiple messages. Spawn ALL agents in ONE message.

### Duplicate Roles
Multiple agents doing the same thing. Clear role separation, one agent per responsibility.

### Missing Architect
Complex project (10+ agents) without Chief Architect coordination.

## Best Practices

1. **Always start with core agents** (Architect, TDD, QA, Security, Docs)
2. **Match team size to complexity** (5-8 simple, 10-15 moderate, 15-25 complex)
3. **Spawn all agents in parallel** (one message)
4. **Include specialists for your tech stack** (Python, Swift, Go, etc.)
5. **Add support agents** (DevOps, Monitoring, UI/UX as needed)
6. **Use Knowledge Manager** for coordination
7. **Document authority levels** (who approves what)
8. **Review and adjust** after each project phase

---

See also:
- [Agent Roster](Agent-Roster) -- Complete listing of all 117 agents
- [Agent Architecture](Agent-Architecture) -- How agents work and model tiers
- [Orchestration Guide](Orchestration-Guide) -- Using the orchestra system
- [Example Workflows](Example-Workflows) -- Real workflow examples
