# Security & Privacy

Valdorian Desk is designed to be **local-first, private by default, and safe to inspect**.

## Key Controls

- **Zero Telemetry:** No analytics, crash reporters, or cloud accounts.
- **Strict Content Security Policy:** Enforced in `src-tauri/tauri.conf.json` (`default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'`).
- **Parameterized SQLite:** All queries in `core/src/db/` use bound parameters via `rusqlite`.
- **MCP Transport Hardening:**
  - Listens only on `127.0.0.1` and optionally one private RFC 6598 mesh VPN IP (Tailscale / NetBird) — never `0.0.0.0`.
  - Constant-time bearer comparison (`subtle::ConstantTimeEq`) and strict `Origin` header validation.
  - Quick Connect pairing codes (`/mcp/pair`) live only in RAM, expire after 5 minutes, self-destruct after 1 claim or 3 wrong guesses, and return `Cache-Control: no-store`.
  - Destructive MCP tools (board/column/card/event/draft/book/agent deletes) require explicit in-app user approval.
- **Safe Secret Files:** Peer gateway keys and MCP tokens are written atomically with `0600` permissions and symlink rejection.
- **Sanitized Diagnostics:** Diagnostics logs and issue reports scrub OS home paths, private/mesh IPs, URL credentials, auth headers, cookies, and token prefixes before copying.
- **Signed Releases:** Release artifacts are signed with Ed25519 and accompanied by `SHA256SUMS.txt`.

To report a vulnerability privately, use **GitHub Private Vulnerability Reporting** (see `SECURITY.md`).
