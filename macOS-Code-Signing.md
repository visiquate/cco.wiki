# macOS Code Signing

## Problem and Solution

Without code signing, macOS Gatekeeper blocks CCO binaries downloaded from GitHub or Homebrew. Users see "unidentified developer" warnings or the binary is killed with SIGKILL (exit code 137).

The solution is a three-layer approach:

1. **Code Signing** -- sign binaries with a Developer ID Application certificate
2. **Apple Notarization** -- submit to Apple for automated malware scanning and approval
3. **Homebrew Integration** -- distribute via Homebrew with post-install signature verification

After signing and notarization, users download CCO and it runs immediately with no warnings.

## Architecture Decision: Keychain-Based Certificates

Certificates are stored in the self-hosted runner's system keychain, not in GitHub Secrets.

| Factor | Keychain (chosen) | GitHub Secrets |
|--------|-------------------|----------------|
| Security | OS-managed encryption | Base64 visible in logs |
| Tool Support | Native `codesign` integration | Manual import/export |
| Control | Runner admin only | Visible in repository settings |
| Compliance | Meets Apple requirements | Risky for production |

The existing `mac-mini-arm64` self-hosted runner is used. No GitHub-hosted macOS runners are needed (those cost $10/minute).

## GitHub Actions Pipeline

The release workflow adds three steps after the binary is built:

### Step 1: Sign Binary

```yaml
- name: Sign binary (macOS ARM)
  if: matrix.target == 'aarch64-apple-darwin' && runner.os == 'macOS'
  run: |
    codesign --sign "$IDENTITY" \
      --timestamp \
      --options runtime \
      --force \
      artifacts/cco
    codesign --verify --verbose artifacts/cco
```

**Flags:**
- `--sign "$IDENTITY"`: Use Developer ID certificate from keychain
- `--timestamp`: Get timestamp from Apple's time server (required for notarization)
- `--options runtime`: Enable runtime hardening (macOS 10.15+)
- `--force`: Overwrite any existing signature

### Step 2: Notarize Binary

```yaml
- name: Notarize binary (macOS ARM)
  run: |
    xcrun notarytool submit cco \
      --apple-id "$APPLE_ID" \
      --team-id "$APPLE_TEAM_ID" \
      --password-keychain "notarytool-password" \
      --wait \
      --timeout 600
```

Apple performs:
- Code signature validation
- Duplicate submission check
- Malware pattern scanning
- Behavioral analysis

Typical duration: 1-5 minutes. The `--wait` flag blocks the workflow until Apple completes review.

### Step 3: Verify

```bash
codesign --verify --verbose cco       # Signature valid
spctl -a -vvv cco                      # Gatekeeper check
codesign -dvv cco                      # Show details
```

## GitHub Secrets

Three secrets are required in the repository (Settings > Secrets and variables > Actions):

| Secret | Example | Notes |
|--------|---------|-------|
| `MACOS_CODESIGN_IDENTITY` | `"Developer ID Application: Acme Inc (AB12CD34EF)"` | Full identity string from `security find-identity` |
| `APPLE_ID` | `release@example.com` | Apple ID email for notarization |
| `APPLE_TEAM_ID` | `AB12CD34EF` | 10-character Apple Developer team ID |

The notarization password is stored in the runner's keychain, not in GitHub.

## Self-Hosted Runner Setup

### One-Time Setup (30-45 minutes)

1. **Import certificate:**
   ```bash
   # Download Developer ID Application certificate from developer.apple.com
   open ~/Downloads/DeveloperIDApplication.cer
   # Complete import in Keychain Access
   ```

2. **Verify certificate:**
   ```bash
   security find-identity -v -p codesigning
   # Should show: "Developer ID Application: Your Name (TEAM_ID)"
   ```

3. **Store notarization credentials:**
   ```bash
   security add-generic-password \
     -a "YOUR_APPLE_ID" \
     -s "notarytool-password" \
     -w "APP_SPECIFIC_PASSWORD" \
     -T /usr/bin/security \
     -T /usr/bin/xcrun \
     -A
   ```

4. **Run diagnostic:**
   ```bash
   ./scripts/diagnose-signing.sh
   ```

5. **Add GitHub secrets** (MACOS_CODESIGN_IDENTITY, APPLE_ID, APPLE_TEAM_ID)

### Scripts

| Script | Purpose |
|--------|---------|
| `scripts/setup-macos-signing.sh` | Interactive one-time setup: imports certificate, stores credentials |
| `scripts/diagnose-signing.sh` | Health check: verifies identities, credentials, Xcode tools |

## Entitlements

CCO is a CLI tool and does not need custom entitlements. No special system access, no sandbox exceptions, no camera/microphone permissions. If entitlements are needed in the future, add an entitlements plist and pass it to `codesign --entitlements`.

