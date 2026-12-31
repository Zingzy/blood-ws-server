# blood-ws-server

Zero-dependency HTTP/1.1 and RFC 6455 WebSocket server written in pure Blood `v0.0.28`. Extracted from [rhage](https://github.com/Zingzy/rhage).

## What it includes

- **RFC 6455 WebSocket state machine (`src/ws.blood`).** Sans-I/O protocol implementation with zero host capabilities. Validates upgrade headers and `Sec-WebSocket-Key`, masks and unmasks frames, reassembles fragmented messages with interleaved control frames, validates UTF-8 on text frames and close reasons, enforces frame and message size limits, auto-replies to pings, and handles close handshakes.
- **Hardened HTTP/1.1 parser and router (`src/http_router.blood`).** Rejects `Transfer-Encoding` with `501 Not Implemented`, rejects duplicate or malformed `Content-Length`, whitespace in header names, bare LF, and control bytes in request or header lines. Supports pipelined HTTP/1.1 keep-alive (up to 16 requests per poll step), CORS preflight, health checks, static assets, and WebSocket upgrade dispatch.
- **Constant-time token authentication (`src/auth.blood`).** Hashes tokens with SHA-256 and compares digests in constant time. Accepts tokens via `?token=`, `Authorization: Bearer`, or `HttpOnly` session cookies (`SameSite=Lax` over HTTP, `SameSite=None; Secure` over TLS or `X-Forwarded-Proto: https`). Checks `Origin` against `Host` on cookie-authenticated WebSocket upgrades and mutating routes to block cross-site WebSocket hijacking and CSRF.
- **Non-blocking concurrent TCP server (`src/tcp_server.blood`).** Drives accepted sockets through `std.sys.Poll` (kqueue on macOS, epoll on Linux) with monotonic 64-bit poll tokens so closed file descriptors cannot collide with reused ones. Enforces connection limits (`max_conns`), idle HTTP connection reaping (`idle_timeout_ns`, default 30s), and per-connection write backpressure and outbox caps (`max_outbox_bytes`, default 8 MiB).

## Requirements

- Blood `v0.0.28` (`blood --version`)

## Quickstart

Check, lint, and run all unit and loopback TCP/WebSocket tests:

```sh
blood check --all-errors
blood lint
blood test
```

### Embedding in a Blood package

Bind a non-blocking server on `127.0.0.1:8080` with token authentication and WebSocket echo enabled:

```blood
namespace my_app.main

pub fn run() -> std.sys.IoError needs { std.sys.Net, std.sys.Poll, std.sys.Random } fails { std.sys.IoError, std.os.Errno } {
    let token = blood_ws_server.auth.generate_token()?
    let auth = blood_ws_server.auth.TokenAuth.new(token)
    let state = blood_ws_server.http_router.ServerState.new()
    let cfg = blood_ws_server.tcp_server.TcpServerConfig { echo_ws: true }

    let srv = blood_ws_server.tcp_server.TcpServer.bind(
        std.sys.Ipv4Addr.LOCALHOST,
        8080,
        auth,
        state,
        cfg,
    )?
    srv.serve()
}
```

Or step the event loop manually with `srv.step(.Some(10_000_000))?`, inspect `srv.drain_events()`, and push frames with `srv.send_ws_text(fd, msg)`, `srv.send_ws_binary(fd, data)`, or `srv.broadcast_ws_binary(data)`.

## Layout

| File | Role |
| --- | --- |
| `src/ws.blood` | Sans-I/O RFC 6455 handshake, framing, fragmentation, and close state machine |
| `src/auth.blood` | Token generation, SHA-256 constant-time verification, cookies, and same-origin checks |
| `src/http_router.blood` | Strict HTTP/1.1 parser, response encoder, CORS preflight, and route dispatch |
| `src/tcp_server.blood` | Non-blocking `std.sys.Poll` TCP server, pipelined keep-alive, idle reaper, and outbox cap |
| `src/assets.blood` | Minimal embedded static asset stub (`/` and `/client.js`) |
| `src/*_tests.blood` | Protocol unit tests and live loopback TCP/WebSocket integration tests |

## License

MIT. See [LICENSE](LICENSE).
