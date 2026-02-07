# Hooks User Guide

## Overview

The Claude Orchestra Hooks system is an intelligent command classification system that helps protect your system by understanding what type of operation a command performs and requiring confirmation for potentially risky operations.

**Core Benefits:**
- Automatic protection for destructive operations
- Fast classification (< 2 seconds)
- Works without external services
- Transparent operation with clear decision explanations
- Full audit trail of all decisions

## What Are Hooks?

Hooks are checkpoints in the Claude Orchestra system that intercept commands before they execute. At each checkpoint, the system:

1. **Analyzes** the command to understand what it does
2. **Classifies** it as one of four operation types (CRUD)
3. **Applies permission rules** based on the classification
4. **Either allows execution or requests confirmation**

Think of hooks like a traffic light system:
- **Green light (READ)**: Safe to proceed automatically
- **Red light (CREATE/UPDATE/DELETE)**: Stop and ask the human first

### When Hooks Run

Hooks execute automatically whenever you use Claude Code within the Claude Orchestra system:

```
Your Command
    |
CCO Daemon (receives command)
    |
Hooks System (classifies command)
    |
Permission Check (READ vs C/U/D)
    |
Confirmation (if needed) --> Execute
```

## CRUD Classification

The hooks system classifies all commands into four categories:

### READ Operations

**What they are**: Commands that retrieve, display, or inspect information without modifying anything.

**Examples:**
- `ls -la` (list files)
- `cat file.txt` (display file contents)
- `git status` (check repository status)
- `grep pattern file.txt` (search for text)
- `ps aux` (list running processes)
- `curl -I https://example.com` (check HTTP headers)

**Default behavior**: Auto-allowed (proceed without confirmation)

**Why it's safe**: READ operations cannot damage your system or data. They only retrieve information.

### CREATE Operations

**What they are**: Commands that generate new files, directories, or resources.

**Examples:**
- `touch newfile.txt` (create empty file)
- `mkdir directory` (create directory)
- `git checkout -b new-branch` (create branch)
- `docker build -t myapp .` (create container image)
- `npm install package` (install new dependency)

**Default behavior**: Require confirmation before executing

**Why confirmation needed**: CREATE operations add new resources to your system. While rarely destructive, they can clutter your workspace or consume resources.

### UPDATE Operations

**What they are**: Commands that modify existing files, configurations, or resources.

**Examples:**
- `sed -i 's/old/new/' file.txt` (modify file)
- `git commit -m "message"` (record changes)
- `echo "text" >> file.txt` (append to file)
- `chmod +x script.sh` (change permissions)
- `pip install -U package` (update dependency)

**Default behavior**: Require confirmation before executing

**Why confirmation needed**: UPDATE operations change existing data. Mistakes can break configurations or lose work.

### DELETE Operations

**What they are**: Commands that remove files, directories, or resources.

**Examples:**
- `rm file.txt` (delete file)
- `rm -rf directory/` (delete directory recursively)
- `git branch -d feature` (delete branch)
- `docker rmi image_name` (delete image)
- `pip uninstall package` (remove dependency)

**Default behavior**: Require confirmation before executing

**Why confirmation needed**: DELETE operations are permanent. Deleted data cannot be recovered without backups.

## Command Classification Flow

### How Classification Works

1. **Command Captured**: Your command is intercepted by the hooks system
2. **Analysis**: The embedded classifier reads the command text
3. **Pattern Matching**: The classifier identifies keywords and patterns
4. **Decision**: Classified as READ, CREATE, UPDATE, or DELETE
5. **Permission Applied**: Rules are applied based on classification
6. **Result**: Either proceed or request confirmation

### Classification Example

```
INPUT:  git commit -m "Add new feature"

ANALYSIS:
  - Keyword "commit" found
  - Action: modifying existing repository
  - Not creating new files, not deleting
  - Operation type: UPDATE

CLASSIFICATION: UPDATE

PERMISSION: Require confirmation
```

### Classification Uncertainty

Sometimes commands are ambiguous. For example:

```
INPUT:  cp file1.txt file2.txt

ANALYSIS:
  - Could be CREATE (if file2.txt doesn't exist)
  - Could be UPDATE (if file2.txt already exists)
  - Operation type: ambiguous

DECISION: Conservative classification as CREATE

PERMISSION: Require confirmation (safer approach)
```

**Conservative Approach**: When uncertain, the system defaults to the safest option (CREATE for ambiguous copy operations). This protects you by requesting confirmation when needed.

## Permission Model

The hooks system enforces two permission levels:

### Auto-Allow READ Operations

**Setting**: `auto_allow_read: true`

When enabled (default):
- READ operations proceed immediately without confirmation
- Faster workflow for safe operations
- No interruption for viewing, searching, or status checks

