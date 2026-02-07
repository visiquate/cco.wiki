# Credential Management

## Overview

CCO provides a comprehensive credential management system built in Rust, accessed via the `cco credentials` CLI. It uses OS-native keyring integration (macOS Keychain, Linux Secret Service, Windows DPAPI) with AES-256-GCM encryption, secure memory management, comprehensive audit logging, rate limiting, and automatic rotation tracking.

This guide covers credential storage, retrieval, migration from the legacy system, and security features.

## Quick Start

```bash
# Store a credential
cco credentials store api_key "sk-1234567890"

# Retrieve a credential
cco credentials retrieve api_key

# List all credentials
cco credentials list

# Check which credentials need rotation
cco credentials check-rotation

# Delete a credential
cco credentials delete old_token
```

## Authentication

CCO uses secure OIDC device flow authentication to protect binary downloads and ensure only authorized users can access releases.

### Login

```bash
# Login to CCO
cco login
```

When you run `cco login`, the CLI initiates a secure device flow:

```
$ cco login
Initiating CCO login...

Please visit: https://auth.visiquate.com/device
And enter code: ABCD-EFGH

Waiting for authentication...
```

1. **Open the URL** in your web browser: `https://auth.visiquate.com/device`
2. **Enter the code** shown in your terminal (case-insensitive, expires in 10 minutes)
3. **Login to Authentik** with your username, password, and MFA if enabled
4. **Authorize CCO** by reviewing and approving the requested permissions

### Token Management

Authentication tokens are stored securely at:

- **macOS/Linux**: `~/.config/cco/tokens.json`
- **Windows**: `%APPDATA%\cco\tokens.json`

Token lifecycle:

| Token | Duration | Notes |
|-------|----------|-------|
| Access token | 1 hour | Auto-refreshes transparently |
| Refresh token | 30 days | Used to obtain new access tokens |

CCO automatically refreshes your access token when it has expired, will expire within 5 minutes, or when an API request receives a 401 response.

### Logout

```bash
# Normal logout
cco logout

# Manual cleanup if logout fails
rm -f ~/.config/cco/tokens.json
```

Logout when: you are done using CCO, you are on a shared machine, you want to switch accounts, or you suspect token compromise.

### CI/CD Authentication

For automated environments, use a token override:

```bash
export CCO_ACCESS_TOKEN="eyJhbGc..."
cco update
```

## Credential Storage

### Storing Credentials

```bash
# Basic storage
cco credentials store api_key "sk-1234567890"

# With full metadata
cco credentials store api_key "sk-1234567890" \
  --credential-type api-token \
  --service github \
  --description "GitHub personal access token for CI/CD"
```

**Credential Types:**
- `api-token` -- API keys, tokens, bearer tokens
- `database` -- Database passwords, connection strings
- `generic` -- Any other credential

### Retrieving Credentials

```bash
cco credentials retrieve db_password
# Returns: <actual_password_value>
```

### Listing Credentials

```bash
cco credentials list
# Returns:
# - api_key (api-token, github)
# - db_password (database, production)
# - slack_webhook (api-token, notifications)
```

### Checking Rotation Status

```bash
cco credentials check-rotation
# Returns:
# Credentials due for rotation:
# - db_password (last rotated: 2025-10-28, 31 days ago)
# - legacy_api_key (last rotated: 2025-06-15, 166 days ago)
```

### Deleting Credentials

```bash
cco credentials delete old_token
# Confirm: Credential 'old_token' deleted successfully
```

## Security Features

### OS Keyring Integration

Credentials are stored in platform-native secure storage:

- **macOS**: Keychain (same storage as passwords, SSH keys, certificates)
- **Linux**: Secret Service (systemd-user-secrets or KDE Wallet)
- **Windows**: DPAPI (Data Protection API)

The operating system manages encryption, key derivation, and access control.

### FIPS 140-2 Compliance

AES-256-GCM encryption is used, which is government-certified and:

- Stronger than AES-256-CBC (CBC mode has known vulnerabilities)
- Includes authenticated encryption (prevents tampering)
- Required for many compliance frameworks (HIPAA, PCI-DSS, SOC 2)

### Secure Memory Management

SecretString zeroization automatically clears sensitive data from memory, preventing cold-boot attacks and eliminating password exposure in core dumps.

### Comprehensive Audit Logging

Every credential operation is logged with timestamps and user context:

```json
{
  "timestamp": "2025-11-28T14:32:15Z",
  "operation": "retrieve",
  "key": "db_password",
  "service": "production",
  "user": "deploy_agent",
  "status": "success"
}
```

### Rate Limiting

10 attempts per 60 seconds per credential to prevent brute-force attacks and resource exhaustion.

### Automatic Rotation Tracking

Configure rotation policies per credential with configurable intervals (30, 60, 90 days). The system provides automated reminders for overdue rotations.

## Security Comparison: Old vs New System

| Feature | JavaScript (Deprecated) | Rust (Current) |
|---------|------------------------|----------------|
| **Storage Backend** | File (/tmp) | OS Keyring (Keychain/Secret Service/DPAPI) |
| **Encryption Algorithm** | AES-256-CBC | AES-256-GCM (FIPS 140-2 Compliant) |
| **Key Derivation** | SHA256 | PBKDF2 with configurable iterations |
| **Memory Security** | None | SecretString with zeroization |
| **Audit Logging** | None | Full audit trail with timestamps |
| **Rate Limiting** | None | 10 attempts per 60 seconds |
| **Platform Support** | File only | macOS, Linux, Windows |
| **Rotation Support** | Manual only | Configurable per credential |
| **Temp File Risk** | High | Eliminated |

## Migration from Legacy System

The Claude Orchestra has transitioned from the JavaScript-based file credential manager to the Rust-based `cco credentials` CLI.

