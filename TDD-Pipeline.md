# TDD Pipeline

A comprehensive guide to the Test-Driven Development methodology used by the Claude Orchestra. The core innovation is the dedicated **TDD Coding Agent** that writes failing tests BEFORE any implementation code, ensuring true Red-Green-Refactor cycles.

## Overview

The TDD-aware pipeline ensures that the Claude Orchestra's **117 agents** (1 Opus 4.1 + 35 Sonnet 4.5 + 81 Haiku 4.5) follow proper Test-Driven Development methodology while maintaining high parallelism and efficiency.

**Key Features:**
- Tests written before implementation (Red-Green-Refactor cycle)
- Dedicated TDD Coding Agent (Sonnet 4.5) writes all failing tests
- Chief Architect Leadership (Opus 4.1) with Sonnet 4.5 fallback
- Knowledge Manager coordination for persistent memory across agents
- QA Engineer enhances tests in a review phase

## Pipeline Architecture

```
User Requirements
       |
       v
Chief Architect (Opus 4.1) -- Independent
       |
       v
Store Architecture in Knowledge Manager
       |
       v
Phase 1: TDD & Implementation (Parallel)
  +-- TDD Coding Agent: Write Failing Tests (RED)
  +-- Language Specialists: Implement to Pass Tests (GREEN)
  +-- Refactor while keeping tests green (REFACTOR)
  +-- Credential Manager: Secrets management
       |
       v
Phase 2: Quality & Review
  +-- QA Engineer: Deep analysis, edge cases
  +-- Security Auditor: Vulnerability review
  +-- Documentation Lead: Technical docs
       |
       v
Deployment Ready
```

## The Red-Green-Refactor Cycle

```
1. Write Failing Test (RED)
       |
       v
2. Write Code to Pass (GREEN)
       |
       v
3. Refactor Code (REFACTOR)
       |
       v
   (repeat)
```

This is the fundamental cycle that all TDD work follows. The TDD Coding Agent owns Step 1, coding specialists own Steps 2-3, and QA Engineer reviews the entire cycle.

## Phase Execution Strategy

### Phase 0: Architecture (Independent)

The Chief Architect analyzes requirements and designs the system architecture before any coding begins.

```javascript
Task("Chief Architect",
  `Analyze requirements and design system architecture:
   - Define component boundaries
   - Specify API contracts
   - Establish data models
   - Document architectural decisions
   Store all decisions in Knowledge Manager.`,
  "backend-architect", "opus")
```

**Output stored in Knowledge Manager:**
- System architecture decisions
- Component breakdown
- API contracts
- Database schema
- Security requirements
- Testing requirements

### Phase 1: TDD and Implementation

All Phase 1 agents are spawned in a single message and work in parallel.

**TDD Coding Agent (Sonnet 4.5) -- Writes Tests FIRST:**

```javascript
Task("TDD Coding Agent",
  `Write comprehensive failing tests based on architecture:
   - Unit tests for all components
   - Test fixtures and mocks
   - Integration test skeletons
   - Minimum 90% coverage requirement
   Store tests in Knowledge Manager.`,
  "fullstack-developer", "sonnet-4.5")
```

**Language Specialists (Haiku 4.5) -- Implement to Pass Tests:**

```javascript
Task("Python Expert",
  "Retrieve tests from Knowledge Manager and implement code to pass them.",
  "python-pro", "haiku")

Task("Go Expert",
  "Retrieve tests from Knowledge Manager and implement code to pass them.",
  "backend-architect", "haiku")

Task("Flutter Expert",
  "Retrieve tests from Knowledge Manager and implement code to pass them.",
  "mobile-developer", "haiku")
```

### Phase 2: Quality and Documentation

After implementation is complete, quality agents review everything.

