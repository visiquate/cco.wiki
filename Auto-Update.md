# Auto-Update

## Overview

CCO includes a built-in auto-update system that checks for new versions and notifies you when updates are available. Updates are released regularly using a date-based versioning scheme (YYYY.MM.N format), making it easy to identify when each version was released.

### What Gets Updated

When you update CCO, you receive:
- New features and improvements
- Bug fixes and security patches
- Performance enhancements
- Updated documentation

### Supported Platforms

- macOS (Intel and Apple Silicon)
- Linux (x86_64 and ARM64)
- Windows (x86_64) -- limited support

## Quick Start

### Check for Updates

**Without installing:**
```bash
cco update --check
```

Output:
```
Checking for updates...
Current version: 2025.11.1
Latest version: 2025.11.2
New version available: v2025.11.2
Run 'cco update' to install
```

### Install an Update

**Interactive (prompts for confirmation):**
```bash
cco update
```

**Automatic (no confirmation):**
```bash
cco update --yes
```

## Configuration

### View Current Settings

```bash
cco config show
```

Output:
```
Update Configuration:
  Enabled: true
  Auto-install: false
  Check interval: daily
  Channel: stable
  Last check: 2025-11-17 14:32:15 UTC
  Last update: 2025-11-10 09:22:03 UTC
```

### Enable/Disable Update Checks

```bash
# Enable updates (default)
cco config set updates.enabled true

# Disable updates
cco config set updates.enabled false
```

### Configure Check Frequency

```bash
# Check daily (default)
cco config set updates.check_interval daily

# Check weekly
cco config set updates.check_interval weekly

# Never check automatically (manual only)
cco config set updates.check_interval never
```

### Enable Auto-Install

```bash
# Disable auto-install (default -- prompts before installing)
cco config set updates.auto_install false

# Enable auto-install (installs automatically in background)
cco config set updates.auto_install true
```

### Update Channel

Only the stable channel is supported for automated updates. Beta/prerelease updates are not distributed via auto-update.

```bash
cco config set updates.channel stable
```

## What Happens During an Update

### Update Process

```
1. Check GitHub for latest stable release
2. Compare versions (date-based: YYYY.MM.N)
3. Download platform archive + checksums.txt
4. Verify SHA256 checksum from checksums.txt
5. Extract archive
6. Backup current version
7. Install new version
8. Restart services (if needed)
```

> Note: If GitHub API rate limits are hit during metadata fetch, you can provide a `GITHUB_TOKEN` in the environment to raise limits. Artifact downloads remain unauthenticated.

### Checksum Verification

Checksums are generated after artifact download to prevent mismatches between the binary and checksum file. This ensures that the checksums always match the downloaded artifacts.

### Time Required

- Check only: 2-5 seconds
- Download: 5-30 seconds (depends on file size and connection)
- Installation: 2-5 seconds
- Total: 10-40 seconds

### Service Continuity

The update process is safe and does not interrupt running services:

1. **Backup created**: Current version is backed up before replacement
2. **Atomic installation**: New binary replaces old one immediately
3. **Verification**: New binary is tested before confirming success
4. **Rollback available**: If verification fails, previous version is restored

### Daemon Auto-Restart (v2026.2.20)

After a successful `cco update`, the daemon automatically detects the new binary and restarts:

1. `cco update` downloads and installs the new binary
2. The daemon detects the version mismatch
3. Daemon gracefully shuts down
4. New daemon process starts with the updated binary
5. User's command continues normally

This eliminates the need to manually restart the daemon after updates.

### After Update

After a successful update:
```
Successfully updated to v2025.11.2
Restart CCO to use the new version.
```

**When using daemon mode:**
The daemon automatically restarts after update, so no manual action is needed.

**When running directly:**
- Stop the current instance (Ctrl+C)
- Start it again: `cco run`

## Configuration File

Settings are stored in `~/.config/cco/config.toml`:

```toml
[updates]
enabled = true               # Enable/disable update checks
auto_install = false         # Auto-install without prompt
check_interval = "daily"     # daily/weekly/never
channel = "stable"           # stable/beta
last_check = "2025-11-17T14:32:15Z"  # ISO timestamp
last_update = "2025-11-10T09:22:03Z" # ISO timestamp
```

### Configuration Path

- **macOS/Linux**: `~/.config/cco/config.toml`
- **Windows**: `%AppData%\cco\config.toml`

The file is created automatically on first use.

## Command Reference

### Update Commands

| Command | Purpose |
|---------|---------|
| `cco update` | Check for and install updates (interactive) |
| `cco update --check` | Check only, do not install |
| `cco update --yes` | Check and install without prompting |
| `cco update --channel beta` | Check/install from beta channel |
| `cco version` | Show current version and check for updates |

### Configuration Commands

| Command | Purpose |
|---------|---------|
| `cco config show` | View all update settings |
| `cco config set updates.enabled true` | Enable update checks |
| `cco config set updates.check_interval daily` | Set check frequency |
| `cco config set updates.auto_install true` | Enable auto-install |
| `cco config set updates.channel stable` | Switch to stable channel |
| `cco config get updates.enabled` | Get specific setting |

