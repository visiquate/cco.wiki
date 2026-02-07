# Terminal UI Development

Comprehensive developer guide for the CCO terminal system, covering architecture, WebSocket API reference, PTY implementation details, and extension patterns.

## Architecture Overview

The terminal system is built on a three-layer architecture:

```
 Browser Layer (xterm.js Terminal Emulator)
   - Character rendering
   - Keyboard input capture
   - ANSI escape code processing
   - Window resize events
          |
     WebSocket Connection (Binary and Text Messages)
          |
 CCO Server Layer (Axum + Tokio Async Runtime)
   - WebSocket Handler
   - Message Router / Serialization
   - PTY Session Management
   - Bidirectional I/O Multiplexing
          |
     PTY Bridge (portable-pty Library)
          |
 Operating System Layer (Kernel PTY)
   - Pseudoterminal Master-Slave Pair
   - Real Shell Process (bash/sh)
   - Terminal Control Signals (SIGWINCH, SIGTERM)
   - Process Group Management
```

## Code Structure

| File | Purpose |
|------|---------|
| `src/terminal.rs` | Core PTY session management: `TerminalSession` struct, shell spawning, I/O operations, size management |
| `src/server.rs` | WebSocket integration: `terminal_handler()`, `handle_terminal_socket()`, message routing, background I/O tasks |

## Core Module: terminal.rs

### TerminalSession Structure

```rust
pub struct TerminalSession {
    session_id: String,
    child: Arc<Mutex<Option<Box<dyn portable_pty::Child>>>>,
    reader: Arc<Mutex<Box<dyn Read + Send>>>,
    writer: Arc<Mutex<Box<dyn Write + Send>>>,
}
```

**Design Rationale**:
- `Arc<Mutex<>>`: Thread-safe shared ownership for async handlers
- `Option`: Tracks session state (Some = running, None = closed)
- `dyn Read/Write`: Trait objects for cross-platform PTY abstraction
- `Box`: Heap allocation for trait objects

### Key Functions

#### `spawn_shell() -> Result<Self>`

Creates a new terminal session with a real shell process.

**Steps**:
1. Generate UUID session ID
2. Get platform-specific PTY system via `native_pty_system()`
3. Create PTY master-slave pair (80x24 default)
4. Detect shell (`/bin/bash` -> `/bin/sh` -> `SHELL` env)
5. Build command with `TERM=xterm-256color`, `LANG=en_US.UTF-8`
6. Spawn child process on PTY slave
7. Clone independent reader/writer from PTY master
8. Return wrapped session

#### `write_input(&self, input: &[u8]) -> Result<usize>`

Sends keyboard input to the shell process. Acquires mutex lock on writer, writes all bytes to PTY master, flushes for immediate delivery.

#### `read_output(&self, buffer: &mut [u8]) -> Result<usize>`

Reads shell output for sending to client. Uses non-blocking reads: returns `Ok(n)` when data available, `Ok(0)` for WouldBlock (no data), or `Err` for real I/O errors. The 10ms polling interval balances responsiveness versus CPU usage.

#### `set_terminal_size(&self, cols: u16, rows: u16) -> Result<()>`

Notifies shell of terminal size change. Currently logs but does not perform the actual TIOCSWINSZ ioctl (a known limitation pending future implementation).

#### `close_session(&self) -> Result<()>`

Gracefully terminates the terminal session: sends SIGTERM, waits with 5-second timeout, accepts timeout or error (process is dead anyway).

#### `is_running(&self) -> Result<bool>`

Non-blocking check via `try_wait()`. Safe to call frequently from the keep-alive task.

#### `detect_shell() -> Result<String>`

Shell search order:
1. `/bin/bash` (preferred for features)
2. `/bin/sh` (fallback for portability)
3. `SHELL` environment variable (user preference)

## WebSocket API Reference

### Endpoint

**URL**: `ws://localhost:8080/terminal`

**HTTP Upgrade**:
```http
GET /terminal HTTP/1.1
Host: localhost:8080
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: [random base64]
Sec-WebSocket-Version: 13
```

### Message Types

#### 1. Input Message (Binary) - Client to Server

Send keyboard input and commands to shell.

| Property | Value |
|----------|-------|
| Type | Binary |
| Content | Raw UTF-8 bytes |
| Max size | 4096 bytes per message |
| Constraints | Valid UTF-8, no NUL bytes |

#### 2. Output Message (Binary) - Server to Client

Shell output streamed to client for display.

| Property | Value |
|----------|-------|
| Type | Binary |
| Content | Raw UTF-8 bytes from shell (includes ANSI codes) |
| Frequency | Every 10ms when data available |
| Note | May contain partial output (not line-aligned) |

#### 3. Resize Message (Text) - Client to Server

Notify server of terminal size change.