```javascript
Task("QA Engineer",
  `Review and enhance testing:
   - Analyze TDD test coverage
   - Add edge cases and error scenarios
   - Create integration tests
   - Performance benchmarks
   - Autonomous test fixing if failures detected`,
  "test-automator", "sonnet-4.5")

Task("Security Auditor",
  `Perform security analysis:
   - Vulnerability assessment
   - Threat modeling
   - OWASP compliance
   - Security test cases`,
  "security-auditor", "sonnet-4.5")

Task("Documentation Lead",
  `Create comprehensive documentation:
   - System architecture with reasoning
   - API documentation with code examples
   - Deployment guides
   - Test documentation`,
  "fullstack-developer", "haiku")
```

## Detailed TDD Protocol

### Step 1: TDD Agent Writes Tests (RED Phase)

```bash
# TDD Agent retrieves architecture decisions
cco knowledge search "architect decisions"

# TDD Agent writes comprehensive failing tests
# Example: Python API Tests
```

```python
# tests/test_api.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

class TestAPI:
    def test_health_check(self):
        response = client.get("/health")
        assert response.status_code == 200
        assert response.json()["status"] == "healthy"

    def test_create_user(self):
        user_data = {"email": "test@example.com", "password": "SecurePass123!"}
        response = client.post("/api/users", json=user_data)
        assert response.status_code == 201

    def test_authentication(self):
        login_data = {"email": "test@example.com", "password": "SecurePass123!"}
        response = client.post("/api/auth/login", json=login_data)
        assert response.status_code == 200
        assert "access_token" in response.json()

    def test_invalid_authentication(self):
        response = client.post("/api/auth/login", json={"email": "test@example.com", "password": "Wrong"})
        assert response.status_code == 401
```

```bash
# Run tests to verify they FAIL
pytest tests/test_api.py -v  # Expected: all RED

# Store test artifacts in Knowledge Manager
cco knowledge store "Tests: tests/test_api.py - 4 failing tests (RED phase)" --type implementation --agent tdd-agent
```

### Step 2: Coding Specialist Implements (GREEN Phase)

```bash
# Python Expert retrieves tests and architecture
cco knowledge search "failing tests python RED"
cco knowledge search "architect decisions"

# Implement minimal code to pass tests
# ... implementation happens ...

# Run tests to verify they PASS
pytest tests/test_api.py -v  # Expected: all GREEN

# Store implementation status
cco knowledge store "Implementation: Python API (GREEN phase) - 4 tests passing, coverage: 92%" \
  --type implementation --agent python-specialist
```

### Step 3: Refactor (REFACTOR Phase)

```bash
# Refactor while keeping tests green
# - Improve code structure
# - Extract methods
# - Remove duplication
# - Optimize performance

# Verify tests still pass after each refactor
pytest tests/test_api.py -v  # Must stay GREEN

cco knowledge store "Status: FeatureX RED-GREEN-REFACTOR cycle finished" \
  --type status --agent python-specialist
```

### QA Engineer Enhances Tests

After the TDD cycle completes, the QA Engineer adds edge cases:

```python
# tests/test_api_edge_cases.py
class TestEdgeCases:
    def test_concurrent_user_creation(self, client):
        """Test race condition in user creation."""
        # ... concurrent test ...

    def test_sql_injection_prevention(self, client):
        """Test SQL injection prevention."""
        malicious_input = "'; DROP TABLE users; --"
        response = client.post("/api/auth/login", json={"email": malicious_input, "password": "test"})
        assert response.status_code in [401, 422]

    def test_jwt_expiration(self, client, freezer):
        """Test JWT token expiration."""
        # ... expiration test ...
```

## Memory Coordination Pattern

### Memory Structure

```yaml
architect/decisions:
  - System architecture
  - Component boundaries
  - Technology choices

tdd/failing-tests/*:
  - Test files by language
  - Coverage targets
  - Test types

tdd/fixtures:
  - Mock data
  - Test database setup
  - Authentication tokens

coder/implementation/*:
  - Implementation status
  - Files created
  - Test results

qa/review:
  - Test enhancements
  - Coverage metrics
  - Recommendations

security/findings:
  - Vulnerabilities
  - OWASP compliance
  - Threat model
```

### Memory Access Patterns