### Valid Configuration Values

| Key | Values |
|-----|--------|
| `updates.enabled` | `true`, `false` |
| `updates.auto_install` | `true`, `false` |
| `updates.check_interval` | `daily`, `weekly`, `never` |
| `updates.channel` | `stable`, `beta` |

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | Configuration error |
| 4 | Network error |
| 5 | Update failed |

## Background Update Checks

CCO runs update checks in the background:

- **When**: When you start `cco run` or use any command
- **Frequency**: Based on your `check_interval` setting
- **Non-blocking**: Does not slow down CCO startup
- **Silent**: Does not show output unless a new version is found

When CCO starts and a newer version is found:
```
Starting Claude Code Orchestra 2025.11.1...

New version available: 2025.11.2 (current: 2025.11.1)
   Run 'cco update' to upgrade
```

Disable background checks:
```bash
cco config set updates.enabled false
```

## Version Numbering

CCO uses date-based versioning: **YYYY.MM.N**

- **YYYY**: Year (e.g., 2025)
- **MM**: Month (1-12)
- **N**: Release counter for that month (starts at 1)

Examples:
```
2025.11.1    # First release in November 2025
2025.11.2    # Second release in November 2025
2025.12.1    # First release in December (counter resets)
2026.1.1     # First release in January (counter resets)
```

## Advanced Usage

### Update in Scripts

```bash
#!/bin/bash
set -e

echo "Checking for updates..."
if cco update --check 2>&1 | grep -q "New version available"; then
    echo "Update available, installing..."
    cco update --yes

    if cco daemon status > /dev/null 2>&1; then
        echo "Daemon will auto-restart..."
        # No manual restart needed - daemon auto-restarts after update
    fi

    echo "Update complete"
else
    echo "No updates available"
fi
```

### Scheduled Updates with Cron

```bash
# Edit crontab
crontab -e

# Update every Tuesday at 2 AM UTC
0 2 * * 2 /usr/local/bin/cco update --yes 2>&1 | logger -t cco-update
```

### Monitor Updates Across Fleet

```bash
#!/bin/bash
for server in prod-{1,2,3}; do
    echo "=== $server ==="
    ssh $server 'cco version && cco config get updates.last_check'
    echo
done
```

### Conditional Updates

```bash
#!/bin/bash
WEEKDAY=$(date +%A)

case $WEEKDAY in
    Tuesday)
        echo "Update day, checking..."
        cco update --yes
        ;;
    *)
        echo "Not update day"
        ;;
esac
```

## Common Configuration Recipes

### Setup for Development (Auto-Updates)

```bash
cco config set updates.enabled true
cco config set updates.check_interval daily
cco config set updates.channel stable
cco config show
```

### Setup for Production (Manual Updates)

```bash
cco config set updates.enabled false
cco config set updates.auto_install false
cco config set updates.check_interval never
cco config set updates.channel stable
cco config show
```

### Switch to Beta Channel (Testing)

```bash
cco config set updates.channel beta
cco update --check
cco update --yes
```

### Switch Back to Stable

```bash
cco config set updates.channel stable
cco update --yes
```

## Keeping Multiple Versions

The auto-update system does not keep old versions by default.

### Automatic Backup

If an update fails during installation, the previous version is automatically restored from `~/.local/bin/cco.backup`.

### Manual Revert

Download and install any previous version:

1. Visit https://github.com/visiquate/cco/releases
2. Download the version you want
3. Extract and place in `~/.local/bin/cco`
4. Make it executable: `chmod +x ~/.local/bin/cco`

## Production Recommendations

### For Production Servers

1. **Stable channel only** (default):
   ```bash
   cco config set updates.channel stable
   ```

2. **Manual updates recommended**:
   ```bash
   cco config set updates.check_interval never
   cco config set updates.auto_install false
   ```

3. **Sample crontab entry** (Tuesday 2 AM UTC):
   ```
   0 2 * * 2 /home/user/.local/bin/cco update --yes
   ```

### Update Rollout Strategy

```
Development --> Test --> Staging --> Production
    |           |          |            |
 Update     Run tests   Verify    Schedule
             in staging  features  production
```

1. Update development/local first
2. Test thoroughly
3. Verify in staging environment
4. Schedule production update

## Troubleshooting

### "Update check never completes"

**Symptom**: `cco update` hangs or times out.

**Solutions**:
1. Check internet connection: `ping github.com`
2. Check GitHub status: https://www.githubstatus.com/
3. Try again in a few minutes
4. Use `--check` flag: `cco update --check`
5. Check for proxy issues:
   ```bash
   export HTTPS_PROXY="http://proxy:8080"
   cco update --check
   ```

**Manual workaround**:
```bash
cco config set updates.enabled false
# Download manually from: https://github.com/visiquate/cco/releases
```

