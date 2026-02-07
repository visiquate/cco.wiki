# Development Guide

Comprehensive guide for developers contributing to CCO (Claude Code Orchestra), covering testing practices, implementation guidelines, and deployment procedures.

## Build and Development Commands

```bash
# Build
cargo build                    # Debug build
cargo build --release          # Release build
make install                   # Build release and install to ~/.local/bin

# Test
cargo test --lib              # Run library unit tests
cargo test --test '*'         # Run integration tests
make test                     # Run all tests
cargo test -- --nocapture     # Tests with output visible

# Lint and Format
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all               # Format code
cargo fmt --all -- --check    # Check formatting

# Single test
cargo test test_name          # Run specific test by name
cargo test module::test_name  # Run test in specific module
```

## Test Structure

```
tests/
  sse_parsing_tests.rs              # SSE event parsing tests
  sse_parser_integration_tests.rs   # SSE parser integration
  *_tests.rs                        # Component-specific integration tests

benches/
  *_benchmark.rs                    # Performance benchmarks
```

## Test Categories

### 1. Unit Tests

**Location**: `src/**/*.rs` (inline tests)
**Run**: `cargo test --lib --bins`

Tests individual components in isolation:
- CRUD classifier logic
- Hook execution
- Knowledge Manager operations
- LLM routing decisions

**Coverage Target**: 80% minimum

### 2. Integration Tests

**Location**: `tests/*_integration.rs`
**Run**: `cargo test --test '*' -- --ignored`

Tests component interactions:
- Daemon lifecycle (start, stop, restart)
- CRUD classification with real daemon
- Knowledge persistence across sessions
- Agent loading (117 agents)
- Unix socket communication

**Key Tests**:
- `test_daemon_lifecycle` - Daemon startup/shutdown
- `test_crud_classification_integration` - CRUD classifier accuracy
- `test_knowledge_persistence` - Cross-session knowledge
- `test_117_agents_loaded` - Verify all agents loaded
- `test_unix_socket_communication` - Unix socket connections

### 3. End-to-End Tests

**Location**: `tests/*_e2e.rs`
**Run**: `cargo test --test '*' -- --ignored`

Tests complete user workflows:
- Simple READ operations (no confirmation)
- DELETE operations (with confirmation)
- Multi-step workflows with agents
- Error recovery scenarios
- Concurrent sessions

**Key Tests**:
- `test_e2e_simple_read_task` - List files workflow
- `test_e2e_crud_delete_with_confirmation` - User confirmation flow
- `test_e2e_knowledge_persistence_multi_session` - Multi-session knowledge
- `test_e2e_classification_with_learning` - Classifier learning

### 4. Performance Benchmarks

**Location**: `benches/*_benchmark.rs`
**Run**: `cargo bench`

| Metric | Target | What It Measures |
|--------|--------|------------------|
| Unix socket latency | < 50ms p99 | Socket communication overhead |
| Classifier speed | < 100ms p99 | CRUD classification time |
| Agent spawn time | < 500ms p99 | Agent initialization time |
| Knowledge search | < 100ms p99 | Vector search latency |
| Streaming performance | < 10ms p99 | SSE streaming latency |

## Running Tests

### Quick Test (No Ignored Tests)

```bash
# Run fast unit tests only
cargo test
```

### Full Test Suite (Including Integration)

```bash
# Run all tests including ignored integration tests
cargo test -- --ignored --test-threads=1

# Note: --test-threads=1 prevents daemon port conflicts
```

### Specific Test Files

```bash
# Run integration tests
cargo test --test '*' -- --ignored

# Run E2E tests
cargo test --test '*_e2e' -- --ignored

# Run specific test by name
cargo test test_117_agents_loaded -- --ignored
```

### Performance Benchmarks

```bash
# Run all benchmarks
cargo bench

# Run specific benchmark
cargo bench -- socket_latency

# Save benchmark results
cargo bench -- --save-baseline main
```

### Coverage Report

