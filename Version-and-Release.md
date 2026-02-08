# Version and Release

## Version Format

CCO uses a sequential versioning system: **`YYYY.MM.N`**

- **YYYY** -- four-digit year
- **MM** -- month (1-12)
- **N** -- sequential release number within the month (NOT the day of month; increments per release, resets to 1 on new month)

### Examples

```
v2025.12.37    December 2025, 37th release
v2025.12.38    December 2025, 38th release (next)
v2026.1.1      January 2026, 1st release (month reset)
```

Note: The third component (N) is a sequential counter, NOT the day of the month. v2026.2.20 means the 20th release in February 2026, not February 20th.

### Build Metadata

The compiled binary includes a git hash for traceability: `YYYY.MM.DD+<git-hash>` (e.g., `2025.11.18+ff0d033`). The 7-character short hash is captured automatically by `build.rs` at compile time. If git is unavailable, "unknown" is used as a fallback.

**Important:** The git hash is not used in version comparisons. Two binaries built from different commits on the same date are considered the same version.

**Reproducible Builds:** CI workflows use `BUILD_DATE` derived from the git commit timestamp rather than the current date, ensuring identical builds from the same commit.

## Building

### Build Requirements

The `build.rs` script requires the `VERSION_DATE` environment variable. Builds fail without it.

```bash
# Build with today's date
VERSION_DATE=$(date +%Y.%-m.%-d) cargo build --release

# Build with a specific date
VERSION_DATE=2025.11.18 cargo build --release

# Verify the version
./target/release/cco version
# Output: CCO 2025.11.18+ff0d033
```

### VERSION_DATE Format

- **Required:** Must be set; the build fails without it
- **Format:** `YYYY.MM.DD` with dots as separators
- **Zero-padding:** Optional (both `2025.1.5` and `2025.01.05` are valid)
- **Invalid:** `2025-11-18` (wrong separator), `2025.11` (missing day)

### Build Failure Examples

```bash
# Missing VERSION_DATE
cargo build --release
# ERROR: VERSION_DATE environment variable is required!

# Wrong format
VERSION_DATE=2025-11-18 cargo build --release
# ERROR: VERSION_DATE format invalid: 2025-11-18
```

## Release Checklist

Follow this checklist for every release. Never skip steps.

### Pre-Release

- [ ] All changes committed and pushed
- [ ] All tests passing: `cargo test --lib && cargo test --test '*'`
- [ ] Code formatted: `cargo fmt --all -- --check`
- [ ] Lints clean: `cargo clippy --all-targets --all-features -- -D warnings`

### Version Calculation

**Never guess the version.** Always use the calculation script:

```bash
# Step 1: Check actual latest release on GitHub
gh release list --limit 1

# Step 2: Calculate next version
NEXT_VERSION=$(./scripts/next-version.sh)
echo "Next version: $NEXT_VERSION"

# Step 3: Verify the calculation
# - Month should match current date
# - Patch should increment by 1 (or reset to 1 if new month)
```

### Creating the Release

```bash
# Use the calculated version ONLY
git tag -a "$NEXT_VERSION" -m "Brief description of changes"
git push origin "$NEXT_VERSION"
```

### Post-Release

- [ ] GitHub Actions workflow triggered: `gh run list --workflow=release.yml`
- [ ] Release builds completed successfully
- [ ] Binary artifacts available on GitHub Releases
- [ ] Version appears in `gh release list`

### Common Mistakes

| Mistake | Why It Is Wrong |
|---------|-----------------|
| Using local git tags (`git tag -l`) | Local tags can be out of sync with GitHub |
| Hardcoding version numbers | Easy to make mistakes, defeats automation |
| Skipping the version calculation script | The script is the authoritative source |

## Complete Release Workflow

```bash
# 1. Ensure on correct branch and up-to-date
git checkout main
git pull origin main

# 2. Calculate next version
NEXT_VERSION=$(./scripts/next-version.sh)
echo "Releasing $NEXT_VERSION"

# 3. Build with release date
RELEASE_DATE=$(date +%Y.%-m.%-d)
VERSION_DATE=$RELEASE_DATE cargo build --release

# 4. Verify version
./target/release/cco version

# 5. Run tests
cargo test --release

# 6. Create and push tag
git tag -a "$NEXT_VERSION" -m "Release $NEXT_VERSION"
git push origin "$NEXT_VERSION"

# 7. GitHub Actions handles the rest:
#    - Builds for all platforms
#    - Signs and notarizes macOS binary
#    - Creates GitHub release with artifacts
#    - Updates Homebrew formula
```

## Daemon Auto-Update

The CCO daemon automatically detects when the CLI binary has a newer version and performs a graceful update.

### How It Works

1. Every `cco` command checks if daemon version < CLI version
2. Versions are compared by date components (year, month, day)
3. If an update is needed, the user sees: `Daemon version older than cco binary, auto-updating...`
4. The daemon stops gracefully, the binary is replaced, and the daemon restarts
5. After `cco update`, the daemon automatically detects the new binary and restarts itself
6. The user's command continues normally

### Version Comparison

Versions are compared component-by-component: year, then month, then day.

```
2025.11.18 > 2025.11.17     (newer day)
2025.12.1  > 2025.11.30     (newer month)
2026.1.1   > 2025.12.31     (newer year)
2025.11.18 = 2025.11.18     (equal, regardless of git hash)
```

The git hash is **not** used in comparisons. `2025.11.18+abc123` equals `2025.11.18+def456`.

## Troubleshooting

**"VERSION_DATE not set":**
```bash
VERSION_DATE=$(date +%Y.%-m.%-d) cargo build --release
```

**"VERSION_DATE format invalid":**
Use dots, not dashes: `2025.11.18` not `2025-11-18`.

**Daemon not auto-updating:**
1. Check daemon status: `cco daemon status`
2. Compare versions: `cco version` vs daemon version
3. Restart manually: `cco daemon restart`

**Version string unexpected:**
Rebuild from scratch: `cargo clean && VERSION_DATE=$(date +%Y.%-m.%-d) cargo build --release`

## Key Files

| File | Purpose |
|------|---------|
| `build.rs` | Build-time version setup; reads `VERSION_DATE`, captures git hash |
| `src/version.rs` | `DateVersion` struct with parsing and `Ord` implementation |
| `src/commands/launcher.rs` | Daemon auto-update logic |
| `scripts/next-version.sh` | Calculates the next release version |

---

See also: [Distribution](Distribution) | [macOS-Code-Signing](macOS-Code-Signing) | [Architecture](Architecture)
