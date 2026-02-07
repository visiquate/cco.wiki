# Security Audit

This page covers the security audit findings for the CCO system and the access control model for private binary distribution.

## Audit Summary

**Date:** 2025-12-09
**Scope:** Complete security review of OpenCode integration
**Status:** APPROVED for deployment after addressing HIGH severity issue

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 1 |
| Medium | 3 |
| Low | 2 |
| **Total** | **6** |

**Overall assessment:** The system demonstrates strong security fundamentals with defense-in-depth principles. The credential management system using OS keyring integration is particularly well-designed.

**Estimated time to production-ready:** 6-8 hours (addressing critical issues only).

## Security Findings

### HIGH: Bearer Token Exposure in Environment Variables

**Location:** `src/daemon/llm_router/router.rs`

Authentication tokens are exposed via environment variable (`CODER_LLM_TOKEN`) without secure handling. Tokens could be logged, leaked in process listings, or exposed in error messages. The code tries the environment variable first and falls back to the credential store only if that fails.

**OWASP:** A07:2021 -- Identification and Authentication Failures

**Recommendation:**
- Remove environment variable support or add an explicit security warning
- Use OS keyring exclusively (already implemented as fallback)
- If the env var must remain, document security implications clearly

### MEDIUM: Insufficient API Request Validation (SSRF)

**Location:** `src/daemon/llm_router/client.rs`

Missing URL validation before HTTP request construction. A malicious endpoint URL could trigger Server-Side Request Forgery.

**OWASP:** A10:2021 -- Server-Side Request Forgery

