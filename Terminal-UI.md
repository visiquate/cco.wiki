# Terminal UI

## Overview

CCO includes a web-based terminal user interface (TUI) powered by xterm.js over WebSocket. This guide covers how to access, use, and troubleshoot the terminal.

## Getting Started

### Accessing the Terminal

1. **Start the CCO Server**
   ```bash
   cargo run --release
   ```
   Output will show:
   ```
   WebSocket Terminal: ws://127.0.0.1:8080/terminal
   ```

2. **Open in Browser**
   - Web Interface: `http://127.0.0.1:8080`
   - Click the "Terminal" tab or navigate to the terminal section
   - Terminal emulator loads with xterm.js

3. **First Connection**
   - Browser upgrades to WebSocket
   - Server spawns a shell session
   - Terminal is ready for input

### Terminal Appearance

The terminal displays:
- **Command Prompt**: Shows shell prompt (e.g., `bash-5.1$`)
- **Black Background**: Standard terminal color scheme
- **White Text**: Default foreground color
- **Cursor**: Blinking block indicating input position
- **Scrollback**: Previous commands and output visible above

## Basic Usage

### Typing Commands

Type commands naturally and press Enter to execute:

```bash
$ ls -la
```

### Common Commands

**File Listing**
```bash
ls           # List current directory
ls -la       # List with details
cd /path     # Change directory
pwd          # Print working directory
```

**File Operations**
```bash
cp file.txt file-copy.txt    # Copy file
mv file.txt newname.txt      # Rename/move
rm file.txt                  # Delete file
cat file.txt                 # Display file contents
```

**Text Editing**
```bash
nano file.txt    # Simple text editor
vim file.txt     # Advanced text editor
```

**System Information**
```bash
whoami           # Current user
date             # Current date/time
echo $PATH       # Environment variables
uname -a         # System information
```

**Process Management**
```bash
ps aux           # List processes
kill PID         # Terminate process by ID
fg               # Bring background job to foreground
```

## Keyboard Shortcuts

### Navigation and Editing

| Shortcut | Action |
|----------|--------|
| `Up Arrow` | Previous command in history |
| `Down Arrow` | Next command in history |
| `Left Arrow` | Move cursor left |
| `Right Arrow` | Move cursor right |
| `Ctrl+A` | Jump to line start |
| `Ctrl+E` | Jump to line end |
| `Ctrl+Left` | Jump word backward |
| `Ctrl+Right` | Jump word forward |

### Deletion and Correction

| Shortcut | Action |
|----------|--------|
| `Backspace` | Delete character before cursor |
| `Delete` | Delete character at cursor |
| `Ctrl+W` | Delete word before cursor |
| `Ctrl+U` | Delete entire line |
| `Ctrl+K` | Delete from cursor to end |

### Shell Control

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Interrupt/stop running program |
| `Ctrl+D` | Send EOF (end of input) / exit shell |
| `Ctrl+Z` | Suspend running job (background) |
| `Ctrl+L` | Clear screen |
| `Ctrl+R` | Reverse history search |

### Terminal Control

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` | Pause output (Ctrl+Q to resume) |
| `Tab` | Autocomplete command/filename |

## Copy and Paste

### Copying from Terminal

**Using Mouse**:
1. Click and drag to select text
2. Selected text highlights
3. Press `Ctrl+C` to copy
4. Paste elsewhere with `Ctrl+V`

**Using Keyboard**:
1. Position cursor at text start
2. Hold `Shift` and use arrow keys to select
3. Press `Ctrl+C` to copy

### Pasting into Terminal

1. Copy text from another application
2. Click in terminal to focus
3. Press `Ctrl+V` to paste
4. Text appears at cursor position
5. Press Enter to execute

### Multi-line Pasting

Paste multiple lines at once -- each command executes in sequence:
```bash
mkdir test
cd test
touch file.txt
ls -la
```

## Advanced Features

### Pipes and Redirection

```bash
ls | grep file           # Pipe output to filter
cat file.txt > out.txt   # Redirect to file
echo "text" >> file.txt  # Append to file
grep pattern < file.txt  # Read from file
```

### Command History

```bash
history              # Show command history
!10                  # Run command #10
!!                   # Run previous command
!text                # Run last command starting with text
```

### Environment Variables

```bash
echo $HOME           # User home directory
echo $USER           # Current username
echo $PATH           # Command search path
echo $TERM           # Terminal type (xterm-256color)
export MY_VAR="val"  # Set variable
```

### Creating Scripts

```bash
cat > myscript.sh << 'EOF'
#!/bin/bash
echo "Hello from script"
ls -la
EOF