```bash
# Install coverage tool
cargo install cargo-llvm-cov

# Generate coverage report
cargo llvm-cov --all-features --workspace --html

# Open report in browser
open target/llvm-cov/html/index.html
```

## Test Requirements

### For Integration Tests

Integration tests require:
1. **Daemon running**: Tests start/stop daemon automatically
2. **Clean state**: Each test uses isolated database (`sqlite::memory:`)
3. **No port conflicts**: Tests use random OS-assigned ports

### For E2E Tests

E2E tests require:
1. **CCO binary installed**: `cargo build --release`
2. **Daemon available**: Tests manage daemon lifecycle
3. **Temporary workspace**: Tests create isolated directories

### For Benchmarks

Benchmarks should run on:
1. **Dedicated machine**: No other processes competing
2. **Release mode**: Optimized builds only
3. **Multiple runs**: At least 100 iterations per benchmark

## Writing New Tests

### Integration Test Template

```rust
#[tokio::test]
#[ignore]  // Mark as integration test
async fn test_new_feature() {
    // 1. Setup
    let port = start_test_daemon().await.expect("Failed to start daemon");

    // 2. Execute test
    let client = reqwest::Client::new();
    let response = client.get(format!("http://127.0.0.1:{}/api/endpoint", port))
        .send()
        .await
        .expect("Request failed");

    // 3. Verify
    assert!(response.status().is_success());

    // 4. Cleanup
    stop_test_daemon().await.expect("Failed to stop daemon");
}
```

### E2E Test Template

```rust
#[tokio::test]
#[ignore]
async fn test_user_workflow() {
    // 1. Create test environment
    let workspace = create_test_workspace().expect("Failed to create workspace");

    // 2. Start daemon
    let _ = Command::new("cco")
        .args(&["daemon", "start"])
        .output()
        .expect("Failed to start daemon");

    tokio::time::sleep(Duration::from_secs(2)).await;

    // 3. Execute user action
    let result = Command::new("cco")
        .current_dir(workspace.path())
        .args(&["your", "command", "here"])
        .output()
        .expect("Command failed");

    // 4. Verify outcome
    assert!(result.status.success());

    // 5. Cleanup
    let _ = Command::new("cco")
        .args(&["daemon", "stop"])
        .output();
}
```

### Benchmark Template

```rust
fn bench_new_operation(c: &mut Criterion) {
    c.bench_function("operation_name", |b| {
        b.iter(|| {
            black_box(expensive_operation())
        })
    });

    let mut group = c.benchmark_group("operation_variants");
    for input in test_inputs {
        group.bench_with_input(
            BenchmarkId::from_parameter(input),
            &input,
            |b, i| {
                b.iter(|| expensive_operation(black_box(i)))
            },
        );
    }
    group.finish();
}
```

## Module Integration Guide

When adding new commands to the CCO CLI, follow these steps.

### Step 1: Update Cargo.toml Dependencies

```toml
[dependencies]
chrono = "0.4"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
anyhow = "1.0"
dirs = "5.0"
```

### Step 2: Register Modules in `src/commands/mod.rs`

```rust
pub mod classify;
pub mod credentials;
pub mod knowledge;
pub mod llm_router;
pub mod logs;
pub mod orchestra;
pub mod server;
pub mod shutdown;
pub mod status;
pub mod token_cache;
pub mod tui;

// New modules
pub mod uninstall;
pub mod doctor;

pub use uninstall::*;
pub use doctor::*;
```

### Step 3: Add Commands to `src/main.rs`

Update the `Commands` enum with the new subcommand, then add the corresponding handler function to the main `match` block.

### Step 4: Add Command Handlers

Create handler functions that wire CLI arguments to their respective module implementations:

```rust
async fn handle_doctor(fix: bool, verbose: bool, json: bool) -> Result<()> {
    use cco::commands::doctor;
    let report = doctor::run_all_checks().await?;
    if json {
        println!("{}", serde_json::to_string_pretty(&report)?);
    } else {
        doctor::print_report(&report);
    }
    if fix && report.can_auto_fix {
        doctor::auto_fix().await?;
    }
    Ok(())
}
```