**Recommendation:**
- Validate endpoint URLs against an allowlist of known-good domains
- Restrict to HTTPS protocol only (reject HTTP)
- Block private IP ranges (127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- Implement URL parsing and sanitization before requests

### MEDIUM: Credential Leakage in Error Messages

**Location:** `src/daemon/security/credential_detector.rs`

Redacted credentials still logged with partial values (prefix and suffix visible), which could aid brute-force attacks.

**OWASP:** A09:2021 -- Security Logging and Monitoring Failures

**Recommendation:**
- Hash detected credentials with SHA256 instead of redacting
- Store only detection metadata (pattern name, position, length)
- Never log any part of the actual credential value
- Use a constant-length placeholder in logs

### MEDIUM: Rate Limiter Missing Per-IP Tracking

**Location:** `src/daemon/security/rate_limiter.rs`

Rate limiting is applied only by token hash, not by source IP address. A single compromised token could be used from multiple IPs for amplification attacks.

**Recommendation:**
- Implement dual-layer rate limiting (per-token AND per-IP)
- Track source IPs from request headers
- Apply stricter limits for unusual IP patterns
- Add alerting for distributed token usage

### LOW: Token Storage File Permissions Race Condition

**Location:** `src/daemon/security/auth.rs`

File permissions are set after the write operation, creating a brief window where the token file may have default permissions (potentially 0o644).

**Recommendation:** Use atomic writes -- write to a temporary file with 0o600 permissions, then atomically rename to the target location.

### LOW: Missing Certificate Pinning for External APIs

**Location:** `src/daemon/llm_router/client.rs`

No certificate validation or pinning for custom LLM endpoints, leaving connections vulnerable to man-in-the-middle attacks.

**Recommendation:** Use `rustls` TLS backend, enforce HTTPS-only connections, set minimum TLS version to 1.2, and add optional custom CA certificate support.

## Positive Security Practices

### Credential Detection System

The system detects 15+ credential patterns including AWS keys, GitHub tokens, Slack tokens, Stripe keys, Google API keys, SSH keys, JWTs, passwords, and database URLs. Automatic redaction in logs with robust regex-based pattern matching.

### Authentication System

- SHA256 token hashing -- no plaintext tokens stored
- 24-hour token expiration with automatic cleanup
- Token revocation support
- 0o600 file permissions on token storage (owner read/write only)
- Bearer token scheme with proper header validation
- 12+ unit tests covering generation, validation, expiration, revocation

### OS Keyring Integration

- FIPS 140-2 compliant encryption (AES-256-GCM)
- Platform-specific backends: macOS Keychain, Linux Secret Service, Windows DPAPI
- SecretString zeroization prevents memory attacks
- Comprehensive audit logging with timestamps and user context
- Automatic credential rotation tracking

### Input Validation

- 10 MB text size limits prevent memory exhaustion
- 100 KB metadata size limits
- 15 MB request body size limits
- Type-safe metadata parsing with validation

### Rate Limiting

- Token bucket algorithm: 100 requests/minute, 1000 requests/hour per token
- Automatic bucket cleanup for expired entries
- Retry-After header support

### CRUD Classification

- Embedded LLM classifies commands to prevent dangerous operations
- User confirmation required for CREATE/UPDATE/DELETE operations
- 2-second timeout enforcement prevents hangs
- Graceful fallback defaults to CREATE (safest option)

### Network Security

- Localhost-only API binding (no remote access to daemon API)
- Random port assignment prevents conflicts
- Bearer token authentication required for all endpoints

## Security Testing Coverage

### Unit Tests Found

**Authentication module** (`auth.rs`): token generation and validation, expiration handling, revocation, invalid token rejection, hash consistency and uniqueness, file permissions verification, expired token cleanup.

**Rate limiting** (`rate_limiter.rs`): token bucket creation and consumption, minute and hour limit enforcement, multiple token isolation, bucket cleanup, remaining token queries.

**Credential detection** (`credential_detector.rs`): AWS access key detection, API key pattern matching, password detection, JWT token recognition, private key detection, database URL with credentials, GitHub/Slack/Stripe/Google API key detection, multiple credential detection, redaction functionality.

**Input validation** (`validation.rs`): text size validation, request size validation, metadata parsing and validation, invalid field type detection, oversized metadata rejection.

## OWASP Top 10 2021 Compliance

| Category | Status | Notes |
|----------|--------|-------|
| A01: Broken Access Control | PASS | Bearer token + middleware, token expiration |
| A02: Cryptographic Failures | PASS | SHA256 hashing, AES-256-GCM, OS keyring |
| A03: Injection | PASS | Input validation, parameterized requests, no SQL |
| A04: Insecure Design | PASS | Defense in depth, least privilege |
| A05: Security Misconfiguration | PARTIAL | Missing HTTPS enforcement |
| A06: Vulnerable Components | PASS | No known vulnerable dependencies |
| A07: Authentication Failures | PARTIAL | Bearer token in env var risk |
| A08: Software/Data Integrity | PASS | Secure credential storage, audit logging |
| A09: Security Logging Failures | PARTIAL | Credential redaction improvable |
| A10: SSRF | PARTIAL | Missing URL validation |

## Remediation Priorities

### Immediate (Before Deployment)

1. **Bearer token handling** -- Remove env var token support or document security implications; use OS keyring exclusively. Estimated: 2 hours.
2. **SSRF prevention** -- Add URL validation, enforce HTTPS, block private IP ranges. Estimated: 4 hours.

### Short-term (Next Sprint)

3. **Per-IP rate limiting** -- Dual-layer rate limiting with IP tracking and alerting. Estimated: 8 hours.
4. **Credential logging** -- Hash credentials instead of redacting; update audit logging. Estimated: 3 hours.
5. **Certificate pinning** -- Strict TLS validation for known endpoints. Estimated: 4 hours.

### Long-term (Future Enhancement)

6. **Atomic file writes** -- Temp file + rename pattern. Estimated: 2 hours.
7. **Security headers** -- Even for localhost-only API (defense in depth). Estimated: 1 hour.
8. **Mutual TLS** -- For daemon-to-daemon communication. Estimated: 16 hours.

## Deployment Security Checklist

| Item | Status |
|------|--------|
| Use OS keyring for all credentials | Implemented |
| Enable audit logging | Implemented |
| Configure HTTPS-only endpoints | Needs implementation |
| Validate all external URLs | Needs implementation |
| Set 0o600 permissions on sensitive files | Implemented |
| Enable rate limiting | Implemented |
| Configure token expiration (24 hours) | Implemented |
| Restrict network access (localhost-only) | Implemented |
| Remove or document env var token support | Needs action |
| Comprehensive test coverage | Implemented |

## Files Audited

| Category | File | Lines |
|----------|------|-------|
| Authentication | `src/daemon/security/auth.rs` | 505 |
| Authentication config | `src/auth/config.rs` | 166 |
| Credential store | `src/credentials/keyring/store.rs` | 346 |
| Credential detection | `src/daemon/security/credential_detector.rs` | 328 |
| Network client | `src/daemon/llm_router/client.rs` | 371 |
| LLM router | `src/daemon/llm_router/router.rs` | 343 |
| LLM API | `src/daemon/llm_router/api.rs` | 257 |
| Input validation | `src/daemon/security/validation.rs` | 332 |
| Rate limiting | `src/daemon/security/rate_limiter.rs` | 338 |
| Hook middleware | `src/daemon/hooks/mod.rs` | 76 |
| LLM classifier | `src/daemon/hooks/llm/classifier.rs` | 290 |

**Total security-critical code reviewed:** ~3,152 lines.

## Access Control Administration

CCO uses [Authentik](https://goauthentik.io/) for user authentication and access control for private binary distribution.

### Permission Model

```
User
  |
  v
Authentik Group (cco-users or cco-admins)
  |
  v
CCO Access (Download, Updates, Releases)
```

| Group | Permissions | Use Case |
|-------|-------------|----------|
| `cco-users` | Download releases, check updates | Standard users |
| `cco-admins` | All of above + manage releases, view analytics | Administrators |

### Access Decision Flow

1. User requests a download
2. Is authenticated? If no, deny with 401
3. Is in `cco-users` group? If no, deny with 403
4. Grant access (200)

### Managing Users

**Adding a user:**

1. Create user in Authentik admin panel (`Directory > Users > Create`)
2. Add to `cco-users` group
3. Send invitation (email or manual credentials)
4. User runs `cco login` to authenticate
5. Verify access with `cco update --check`

**Modifying access:**

- **Grant access:** Add user to `cco-users` group in Authentik. User must re-login (`cco logout && cco login`) for changes to take effect.
- **Promote to admin:** Add user to `cco-admins` group while keeping them in `cco-users`.
- **Revoke access:** Remove user from `cco-users` group. Optionally revoke all active tokens. User receives 403 on next request.
- **Soft delete (recommended):** Uncheck "Is Active" and remove all groups. User data is preserved but login is disabled.
- **Hard delete:** Permanently remove user and all data from Authentik.

**Emergency revocation:**

- Rotate the client secret in the Authentik OIDC provider (invalidates all tokens), or
- Temporarily disable the OIDC provider entirely

### Managing Groups

**cco-users group:**
```yaml
Name: cco-users
Attributes:
  cco_access: true
  max_downloads_per_day: 100
  allowed_channels: ["stable", "beta"]
```

**cco-admins group:**
```yaml
Name: cco-admins
Parent: cco-users (inherits permissions)
Attributes:
  cco_admin: true
  can_manage_releases: true
  can_view_analytics: true
  can_revoke_tokens: true
```

### Token Policies

| Token Type | Default | Maximum |
|------------|---------|---------|
| Access token | 1 hour | 4 hours |
| Refresh token | 30 days | 90 days |
| Device code | 10 minutes | 15 minutes |

Token rotation can be triggered manually (rotate client secret in Authentik provider settings) or automatically via a scheduled script that revokes tokens older than 30 days.

### API Endpoints

| Endpoint | Method | Auth Required |
|----------|--------|---------------|
| `/auth/device/code` | POST | No |
| `/auth/device/token` | POST | No |
| `/auth/token/refresh` | POST | No |
| `/releases/latest` | GET | Yes |
| `/releases/{version}` | GET | Yes |
| `/download/{version}/{platform}` | GET | Yes |
| `/health` | GET | No |

### Audit Logging

Three log streams are maintained:

| Log Type | Source | Example |
|----------|--------|---------|
| Authentication | Authentik events | Login success/failure, token refresh |
| Downloads | cco-api logs | User, version, platform, IP |
| Access denied | cco-api logs | 401/403 responses with reason |

**Log retention:** Authentication events: 365 days. Other events: 180 days. API logs are rotated daily and compressed, keeping 90 days of history.

**Exporting logs:**

```bash
# Export authentication logs (last 30 days)
curl -H "Authorization: Bearer ${ADMIN_TOKEN}" \
  "https://auth.visiquate.com/api/v3/events/events/?action=login&ordering=-created&page_size=1000" \
  > auth-logs-$(date +%Y%m).json

# Export download logs
sqlite3 /home/cco-api/cco-api/data/cco.db \
  "SELECT * FROM downloads WHERE timestamp > datetime('now', '-30 days')" \
  -csv -header > downloads-$(date +%Y%m).csv
```

### Security Operations

**Weekly tasks:**
- Review failed login attempts
- Review 403 errors
- Check for unusual download patterns
- Verify SSL certificate validity

**Monthly tasks:**
- Rotate logs
- Review user access and remove inactive users
- Update dependencies
- Test backup restoration

**Quarterly tasks:**
- Full security audit
- Penetration testing
- Review and update access controls
- Disaster recovery drill

### Incident Response

1. **Immediate:** Revoke all tokens (rotate client secret or disable provider). Stop the cco-api service. Review access logs for the past hour.
2. **Investigation:** Identify compromised users. Check for logins from unusual IPs, excessive downloads, and failed authentication spikes. Export logs for analysis.
3. **Remediation:** Reset affected user passwords. Revoke tokens. Update client secrets. Notify affected users.
4. **Recovery:** Re-enable the API. Verify health endpoints. Monitor for continued attacks.

### Monitoring

**System health checks:**

```bash
# API availability
curl -f https://cco-api.visiquate.com/health

# Authentik availability
curl -f https://auth.visiquate.com/-/health/live/
```

**Alerting rules (example Prometheus):**

- `HighFailedLogins`: rate of failed logins > 10 per 5 minutes
- `APIDown`: cco-api service unreachable for 1 minute
- `UnauthorizedAccess`: rate of 403 responses > 5 per 5 minutes

### Best Practices

- Use principle of least privilege; assign groups, not individual permissions
- Keep access token lifetime short (1 hour)
- Rotate client secrets quarterly
- Enable MFA for all users
- Review access monthly and remove inactive users promptly
- Monitor failed authentication attempts and set up alerts for suspicious activity
- Keep audit logs for at least one year
- Use strong password policies
- Maintain a ready incident response plan

---

See also:
- [Credential Management](Credential-Management) -- securing API keys and tokens with OS keyring
- [Architecture](Architecture) -- system design and agent coordination
- [Configuration](Configuration) -- system configuration reference
- [Troubleshooting](Troubleshooting) -- common issues and diagnostics