Can be disabled by setting `auto_allow_read: false` in hooks configuration (requires relaunch).

### Require Confirmation for C/U/D

**Setting**: `require_confirmation_cud: true`

When enabled (default):
- CREATE, UPDATE, DELETE operations pause and ask for confirmation
- Clear explanation of what the command does
- User must approve before execution

Can be disabled by setting `require_confirmation_cud: false` (not recommended).

### Emergency Override

**Setting**: `dangerously_skip_confirmations: false`

For special situations such as continuous integration or automated testing:

```json
{
  "hooks": {
    "permissions": {
      "dangerously_skip_confirmations": true
    }
  }
}
```

**DANGER**: Only use this in fully controlled environments. Disabling confirmations removes the safety net.

## Using the Hooks TUI

When a command requires confirmation, the Claude Code interface displays a permission request panel:

### Permission Request Panel

```
+---------------------------------------------+
| PERMISSION REQUEST                          |
+---------------------------------------------+
|                                             |
| Command: mkdir new_directory                |
|                                             |
| Classification: CREATE                      |
| Reason: Will create new system resources    |
|                                             |
| Allow this operation? [Y/n]                 |
|                                             |
| Hint: Press Y to allow, N to deny          |
|                                             |
+---------------------------------------------+
```

### Responding to Permission Requests

**To Allow Execution:**
- Press `Y` or Enter
- The command executes immediately
- Result is logged in the audit trail

**To Deny Execution:**
- Press `N`
- Command is cancelled
- No changes are made
- Denial is logged

**To See More Details:**
- Press `?` for explanation
- Shows confidence level and classification reasoning
- Helps understand why confirmation is needed

### Panel Elements

| Element | Meaning |
|---------|---------|
| Command | The exact command being executed |
| Classification | READ/CREATE/UPDATE/DELETE |
| Reason | Why this classification was chosen |
| Confidence | How certain the classifier is (if shown) |
| Allow/Deny | Your response options |

## Configuration Options

Hooks are configured through your CCO settings file. Most users will not need to adjust these.

### Complete Configuration Structure

```json
{
  "hooks": {
    "enabled": true,
    "llm": {
      "model_type": "tinyllama",
      "model_name": "tinyllama-1.1b-chat-v1.0.Q4_K_M",
      "model_path": "~/.cco/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf",
      "loaded": true,
      "inference_timeout_ms": 2000,
      "temperature": 0.1
    },
    "permissions": {
      "auto_allow_read": true,
      "require_confirmation_cud": true,
      "dangerously_skip_confirmations": false
    },
    "active_hooks": ["command_classifier"]
  }
}
```

### Configuration Options Explained

#### `enabled: true`

Enable or disable the hooks system entirely. Disabling skips all classification (not recommended).

#### `llm.inference_timeout_ms: 2000`

Maximum time (milliseconds) to wait for classification. Default 2000ms is optimal for most systems.

- **Increase to 3000-5000** if you have an older or slower computer
- **Decrease to 1000** if you want faster feedback (at risk of timeouts)
- **Never below 500** (model cannot classify that fast)

#### `llm.temperature: 0.1`

How creative the model is (0.0 = focused, 1.0 = random).

- **Keep at 0.1** (default) for consistent, reliable classification
- **Increase to 0.5-0.7** only if classifications feel too strict

#### `auto_allow_read: true`

Automatically allow READ operations without confirmation.

- **true** (default): Fast workflow, no interruptions for reads
- **false**: Ask for confirmation on everything (very cautious)

#### `require_confirmation_cud: true`

Require human confirmation for CREATE/UPDATE/DELETE operations.

- **true** (default): Safe, interactive workflow
- **false**: Skip confirmations (only for automation)

#### `dangerously_skip_confirmations: false`

Skip all permission checks entirely (emergency only).

- **false** (default): Always required
- **true**: Disable safety checks (CI/CD environments only)

## Example Workflows

### Workflow 1: Exploring a New Repository

```
Step 1: List files (READ)
$ ls -la src/
  Auto-allowed (READ operation)
  Displays file listing immediately

Step 2: View file (READ)
$ cat src/main.py
  Auto-allowed (READ operation)
  Shows file contents immediately

Step 3: Create backup (CREATE)
$ cp src/main.py src/main.py.bak
  PERMISSION REQUEST: Classification: CREATE
  Allow backup creation? [Y/n]
  You press Y
  Backup created

Step 4: Check git status (READ)
$ git status
  Auto-allowed (READ operation)
  Shows repository status immediately
```

### Workflow 2: Modifying and Committing Code