## Implementation Testing Strategy

### Unit Tests

```bash
cargo test --lib commands::doctor
cargo test --lib commands::uninstall
```

### Manual Testing Checklist

1. **Installation Flow**
   - `./scripts/install-system.sh` completes successfully
   - All directories created with correct permissions
   - Databases initialized
   - Service registered and running
   - `cco doctor` passes all checks

2. **Cleanup Operations**
   - `cco cleanup --list-backups` shows backups
   - `cco cleanup --cache --dry-run` previews without deleting
   - `cco cleanup --cache` removes cache
   - `cco cleanup --data --backup` backs up before removal
   - `cco cleanup --restore <DATE>` restores data

3. **Doctor Command**
   - `cco doctor` detects issues
   - `cco doctor --fix` auto-corrects problems
   - `cco doctor --json` outputs valid JSON

## Deployment Checklist

### Pre-Release

- All unit tests pass
- Integration tests pass
- Manual testing completed
- Code review completed
- Documentation updated
- CHANGELOG updated

### Release Steps

1. **Build Release Binary**
   ```bash
   cargo build --release
   ```

2. **Create Release Tag**
   ```bash
   git tag -a v2025.02.05 -m "Release version 2025.02.05"
   git push origin v2025.02.05
   ```

3. **Upload to Releases**
   - Create GitHub release
   - Upload binary artifacts
   - Generate release notes

4. **Publish to crates.io**
   ```bash
   cargo publish
   ```

### Post-Release

- Monitor for installation issues
- Track support requests
- Document common issues
- Plan next release

## Core Implementation Files

| File | Purpose |
|------|---------|
| `src/commands/uninstall.rs` | Uninstall, cleanup, backup/restore logic |
| `src/commands/doctor.rs` | Health checks and diagnostics |
| `src/install.rs` | Binary installation to `~/.local/bin` |
| `src/main.rs` | Command-line argument parsing and routing |

## CI/CD Integration

### GitHub Actions Workflow

**File**: `.github/workflows/test.yml`

**Jobs**:
1. **unit-tests**: Fast unit tests on Ubuntu + macOS
2. **integration-tests**: Daemon-based integration tests
3. **benchmarks**: Performance regression checks
4. **coverage**: Code coverage with 80% threshold

**Triggers**:
- Push to `main`, `develop`, `feat/*` branches
- Pull requests to `main`, `develop`

## Debugging Tests

### Enable Verbose Logging

```bash
# Run tests with debug logging
RUST_LOG=debug cargo test -- --nocapture

# Run specific test with logging
RUST_LOG=debug cargo test test_name -- --nocapture --ignored
```

### Profile Performance Issues

```bash
# Install flamegraph
cargo install flamegraph

# Profile benchmark
cargo flamegraph --bench socket_performance
```

## Troubleshooting

**Permission Denied on Installation**
```bash
mkdir -p ~/.local/bin
chmod 755 ~/.local/bin
./scripts/install-system.sh
```

**Service Won't Register**
```bash
cco doctor --verbose
cco doctor --fix
```

**Database Corruption**
```bash
cco cleanup --list-backups
cco cleanup --restore <DATE>
```

**Debug Mode**
```bash
RUST_LOG=debug cco doctor --verbose
```

## References

- [Rust Book - Testing](https://doc.rust-lang.org/book/ch11-00-testing.html)
- [Criterion.rs Guide](https://bheisler.github.io/criterion.rs/book/)
- [cargo-llvm-cov Documentation](https://github.com/taiki-e/cargo-llvm-cov)
- [Testing Best Practices](https://matklad.github.io/2021/05/31/how-to-test.html)
- [Clap CLI Parsing](https://docs.rs/clap/latest/clap/)
- [Tokio Async Runtime](https://tokio.rs/)

---

See also:
- [Home](Home)
- [Installation](Installation)
- [Commands Reference](Commands-Reference)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