chmod +x myscript.sh
./myscript.sh
```

### Background Jobs

```bash
long-running-command &   # Run in background
jobs                     # List background jobs
fg %1                    # Bring job 1 to foreground
kill %1                  # Kill job 1
```

### Terminal Size

The terminal automatically adjusts to the browser window. Check terminal size with:

```bash
stty -a              # Show terminal settings
echo $COLUMNS        # Column count
echo $LINES          # Line count
```

## Known Limitations

| Area | Details |
|------|---------|
| **Default size** | 80 columns x 24 rows |
| **Character support** | Full UTF-8 and ANSI 256-color support |
| **Mouse events** | Not supported (current limitation) |
| **Network latency** | 5-50ms typical; affects responsiveness |
| **File transfer** | No built-in upload/download; use `curl`, `wget`, or `scp` |
| **Session persistence** | Commands do not persist between sessions |
| **Multiple terminals** | One terminal per connection; use `tmux` or `screen` for multiplexing |
| **Idle timeout** | Server keeps-alive every 30 seconds; new session required if disconnected |

## Troubleshooting

### Terminal Does Not Appear

**Symptom**: Blank page or no terminal visible.

**Solutions**:

1. **Verify server is running**
   ```bash
   curl -I http://127.0.0.1:8080
   # Expected: HTTP/1.1 200 OK
   ```

2. **Check server logs**
   ```bash
   tail -50 ~/.cache/cco/logs/cco.log
   ```

3. **Verify port availability**
   ```bash
   lsof -i :8080
   # If port in use, restart on different port:
   PORT=8081 cargo run --release
   ```

4. **Check browser console**
   - Press `F12` to open Developer Tools
   - Click "Console" tab
   - Look for JavaScript errors

5. **Try different browser**
   - Chrome, Firefox, Safari, Edge all supported
   - Try incognito/private mode to exclude extensions

6. **Check firewall**
   ```bash
   # macOS: System Preferences > Security & Privacy > Firewall
   # Linux:
   sudo ufw allow 8080
   ```

### Cannot Type Commands

**Symptom**: Keyboard input not appearing in terminal.

**Solutions**:
1. Click in terminal area to focus
2. Verify WebSocket connection in Developer Tools (Network tab, filter by "WS")
3. Status should be "101 Switching Protocols"
4. Try `Ctrl+C` then type `echo hello`
5. Reload page (`Ctrl+R` or `Cmd+R`)

### Commands Execute But No Output

**Symptom**: Commands appear to run but no output shown.

**Solutions**:
1. Check shell is alive: press `Ctrl+C`, then try `echo $?`
2. Try explicit output: `echo "hello world"`
3. Some commands write to stderr: `ls /nonexistent 2>&1`
4. Clear screen with `Ctrl+L`
5. Check if output is above visible area by scrolling up

### Connection Drops

**Symptom**: "Connection closed" message or unexpected disconnect.

**Solutions**:
1. Check network: `ping 127.0.0.1`
2. Check server is running: `ps aux | grep cco`
3. Check system resources: `free -h` and `df -h`
4. Review server logs: `tail -100 ~/.cache/cco/logs/cco.log`
5. Reload browser page (F5) to reconnect

### Terminal Unresponsive or Hangs

**Symptom**: Terminal stops responding to input.

**Solutions**:
1. `Ctrl+C` to interrupt current process
2. `Ctrl+D` to send EOF
3. Check system resources (`free -h`, `df -h`, `top`)
4. Kill hung process from another terminal: `kill -9 PID`
5. Reload page to start a new session

### Garbled Output or Wrong Characters

**Symptom**: Output shows gibberish or wrong characters.

**Solutions**:
1. Set UTF-8 encoding:
   ```bash
   export LANG=en_US.UTF-8
   export LC_ALL=en_US.UTF-8
   ```
2. Check terminal type:
   ```bash
   echo $TERM
   # Should be: xterm-256color
   export TERM=xterm-256color
   ```
3. Test character display:
   ```bash
   echo "Hello World"
   echo -e "\033[31mRed\033[0m"
   ```
4. Full reset: `reset`

### Slow or High Latency Response

**Symptom**: Delay between typing and output.

**Solutions**:
1. Measure network latency: `ping -c 5 server-ip` (expect < 50ms local, < 100ms remote)
2. Check server CPU/memory: `top -b -n 1` and `free -h`
3. Close other browser tabs and connections
4. Check active sessions: `netstat -an | grep ESTABLISHED | wc -l`

## General Debugging

### Enable Debug Logging

```bash
export RUST_LOG=cco::terminal=debug
# or for full debug:
export RUST_LOG=cco=debug
```

**Log Levels** (most to least verbose):
- `trace`: Very detailed, function entry/exit
- `debug`: Important information
- `info`: Major events only
- `warn`: Warnings only
- `error`: Errors only

### Check Browser Console

1. Open Developer Tools: `F12` or `Ctrl+Shift+I`
2. Go to "Console" tab
3. Look for red error messages and yellow warnings

**Common errors**:
- `WebSocket is closed before the connection is established` -- server not reachable
- `Terminal is not defined` -- xterm.js library not loaded
- `Access-Control-Allow-Origin header` -- CORS issue

### Review Server Logs

```bash
# View last 50 lines
tail -50 ~/.cache/cco/logs/cco.log

# Follow logs in real-time
tail -f ~/.cache/cco/logs/cco.log

# Search for errors
grep ERROR ~/.cache/cco/logs/cco.log
```

### Create Debug Report

When reporting issues, collect:

```bash
# System information
uname -a

# Server version
curl http://127.0.0.1:8080/version

# Recent logs
tail -100 ~/.cache/cco/logs/cco.log > debug_logs.txt

# Process information
ps aux | grep cco > process_info.txt

# Network status
netstat -an | grep 8080 > network_info.txt
```

## Best Practices

### Command Organization

- Use a clear directory structure for projects
- Create scripts for repeated tasks
- Document complex commands with comments

### Efficiency Tips

- **Use command aliases**: `alias ll='ls -la'`
- **Leverage history**: Up Arrow and `Ctrl+R` for reverse search
- **Batch similar operations** with loops

### Safety Practices

- Use confirm flags for destructive commands: `rm -i file.txt`
- Test with echo first: `echo rm -f *.tmp` before running
- Backup important files: `cp important.txt important.txt.bak`

## Getting Help

### In-Terminal Help

```bash
man command          # Manual pages
command --help       # Quick help
help builtin         # Shell builtin help
```

### Server Logs

```bash
tail -f ~/.cache/cco/logs/terminal.log
grep "ERROR" ~/.cache/cco/logs/terminal.log
```

---

See also:
- [Knowledge Manager](Knowledge-Manager)
- [Credential Management](Credential-Management)
- [Hooks User Guide](Hooks-User-Guide)
- [Auto-Update](Auto-Update)
