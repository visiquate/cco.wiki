# Example Workflows

This page demonstrates the Claude Orchestra in action with real workflow examples, from simple API tasks to complex full-stack applications and autonomous multi-hour operations.

## Example 1: Simple REST API

```
User: "Add JWT authentication to Python API"

Agents spawned (6 total):
- Chief Architect (Opus 4.1): Design auth flow
- TDD Coding Agent (Sonnet 4.5): Write tests FIRST
- Python Specialist (Haiku 4.5): Implement JWT
- Security Auditor (Sonnet 4.5): Security review
- Test Engineer (Sonnet 4.5): Validate coverage
- Technical Writer (Haiku 4.5): Document endpoints

Result: JWT auth with tests, security audit, and docs
```

## Example 2: Full-Stack Application

```
User: "Build Flutter app with Go backend"

Agents spawned (12 total):
- Chief Architect (Opus 4.1): 2-tier architecture
- TDD Coding Agent (Sonnet 4.5): Comprehensive tests
- Flutter Specialist (Haiku 4.5): Mobile app
- Go Specialist (Haiku 4.5): REST API
- API Explorer (Sonnet 4.5): Integration design
- Database Architect (Sonnet 4.5): Schema design
- Security Auditor (Sonnet 4.5): Security audit
- Test Engineer (Sonnet 4.5): Integration tests
- DevOps Engineer (Sonnet 4.5): Docker/K8s
- Code Reviewer (Sonnet 4.5): Code quality
- Technical Writer (Haiku 4.5): System docs
- API Documenter (Haiku 4.5): API docs

Result: Complete system with tests, deployment, and docs
Time: 2-3 hours vs 8-10 hours sequential
```

## Example 3: Complete Task Management Application

This detailed example demonstrates the full orchestration workflow.

### User Request

```
"Build a task management application with:
- Mobile app (Flutter)
- Backend API (Go)
- ML-powered task prioritization (Python)
- User authentication with JWT
- Real-time notifications
- End-to-end tests
- Complete documentation"
```

### Claude Code Response (Single Message)

```javascript
// ARCHITECT - Strategic Leadership
Task("Chief Architect",
  `Design system architecture for task management app:
   - Mobile app architecture and screens
   - Backend API endpoints and services
   - ML service design and integration
   - Authentication flow
   - Real-time notification system
   Store all decisions in shared memory.`,
  "backend-architect", { model: "opus" })

// CODING AGENTS - Implementation
Task("Flutter Specialist",
  `Build Flutter mobile app with:
   - Login/registration screens
   - Task list with priority indicators (ML-powered)
   - Real-time notifications
   - Offline support
   Coordinate with QA for testing.`,
  "mobile-developer", { model: "sonnet" })

Task("Go Specialist",
  `Build Go REST API with:
   - JWT authentication endpoints
   - Task CRUD operations
   - WebSocket for real-time notifications
   - Integration with Python ML service`,
  "backend-architect", { model: "sonnet" })

Task("Python Specialist",
  `Build Python ML service:
   - Task prioritization model
   - FastAPI endpoint for priority predictions
   - Integration with Go backend`,
  "python-pro", { model: "sonnet" })

// SUPPORT AGENTS - Quality & Documentation
Task("QA Engineer",
  `Create comprehensive test suite:
   - Integration tests for all API endpoints
   - Flutter widget tests
   - End-to-end tests
   - ML service accuracy tests
   Target: 90%+ coverage`,
  "test-automator", { model: "sonnet" })

Task("Security Auditor",
  `Review all code for security:
   - JWT implementation
   - Input validation
   - SQL injection prevention
   - OWASP Top 10 compliance`,
  "security-auditor", { model: "sonnet" })

Task("Documentation Lead",
  `Create comprehensive documentation:
   - README with setup instructions
   - Architecture documentation
   - API documentation
   - Deployment guide`,
  "fullstack-developer", { model: "haiku" })

Task("Credential Manager",
  `Design secure credential storage:
   - JWT signing secret
   - Database connection strings
   - ML service API keys
   Document rotation procedures.`,
  "fullstack-developer", { model: "haiku" })

// TODOS
TodoWrite({ todos: [
  { content: "Design architecture", status: "in_progress", activeForm: "Designing architecture" },
  { content: "Build Go backend API", status: "pending", activeForm: "Building Go backend" },
  { content: "Build Flutter mobile app", status: "pending", activeForm: "Building Flutter app" },
  { content: "Build Python ML service", status: "pending", activeForm: "Building ML service" },
  { content: "Write integration tests", status: "pending", activeForm: "Writing tests" },
  { content: "Security audit", status: "pending", activeForm: "Auditing security" },
  { content: "Create documentation", status: "pending", activeForm: "Creating docs" },
  { content: "Setup credentials", status: "pending", activeForm: "Setting up credentials" }
]})
```

### Expected Output Structure

```
project/
├── backend/                    (Go Specialist)
│   ├── main.go
│   ├── handlers/
│   │   ├── auth.go
│   │   ├── tasks.go
│   │   └── websocket.go
│   ├── models/
│   │   └── task.go
│   └── middleware/
│       └── auth.go
├── mobile/                     (Flutter Specialist)
│   ├── lib/
│   │   ├── main.dart
│   │   ├── screens/
│   │   └── services/
│   └── test/
│       └── widget_test.dart
├── ml-service/                 (Python Specialist)
│   ├── main.py
│   ├── model/
│   │   └── prioritizer.py
│   └── requirements.txt
├── tests/                      (QA Engineer)
│   ├── integration/
│   ├── e2e/
│   └── performance/
├── docs/                       (Documentation Lead)
│   ├── ARCHITECTURE.md
│   ├── API.md
│   └── SETUP.md
└── security/                   (Security Auditor)
    └── SECURITY_AUDIT.md
```