| Property | Value |
|----------|-------|
| Type | Text |
| Format | `\x1b[RESIZE;COLS;ROWS` |
| Example | `\x1b[RESIZE;120;40` |

**Parsing**: Strip prefix `\x1b[RESIZE;`, split by `;`, parse cols and rows as u16.

#### 4. Keep-Alive Message - Server to Client

Maintain connection and detect stale sessions.

| Property | Value |
|----------|-------|
| Type | Binary (empty) or Text (empty) |
| Interval | Every 30 seconds |
| Action | Ignore in client (no response needed) |

### Connection Lifecycle

**Establishment** (~20-160ms total):
1. Client opens WebSocket connection
2. Server accepts and spawns shell process (10-50ms)
3. Server reads initial shell output (10-100ms)
4. Connection ready for input

**Active Phase**:
- Client sends input at any time (Binary messages)
- Server sends output asynchronously (Binary messages, polled every 10ms)
- Server sends keep-alive every 30 seconds

**Termination**:
- Client-initiated: Close frame -> server kills shell, closes PTY
- Server-initiated: Shell exits -> close frame sent to client

### Error Codes

| Code | Meaning | Recovery |
|------|---------|----------|
| 1000 | Normal Closure | Normal |
| 1001 | Going Away | Reconnect |
| 1006 | Abnormal Closure | Reconnect |
| 1008 | Policy Violation | Reconnect |
| 1009 | Message Too Big | Break into smaller messages |
| 1011 | Internal Error | Report issue |

### Client Example (xterm.js)