```
Step 1: Check what changed (READ)
$ git diff src/main.py
  Auto-allowed
  Shows changes immediately

Step 2: Commit changes (UPDATE)
$ git commit -m "Fix bug in parser"
  PERMISSION REQUEST: Classification: UPDATE
  Allow commit? [Y/n]
  You press Y
  Changes committed

Step 3: View commit (READ)
$ git log --oneline -5
  Auto-allowed
  Shows recent commits immediately
```

### Workflow 3: Cleaning Up Old Files

```
Step 1: List temp files (READ)
$ ls -la /tmp/*.log
  Auto-allowed
  Shows matching log files

Step 2: Delete old logs (DELETE)
$ rm /tmp/*.log.1
  PERMISSION REQUEST: Classification: DELETE
  This will permanently remove files
  Allow deletion? [Y/n]
  You press N
  Deletion cancelled (SAFE!)

Step 3: Be more specific (DELETE)
$ rm /tmp/app.log.1
  PERMISSION REQUEST: Classification: DELETE
  Allow deletion? [Y/n]
  You press Y
  Single file deleted
```

## Troubleshooting

### Permission requests are too frequent

**Problem**: Getting asked to confirm operations that should be allowed.

**Solution**:
1. Check if `require_confirmation_cud` is enabled
2. Verify the command classification is correct
3. If classification is wrong, report the issue

### No permission request appears

**Problem**: Expected to see confirmation but operation proceeded immediately.

**Possible causes**:
1. Command was classified as READ (check if this is correct)
2. `dangerously_skip_confirmations` might be enabled
3. Hooks system might be disabled

**To debug**:
```bash
# Check health status
curl http://localhost:3000/health | jq '.hooks'
```

### Classification seems wrong

**Problem**: A command was classified incorrectly (e.g., DELETE classified as UPDATE).

**What to do**:
1. Use the override: answer the permission request based on your understanding
2. Note the command for reporting
3. File an issue with the exact command, classification received, and what it should be

### Permission requests are too slow

**Problem**: Classification takes too long (> 2 seconds).

**Solutions**:

Option 1: Increase timeout
```json
{
  "hooks": {
    "llm": {
      "inference_timeout_ms": 5000
    }
  }
}
```

Option 2: Disable hooks
```json
{
  "hooks": {
    "enabled": false
  }
}
```

Option 3: Use emergency override
```json
{
  "hooks": {
    "permissions": {
      "dangerously_skip_confirmations": true
    }
  }
}
```

## FAQ

### Q: Will hooks slow down my workflow?

**A**: Not significantly. READ operations (which are most common) are auto-allowed and proceed immediately. Only CREATE/UPDATE/DELETE require confirmation, and these are typically less frequent.

**Typical performance**:
- READ operation: 0 ms overhead
- C/U/D operation: 100-300 ms for confirmation (human decision time dominates)

### Q: What if I disagree with a classification?

**A**: You control the final decision. If the system asks for confirmation and you believe the operation is safe, you can approve it. The hooks system is a **suggestion system**, not a blocker. You always have the final say.

### Q: Can I turn off hooks?

**A**: Yes, but not recommended:

```json
{
  "hooks": {
    "enabled": false
  }
}
```

This disables all classification and confirmation.

### Q: Is the classifier accurate?

**A**: Very accurate for common commands. The system uses a small language model trained on thousands of commands.

**Accuracy rates**:
- Common commands (git, file ops, etc): 98%+
- Complex commands: 92-95%
- Edge cases: 85-90%

When uncertain, the system errs on the side of caution (asks for confirmation).

### Q: How is my data protected?

- Commands are classified locally (not sent anywhere)
- Classification happens in the CCO daemon (on your computer)
- Audit trail stored locally
- No external API calls or logging
- Your data never leaves your machine

### Q: What if the classifier crashes?

**Automatic recovery**: If the classifier fails, it defaults to the safest option (require confirmation), falls back to CREATE classification, logs the error, and continues operation. You will not be blocked; you will just get a confirmation request to be safe.

### Q: Can I use hooks with automation?

For automation, you have options:

Option 1: Disable confirmations (not recommended)
```json
{
  "hooks": {
    "permissions": {
      "dangerously_skip_confirmations": true
    }
  }
}
```

Option 2: Pre-approve commands via CI/CD environment
```bash
export CCO_SKIP_CONFIRMATIONS=true
```

### Q: Where are decisions logged?

**Audit trail location**: `~/.cco/hooks/audit.db`

View recent decisions:
```bash
curl http://localhost:3000/api/hooks/decisions?limit=10
```

### Q: Can I customize which operations need confirmation?

**Currently**: No. All CREATE/UPDATE/DELETE operations require confirmation equally.

**Future**: Per-operation customization may be supported in a future release.

---

See also:
- [Knowledge Manager](Knowledge-Manager)
- [Credential Management](Credential-Management)
- [Terminal UI](Terminal-UI)
- [Auto-Update](Auto-Update)