### Agent Coordination Timeline

**Minutes 0-5: Architecture Phase**
- Architect analyzes requirements, designs system
- All agents wait for architecture decisions in shared memory

**Minutes 5-15: Parallel Implementation**
- Flutter Specialist builds mobile UI and screens
- Go Specialist implements backend API and auth
- Python Specialist creates ML service
- Credentials Manager sets up credential system
- Documentation Lead starts documentation based on architecture

**Minutes 15-25: Integration and Testing**
- QA Engineer runs integration tests as features complete
- Security Auditor reviews code for vulnerabilities
- All coding agents fix issues found by QA and Security
- Documentation Lead updates documentation

**Minutes 25-30: Final Review**
- Architect reviews all outputs
- Security Auditor performs final security audit
- QA Engineer runs final test suite
- Documentation Lead finalizes documentation

### Shared Memory Contents

Throughout execution, shared memory accumulates:

```
architect/architecture     - Components, tech stack, API version
go/api-contracts          - All endpoint definitions
flutter/implementation    - Screens, state management, status
python/ml-service         - Model type, endpoint, status
qa/test-results           - Total tests, pass/fail, coverage
security/audit-results    - Vulnerability counts, approval status
```

## Example 4: Autonomous Multi-Hour Operation

The orchestra can operate autonomously for 4-8 hours with minimal user intervention.

### Complete Timeline

```
Hour 1: Discovery & Architecture
├── 00:00-00:30  Discovery interview (60-80 questions)
├── 00:30-00:45  Specification generation
├── 00:45-01:00  Architecture design
└── Checkpoint: architecture_complete

Hour 2-4: Implementation (Parallel)
├── All agents working concurrently
├── 02:00  Checkpoint: component_1_complete
├── 03:00  Checkpoint: component_2_complete
├── 03:30  Compaction occurs
│   ├── Pre-compaction export (automatic)
│   ├── Compaction
│   └── Post-compaction restore (automatic)
└── 04:00  Checkpoint: component_3_complete

Hour 5-6: Testing & Quality
├── QA Engineer: Integration tests
├── Security Auditor: Security scan
├── Autonomous test fixing (3 issues resolved)
├── 05:30  Checkpoint: tests_passing
└── 06:00  Checkpoint: security_audit_complete

Hour 7: Documentation & Deployment Prep
├── Documentation Lead: Final docs
├── DevOps Engineer: Infrastructure setup
├── Credential Manager: Secrets configured
└── 07:00  Checkpoint: deployment_ready

Hour 8: Final Review
├── Architect: Final review
├── Definition of Done verification
├── User notification: Ready for deployment
└── User approval checkpoint: Production deployment

Results:
- Total User Interventions: 1 (final deployment approval)
- Autonomous Decisions: 47 (42 low-risk, 5 medium-risk)
- Errors Recovered: 12 (all autonomous)
- Compactions Handled: 2 (both seamless)
```

### Pre-Flight Discovery

Before autonomous operation begins, the orchestra runs a comprehensive discovery phase:

1. **Initial Assessment** (5 questions) -- project type, complexity, specs, timeline, purpose
2. **Technology Stack** (15-20 questions)
3. **Integration Requirements** (10-15 questions)
4. **Security and Compliance** (10-15 questions)
5. **Quality Requirements** (10 questions)
6. **Deployment and Operations** (10-15 questions)
7. **Definition of Done** (MANDATORY) -- acceptance criteria, out-of-scope items, success metrics

### Autonomous Error Recovery

During autonomous operation, the orchestra handles errors without user intervention:

```
Error: API Integration Timeout
├── Retry 1 (2s delay): Failed
├── Retry 2 (4s delay): Failed
├── Retry 3 (8s delay): Success!
└── Recovery logged automatically
```

### Autonomous Decision Making

The orchestra makes decisions within defined authority boundaries:

| Risk Level | Decision Type | Who Decides |
|-----------|--------------|-------------|
| Low | Code formatting, test strategies | Any agent |
| Medium | Technology choices, API design, DB schema | Architect + specialist |
| High | New services, architecture changes, deployment | User approval required |

### Compaction Resilience

When conversation compaction occurs during long operations:

1. **Pre-compaction**: Knowledge Manager stores all critical state (architecture decisions, implementation progress, credentials, test results)
2. **Post-compaction**: Knowledge Manager restores relevant context via semantic search
3. **Result**: Work continues seamlessly as if no compaction occurred

## Benefits Demonstrated

| Benefit | Detail |
|---------|--------|
| **Speed** | 2.8-4.4x faster than sequential development |
| **Quality** | Built-in security auditing and testing |
| **Completeness** | Documentation generated in parallel |
| **Coordination** | Shared memory ensures consistency |
| **Security** | Credentials managed from the start |
| **Expertise** | Language-specific specialists for each component |

## Lessons Learned

- The Architect's early decisions guide all agents efficiently
- Shared memory prevents duplication and ensures consistency
- QA and Security running in parallel catch issues early
- Documentation agent has full context from shared memory
- Credential management from the start prevents security issues
- All agents working in parallel significantly reduces total time

---

See also:
- [Orchestration Guide](Orchestration-Guide) -- How to use the orchestra system
- [Agent Selection Guide](Agent-Selection-Guide) -- Choosing the right agents
- [TDD Pipeline](TDD-Pipeline) -- TDD methodology guide
- [Delegation Strategy](Delegation-Strategy) -- Delegation patterns and autonomous operations
