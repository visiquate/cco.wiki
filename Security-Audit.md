# Security Audit

This page covers the security audit findings for the CCO system and the access control model for private binary distribution.

## Audit Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 1 |
| Medium | 3 |
| Low | 2 |
| **Total** | **6** |

**Overall assessment:** The system demonstrates strong security fundamentals with defense-in-depth principles. The credential management system using OS keyring integration is particularly well-designed. Approved for deployment after addressing the HIGH severity issue.

**Estimated time to production-ready:** 6-8 hours (addressing critical issues only).

## Security Findings

### HIGH: Bearer Token Exposure in Environment Variables

**Location:** `src/daemon/llm_router/router.rs`

Authentication tokens are exposed via environment variable (`CODER_LLM_TOKEN`) without secure handling. Tokens could be logged, leaked in process listings, or exposed in error messages.

**OWASP:** A07:2021 -- Identification and Authentication Failures

**Recommendation:** Remove environment variable support or add an explicit security warning. Use OS keyring exclusively (already implemented as fallback).

### MEDIUM: Insufficient API Request Validation (SSRF)

**Location:** `src/daemon/llm_router/client.rs`

Missing URL validation before HTTP request construction. A malicious endpoint URL could trigger Server-Side Request Forgery.

**OWASP:** A10:2021 -- Server-Side Request Forgery

**Recommendation:**
- Validate endpoint URLs against an allowlist of known-good domains
- Restrict to HTTPS protocol only
- Block private IP ranges (127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)

### MEDIUM: Credential Leakage in Error Messages

**Location:** `src/daemon/security/credential_detector.rs`

Redacted credentials still logged with partial values (prefix and suffix visible), which could aid brute-force attacks.

**OWASP:** A09:2021 -- Security Logging and Monitoring Failures

**Recommendation:** Hash detected credentials with SHA256 instead of redacting. Store only detection metadata (pattern name, position, length). Never log any part of the actual credential value.

### MEDIUM: Rate Limiter Missing Per-IP Tracking

**Location:** `src/daemon/security/rate_limiter.rs`

Rate limiting is applied only by token hash, not by source IP address. A single compromised token could be used from multiple IPs for amplification attacks.

**Recommendation:** Implement dual-layer rate limiting (per-token AND per-IP). Track source IPs from request headers. Add alerting for distributed token usage patterns.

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

## Access Control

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

### Token Policies

| Token Type | Default | Maximum |
|------------|---------|---------|
| Access token | 1 hour | 4 hours |
| Refresh token | 30 days | 90 days |
| Device code | 10 minutes | 15 minutes |

Token rotation can be triggered manually (rotate client secret in Authentik provider settings) or automatically via a scheduled script that revokes tokens older than 30 days.

### User Management

**Adding a user:**
1. Create user in Authentik admin panel
2. Add to `cco-users` group
3. Send invitation (email or manual credentials)
4. User runs `cco login` to authenticate

**Revoking access:**
1. Remove user from `cco-users` group in Authentik
2. Optionally revoke all active tokens
3. User receives 403 on next request

**Emergency revocation:**
- Rotate the client secret (invalidates all tokens)
- Or disable the OIDC provider temporarily

### Audit Logging

Three log streams are maintained:

| Log Type | Source | Example |
|----------|--------|---------|
| Authentication | Authentik events | Login success/failure, token refresh |
| Downloads | cco-api logs | User, version, platform, IP |
| Access denied | cco-api logs | 401/403 responses with reason |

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

### Best Practices

- Use principle of least privilege; assign groups, not individual permissions
- Keep access token lifetime short (1 hour)
- Rotate client secrets quarterly
- Enable MFA for all users
- Review access monthly and remove inactive users promptly
- Monitor failed authentication attempts and set up alerts for suspicious activity
- Keep audit logs for at least one year

---

**See also:** [Credential Management](Credential-Management) | [Configuration](Configuration) | [Installation](Installation) | [Troubleshooting](Troubleshooting)