```bash
# Write Pattern (Producer)
cco knowledge store "Feature X implementation complete" --type implementation --agent python-specialist

# Read Pattern (Consumer)
cco knowledge search "feature x implementation"

# List Pattern (Discovery)
cco knowledge list --limit 20
```

## TodoWrite Strategy

Track TDD progress with phased todos:

```javascript
TodoWrite({ todos: [
  // Phase 0: Architecture
  { content: "Design system architecture", status: "in_progress",
    activeForm: "Designing system architecture" },

  // Phase 1: TDD Tests
  { content: "Write failing API tests", status: "pending",
    activeForm: "Writing failing API tests" },
  { content: "Write failing auth tests", status: "pending",
    activeForm: "Writing failing auth tests" },

  // Phase 1: Implementation
  { content: "Implement Python API to pass tests", status: "pending",
    activeForm: "Implementing Python API" },
  { content: "Implement Go microservices to pass tests", status: "pending",
    activeForm: "Implementing Go microservices" },

  // Phase 2: Quality
  { content: "Review tests and add edge cases", status: "pending",
    activeForm: "Reviewing tests and adding edge cases" },
  { content: "Perform security audit", status: "pending",
    activeForm: "Performing security audit" },
  { content: "Write technical documentation", status: "pending",
    activeForm: "Writing technical documentation" },
]})
```

## Benefits of the TDD Approach

**True Test-First Development:**
- Tests define behavior before implementation
- Clear acceptance criteria upfront
- Prevents implementation without tests

**Better Code Quality:**
- Forces modular, testable design
- Catches bugs early
- Enables safe refactoring

**Parallel Efficiency:**
- TDD agent works while architecture is designed
- All implementations can proceed once tests are available
- Quality phase has rich context from tests

**Clear Separation of Concerns:**
- TDD agent focuses solely on test design
- Coding agents focus on passing tests
- QA engineer enhances rather than creates tests

## Success Metrics

| Metric | Target |
|--------|--------|
| Test Coverage | 90% or higher for critical components |
| TDD Compliance | 100% of features have tests first |
| Test Quality | QA approval rate 95% or higher |
| Pipeline Efficiency | Less than 2 hours for full-stack project |
| Defect Rate | Less than 5% post-deployment issues |

## Success Validation

```bash
# Validate TDD compliance
cco knowledge search "failing tests RED phase"
# Should show TDD agent entries with "RED phase" initially

cco knowledge search "implementation GREEN phase"
# Should show coding agent entries with tests passing

# Check test coverage
cco knowledge search "QA review coverage"
# Should show 90%+ coverage

# Verify security
cco knowledge search "security audit vulnerabilities"
# Should show 0 critical vulnerabilities
```

## Critical Success Factors

1. **Tests MUST be written before implementation code** -- enforce through memory dependencies
2. **All tests MUST fail initially (RED phase)** -- TDD agent runs tests to verify failure
3. **Implementation MUST make tests pass (GREEN phase)** -- coding agents run tests after implementation
4. **Refactoring MUST keep tests green** -- tests run after each refactor
5. **QA review MUST enhance, not replace** -- QA adds edge cases; original TDD tests remain the foundation

## Alternative Approaches Considered

| Approach | Pros | Cons | Decision |
|----------|------|------|----------|
| Coders Write Own Tests | Simple | Violates TDD, inconsistent quality | Rejected |
| Sequential TDD Per Agent | Pure TDD per component | Much slower, no parallelism | Rejected |
| Hybrid Critical Tests First | Faster start | Inconsistent methodology | Rejected |
| **Dedicated TDD Agent** | **Best balance of TDD purity and efficiency** | One more agent to coordinate | **Chosen** |

---

See also:
- [Agent Architecture](Agent-Architecture) -- How agents work and model tiers
- [Orchestration Guide](Orchestration-Guide) -- Using the orchestra system
- [Example Workflows](Example-Workflows) -- Real workflow examples
- [Delegation Strategy](Delegation-Strategy) -- Delegation patterns and autonomous operations