### "Permission denied when updating"

**Symptom**: `Failed to install new binary: Permission denied`

**Solutions**:
```bash
# Create directory with correct permissions
mkdir -p ~/.local/bin
chmod 755 ~/.local/bin
chown $(whoami) ~/.local/bin

# Try update again
cco update --yes
```

### "Checksum mismatch error"

**Symptom**: `Checksum verification failed! Update aborted.`

**Cause**: Downloaded binary was corrupted or modified.

**Solutions**:
1. The system already prevents installation -- this is working correctly
2. Try the update again (files will be re-downloaded): `cco update --yes`
3. Check your internet connection for dropped packets
4. Try from a different network

### "New binary verification failed"

**Symptom**: `New binary verification failed, rolling back...`

**Solutions**:
1. Check that your platform is supported: `uname -a`
2. Supported combinations:
   - macOS: arm64 (Apple Silicon) or x86_64 (Intel)
   - Linux: x86_64 or aarch64
   - Windows: x86_64
3. Report the issue with output from `uname -a` and `cco version`

### "Version comparison issues"

**Symptom**: Says newer version is available when you already have it.

**Cause**: Version format parsing error. Versions use YYYY.MM.N format with standard numeric comparison:
```
2025.11.1 < 2025.11.2  (correct)
2025.11.2 < 2025.12.1  (correct)
2025.12.1 < 2026.1.1   (correct)
```

### "Unknown configuration key" error

Valid keys only:
```bash
cco config set updates.enabled true        # valid
cco config set updates.auto_install true   # valid
cco config set update.enabled true         # invalid (typo)
cco config set updates.foo true            # invalid
```

### Recovery from failed update

1. Check status: `cco version` and `cco daemon status`
2. Restore if needed: `cp ~/.local/bin/cco.backup ~/.local/bin/cco`
3. Restart: `cco daemon restart`
4. Investigate: `cco daemon logs | tail -100`

## FAQ

**Q: Is it safe to update while CCO is running?**
A: Safe, but requires restart. The update downloads to a temporary directory, backs up the current version, replaces the binary, and tests it. Restarts are handled automatically in daemon mode.

**Q: What if the update fails halfway?**
A: The previous version is restored automatically. You can safely run `cco update` again.

**Q: Can I schedule updates?**
A: Yes, use cron (Linux/macOS) or Task Scheduler (Windows):
```bash
0 3 * * * /usr/local/bin/cco update --yes
```

**Q: Will updates change my configuration?**
A: No. All your settings in `~/.config/cco/config.toml` are preserved.

**Q: How do I know what changed in a version?**
A: Run `cco update` to see release notes, or visit https://github.com/visiquate/cco/releases

**Q: Can I disable updates completely?**
A: Yes: `cco config set updates.enabled false`

**Q: How often are CCO updates released?**
A: Stable channel releases are typically weekly or bi-weekly. Beta channel releases may happen multiple times per week. Hotfixes are released as emergency updates for critical bugs.

**Q: What time are updates released?**
A: Releases happen on Tuesdays at 2 PM UTC.

**Q: Can updates interrupt my work?**
A: With auto-install disabled (default), updates only happen when you run `cco update`. With auto-install enabled, updates run in the background without interrupting running services.

**Q: Do I need internet for updates?**
A: Yes. Updates require outbound HTTPS (port 443) to GitHub and approximately 50-100 MB bandwidth per update. If behind a proxy, set `HTTPS_PROXY` environment variable.

**Q: What happens to running services during update?**
A: Running services are not interrupted. The daemon continues using the old binary until restarted with `cco daemon restart`. With daemon auto-restart (v2026.2.20+), the daemon automatically restarts after update.

**Q: What is the difference between stable and beta channels?**

| Aspect | Stable | Beta |
|--------|--------|------|
| Release frequency | Weekly or less | Multiple times/week |
| Testing | Fully tested | Minimal testing |
| New features | Settled and proven | Experimental |
| Reliability | Production-ready | May have issues |
| Recommended for | Production | Development/testing |

**Q: Can I have multiple versions installed?**
A: CCO installs to a single location (`~/.local/bin/cco`). Only the latest version is active. You can save older versions with different names if needed.

**Q: How do I downgrade to a previous version?**
A: Download a specific version from https://github.com/visiquate/cco/releases and manually install it to `~/.local/bin/cco`.

**Q: How do I reset to default configuration?**
A: Remove `~/.config/cco/config.toml` -- it will be recreated with defaults on next run.

**Q: Where do I report bugs?**
A: GitHub Issues at https://github.com/visiquate/cco/issues. Include CCO version, system info (`uname -a`), exact command, full error message, and steps to reproduce.

**Q: How do I get command help?**
```bash
cco --help
cco update --help
cco config --help
```

---

See also:
- [Knowledge Manager](Knowledge-Manager)
- [Credential Management](Credential-Management)
- [Hooks User Guide](Hooks-User-Guide)
- [Terminal UI](Terminal-UI)