```html
<script src="https://cdn.jsdelivr.net/npm/xterm@5.0.0/lib/xterm.js"></script>
<script>
    const terminal = new Terminal();
    terminal.open(document.getElementById('terminal'));

    const ws = new WebSocket('ws://localhost:8080/terminal');
    ws.binaryType = 'arraybuffer';

    ws.onmessage = (event) => {
        if (event.data.byteLength === 0) return; // Keep-alive
        terminal.write(new TextDecoder().decode(event.data));
    };

    terminal.onData(data => {
        ws.send(new TextEncoder().encode(data));
    });

    terminal.onResize(({ cols, rows }) => {
        ws.send(`\x1b[RESIZE;${cols};${rows}`);
    });
</script>
```

## Server Integration

### WebSocket Endpoint Handler

```rust
async fn terminal_handler(
    ws: WebSocketUpgrade,
    State(_state): State<Arc<ServerState>>
) -> Response {
    ws.on_upgrade(|socket| handle_terminal_socket(socket))
}
```

### Connection Handler Flow

```
1. Spawn shell process (TerminalSession)
2. Send initial output to client
3. Start background output task
   - tokio::spawn polls read_output() every 10ms
   - Sends via WebSocket
   - Checks keep-alive every 30s
4. Main input loop
   - Match Binary (write_input) or Text (resize/input)
   - Break on error or close
5. Cleanup: abort background task, close session
```

### Message Handling

**Binary Messages** (input): Call `session.write_input(&data)`.

**Text Messages** (control): Check for `\x1b[RESIZE;` prefix to handle resize; otherwise treat as text input.

**Close Messages**: Break out of input loop, trigger cleanup.

## Binary Protocol Specification

### Message Format

```
Input (Client -> Server):
  Type: Binary
  Content: Raw UTF-8 bytes
  Example: "ls -la\n" -> [0x6c, 0x73, 0x20, 0x2d, 0x6c, 0x61, 0x0a]

Output (Server -> Client):
  Type: Binary
  Content: Raw UTF-8 bytes (may include ANSI escape codes)

Resize (Client -> Server):
  Type: Text
  Format: \x1b[RESIZE;COLS;ROWS

Keep-Alive (Server -> Client):
  Type: Binary (empty)
  Interval: 30 seconds
```

## Performance Characteristics

### Polling Strategy

| Timer | Interval | Purpose |
|-------|----------|---------|
| Output reading | 10ms (100 Hz) | Balances responsiveness vs CPU (<1% per session) |
| Keep-alive | 30 seconds | Detect stale connections, prevent proxy timeout |

### Buffer Management

- Input buffer: 4KB per session
- Output buffer: 4KB per session
- Idle session: ~100KB total (PTY overhead + Rust structures)
- 1000 sessions: ~100MB baseline (scales linearly)

### Latency Profile

For local shell execution:
- xterm.js capture: < 1ms
- WebSocket roundtrip: 5-50ms (network dependent)
- Server processing: < 1ms
- PTY read/write: < 1ms
- Typical total: 15-30ms round-trip

### Resource Planning

Per-session overhead:
- Memory: ~100KB baseline
- File descriptors: 2 (PTY master)
- Threads: 0 (fully async with Tokio)

## Security Architecture

### Process Isolation
- Shell inherits from server process user (no root escalation)
- Each terminal session is an independent child process
- Sessions killed on disconnect or timeout

### Input/Output
- Raw bytes passed directly to shell (user responsibility)
- 4KB buffers prevent memory exhaustion
- No command filtering or sanitization (trusted local user model)
- Use WSS (WebSocket Secure) in production

### Authentication
- Terminal access tied to authenticated user session at HTTP layer
- No built-in per-terminal ACL
- Session creation/closure logged with timestamp

## Extending the Terminal

### Adding a Custom Command Handler

```rust
// In terminal.rs
fn handle_custom_command(args: &[&str]) -> Result<String> {
    match args.get(0) {
        Some(&"status") => Ok("Terminal online".to_string()),
        Some(&"info") => Ok(format!("Columns: 80, Rows: 24")),
        _ => Err(anyhow!("Unknown command"))
    }
}
```

Integrate in `server.rs` by checking for a `/terminal-` prefix in text messages.

### Adding Session History

```rust
pub struct HistoryEntry {
    command: String,
    timestamp: SystemTime,
    exit_code: i32,
}

// Add history: Arc<Mutex<Vec<HistoryEntry>>> to TerminalSession
```

### Adding Output Recording

Capture terminal output to file by wrapping `read_output` with a file writer.

### Adding Multiple Terminal Support

```rust
pub struct TerminalManager {
    sessions: Arc<Mutex<HashMap<String, TerminalSession>>>,
}
```

## Dependencies

| Crate | Purpose |
|-------|---------|
| `portable-pty` | Cross-platform PTY abstraction (MIT) |
| `tokio` | Async runtime: spawn, select, interval (MIT) |
| `axum` | Web framework: WebSocket handling, HTTP routes (MIT) |
| `futures` | Async utilities: Stream composition (MIT/Apache-2.0) |

## Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `TERM` | `xterm-256color` | Color support in shell |
| `LANG` | `en_US.UTF-8` | UTF-8 encoding |
| `HOME` | Inherited | User home directory |
| `USER` | Inherited | Current user |
| `PATH` | Inherited | Executable search path |

## Compile-Time Constants

| Constant | Value | Notes |
|----------|-------|-------|
| I/O Buffer Size | 4096 bytes | Could be made configurable |
| Default Columns | 80 | Standard terminal width |
| Default Rows | 24 | Standard terminal height |
| Poll Timeout | 10 milliseconds | Output polling interval |
| Keep-alive Timeout | 30 seconds | Connection health check |
| Process Termination Timeout | 5 seconds | After kill signal |

## Testing

### Unit Tests

```bash
cargo test terminal::tests --release -- --nocapture
cargo test test_spawn_shell -- --nocapture
RUST_LOG=debug cargo test test_spawn_shell -- --nocapture
```

### Integration Tests

```rust
#[tokio::test]
async fn test_shell_interaction() {
    let session = TerminalSession::spawn_shell().unwrap();
    session.write_input(b"echo hello\n").unwrap();
    tokio::time::sleep(Duration::from_millis(100)).await;
    let mut buf = [0u8; 1024];
    let n = session.read_output(&mut buf).unwrap();
    assert!(n > 0);
    assert!(String::from_utf8_lossy(&buf[..n]).contains("hello"));
}
```

## Debugging

### Enable Debug Logging

```bash
export RUST_LOG=cco::terminal=debug
cargo run --release
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|---------|
| No output | PTY reader permissions | Check polling interval, reader access |
| Delayed output | Network latency | Reduce polling interval |
| Process hangs | Shell waiting for input | Check timeout configuration |
| Memory leak | Session not cleaned up | Verify `close_session()` in Drop impl |
| Broken pipe | PTY closed unexpectedly | Check error logs |

## Future Improvements

1. **Full PTY Resize** - Implement TIOCSWINSZ ioctl for actual terminal resizing
2. **Output Recording** - Session replay capability
3. **Tab Support** - Multiple terminals in one session
4. **Search** - Terminal output search
5. **Mouse Support** - xterm.js mouse event handling
6. **Authentication** - Per-terminal access control
7. **Rate Limiting** - DoS protection
8. **Clustering** - Multi-server terminal sessions

## Platform Considerations

| Platform | Notes |
|----------|-------|
| Unix/Linux | Standard POSIX PTY interface, portable-pty wraps ioctl calls |
| macOS | BSD PTY API, portable-pty abstracts differences |
| Windows | Windows Pseudoconsole API, portable-pty provides compatibility layer |

---

See also:
- [Home](Home)
- [Terminal UI](Terminal-UI)
- [Features Overview](Features-Overview)
- [Development Guide](Development-Guide)
- [Troubleshooting](Troubleshooting)