## Stapling Limitation

Apple notarization tickets cannot be stapled to standalone CLI binaries. Stapling only works for `.app` bundles, `.pkg` installers, `.dmg` disk images, and kernel extensions. For CLI binaries, macOS verifies notarization online on first run. This requires an internet connection but is transparent to the user.

## Homebrew Integration

The Homebrew formula includes post-install signature verification:

```ruby
class Cco < Formula
  desc "Claude Code Orchestrator"
  homepage "https://github.com/visiquate/cco"

  def install
    bin.install "cco"
  end

  def post_install
    if OS.mac?
      system "codesign", "--verify", "--verbose=2", "#{bin}/cco"
    end
  end
end
```

Installation flow:
```
brew install visiquate/cco/cco
  -> Download signed/notarized binary
  -> Verify SHA256 (Homebrew automatic)
  -> Run post_install (verify signature)
  -> Install to bin
  -> Ready to use (no warnings)
```

## How Other Rust Projects Compare

Major Rust projects like ripgrep and bat do **not** implement code signing. They work via Homebrew because Homebrew does not set quarantine flags. However, direct downloads from GitHub Releases trigger Gatekeeper. CCO implements full signing and notarization for a professional distribution experience.

## Troubleshooting

### Quick Diagnostic

```bash
./scripts/diagnose-signing.sh
```

Or manually:

```bash
security find-identity -v -p codesigning
security find-generic-password -s "notarytool-password" -w >/dev/null 2>&1 && echo "Found" || echo "Not found"
xcode-select -p
```

### Common Issues

**Certificate not found:**
```
Error: "no identity found" or "User interaction not allowed"
```
Solution: Import the certificate and verify with `security find-identity -v -p codesigning`.

**Codesign permission denied:**
```
Error: "The specified item could not be found in the keychain"
```
Solution: Ensure the GitHub Actions runner runs as the same user who imported the certificate. Unlock the keychain: `security unlock-keychain ~/Library/Keychains/login.keychain-db`.

**Notarization password not found:**
```
Error: "Password could not be retrieved from the keychain"
```
Solution: Store the password with `security add-generic-password -a "APPLE_ID" -s "notarytool-password" -w "PASSWORD" -A`.

**Notarization rejected:**
Get the detailed reason:
```bash
xcrun notarytool info "$REQUEST_UUID" \
  --apple-id "$APPLE_ID" \
  --team-id "$TEAM_ID" \
  --password-keychain "notarytool-password"
```
Common causes: missing `--timestamp` flag, wrong certificate, invalid signature.

**Notarization timeout:**
Increase timeout from 600 to 1200 seconds, or use async submission (submit without `--wait` and poll separately).

**Gatekeeper still blocking after notarization:**
Apple's servers take 10-30 minutes to propagate. Wait and try again. For testing, remove quarantine: `xattr -d com.apple.quarantine ./cco`.

**Identity string mismatch:**
Get the exact string from `security find-identity -v -p codesigning | grep "Developer ID"` and update the `MACOS_CODESIGN_IDENTITY` GitHub secret.

### Binary Verification (Post-Download)

```bash
codesign --verify --verbose ./cco     # Signature valid
spctl -a -vvv ./cco                    # Gatekeeper accepts
./cco --version                        # Runs without warnings
```

## Security Considerations

- **Certificate lifecycle:** Certificates expire yearly. Set a calendar reminder 30 days before expiration.
- **Keychain access:** Only the runner user can access the keychain. Consider disk encryption for the runner machine.
- **Credential rotation:** App-specific passwords are safer than full Apple ID passwords. Rotate yearly.
- **Audit trail:** All notarizations are logged in the Apple Developer account.

## Maintenance Schedule

| Task | Frequency | Effort |
|------|-----------|--------|
| Certificate renewal | Yearly | 15 minutes |
| Credentials audit | Quarterly | 10 minutes |
| Workflow test | Per release | ~15 minutes added |

## Cost

- **Setup:** ~2 hours one-time
- **Per release:** ~15 minutes added to workflow (notarization wait)
- **Infrastructure:** Free (uses existing self-hosted runner and free Apple notarization)
- **Apple Developer Program:** $99/year (prerequisite)

## References

- [Apple Code Signing Guide](https://developer.apple.com/documentation/security/code-signing-guide)
- [Notarizing macOS Software](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)
- [xcrun notarytool Documentation](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-experience)
- [Gatekeeper Overview](https://support.apple.com/en-us/HT202491)

---

See also: [Distribution](Distribution) | [Version-and-Release](Version-and-Release) | [Architecture](Architecture)