### Step 1: Ensure Daemon is Running

```bash
cco daemon start
cco daemon status
```

### Step 2: Migrate Existing Credentials

```bash
# Automatic migration from old /tmp/credentials.json
cco credentials migrate --from /tmp/credentials.json

# Or manual migration
cco credentials store old_key_1 "value1" --description "Migrated from JS system"
cco credentials store old_key_2 "value2" --credential-type api-token --service github
```

### Step 3: Update Agent Scripts

Replace all references to the old system:

**Old** (deprecated):
```bash
npm run credentials retrieve db_password
```

**New** (current):
```bash
cco credentials retrieve db_password
```

### Step 4: Verify Migration

```bash
cco credentials list
cco credentials retrieve any_key
cco credentials check-rotation
```

### Step 5: Clean Up (Optional)

After verifying all credentials work:

1. Delete old `/tmp/credentials.json`
2. Remove npm credentials script from package.json
3. Remove credential-manager.js from src/

## Integration with Agents

### Example Agent Workflow

```bash
# 1. Search knowledge base
ARCHITECTURE=$(cco knowledge search "auth architecture")

# 2. Retrieve credentials
API_TOKEN=$(cco credentials retrieve github_token)

# 3. Do work...

# 4. Store results in knowledge base
cco knowledge store "Implemented JWT auth" --type decision --agent tdd-coding-agent

# 5. If needed, store new credentials
cco credentials store jwt_secret "generated-secret" \
  --credential-type generic \
  --service auth \
  --description "JWT signing key"
```

## Performance Characteristics

| Operation | Time | Notes |
|-----------|------|-------|
| Store credential | ~10ms | Includes OS keyring write |
| Retrieve credential | ~5ms | From system cache |
| List credentials | ~50ms | Indexes all keys |
| Check rotation | ~100ms | Full scan and comparison |
| Rate limit check | <1ms | In-memory tracking |

## Security Best Practices

### Do

- **Logout on shared machines**: `cco logout`
- **Use strong passwords**: 12+ characters, mix of letters, numbers, symbols
- **Enable MFA** if available for an extra security layer
- **Keep CCO updated**: `cco update`
- **Monitor login activity** and report suspicious activity immediately
- **Always use `cco credentials`** -- never hardcode credentials in source code

### Do Not

- **Never share your tokens file** -- it provides full account access
- **Do not commit tokens to git**
- **Do not use the same password elsewhere** -- use a password manager
- **Do not leave sessions active** -- especially on public computers
- **Never use environment variables** for sensitive credentials -- they leak in process listings and logs

## Troubleshooting

### "Not authenticated" Error

```bash
cco login
```

### "Authentication failed" or 401 Error

```bash
# Try logout then login
cco logout
cco login
```

Causes: access token expired (> 1 hour), refresh token expired (> 30 days), token revoked by administrator, or network issues.

### Login Won't Complete

1. Verify you entered the exact code shown (case-insensitive, expires in 10 minutes)
2. Ensure you clicked "Authorize" in browser
3. Check network: `curl https://cco-api.visiquate.com/health`
4. Cancel (Ctrl+C) and try `cco login` again

### Daemon Not Running

```bash
# Error: "Daemon not running. Start it with: cco daemon start"
cco daemon start
cco daemon status
```

### Permission Denied on Keyring

```bash
# Linux: Ensure secret-service is running
systemctl --user status secrets-service

# macOS: Ensure Keychain is available
security show-keychain-info
```

### Credential Not Found

```bash
cco credentials list    # Check if key exists
cco credentials store my_key "value"  # Re-store if missing
```

### Rate Limit Exceeded

The limit is 10 attempts per 60 seconds per credential. Wait and retry. For agents, implement exponential backoff.

### Tokens File Corrupted

```bash
rm -f ~/.config/cco/tokens.json
cco login
```

## FAQ

**Q: What happens to my old /tmp/credentials.json?**
A: Use `cco credentials migrate` to import it into the new system. After verification, you can safely delete the old file.

**Q: Can I still use environment variables?**
A: Not recommended. Environment variables leak in process listings and logs. Use `cco credentials` instead.

**Q: Does this require a running daemon?**
A: Yes, the daemon must be running (`cco daemon start`). It provides the HTTP API for all credential operations.

**Q: What if the daemon crashes?**
A: Credentials are safely stored in OS keyring. Just restart the daemon with `cco daemon start`.

**Q: Can multiple machines share credentials?**
A: Not directly -- each machine has its own OS keyring. For shared credentials, use a secrets management service (AWS Secrets Manager, HashiCorp Vault, etc.).

**Q: How long do tokens last?**
A: Access tokens last 1 hour (auto-refresh), refresh tokens last 30 days.

**Q: Do I need to login every time I use CCO?**
A: No. Once logged in, your session lasts until you logout, the refresh token expires (30 days), or an admin revokes access.

**Q: What data does CCO store locally?**
A: Access token, refresh token, token expiration time, and token type (Bearer). CCO does not store your password, MFA codes, or personal information.

## Command Reference

| Command | Description |
|---------|-------------|
| `cco login` | Login via OIDC device flow |
| `cco logout` | Logout and clear tokens |
| `cco whoami` | Show current user |
| `cco credentials store <key> <value>` | Store a credential |
| `cco credentials retrieve <key>` | Retrieve a credential |
| `cco credentials list` | List all credential keys |
| `cco credentials check-rotation` | Check rotation status |
| `cco credentials delete <key>` | Delete a credential |
| `cco credentials migrate --from <path>` | Migrate from legacy system |

---

See also:
- [Knowledge Manager](Knowledge-Manager)
- [Hooks User Guide](Hooks-User-Guide)
- [Terminal UI](Terminal-UI)
- [Auto-Update](Auto-Update)
