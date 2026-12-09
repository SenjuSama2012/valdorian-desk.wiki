# Architecture

Valdorian Desk is organized into three clear layers:

```text
React + TypeScript + Tailwind v4 ("Glass")
   │  Typed DeskClient adapter (tauriAdapter / previewAdapter)
   ▼
Tauri v2 Host (src-tauri/)
   ├── Tauri IPC commands (boards, calendar, focus, lyceum, library, conclave, system)
   ├── Hermes streaming client (:8642 SSE + reasoning + tool calls)
   └── Embedded Desk MCP server (:14210, 72 tools + approval queue + Quick Connect /mcp/pair)
   ▼
Rust Core Store (core/)
   └── Local SQLite (focus.db) with parameterized queries & migrations
```

## Rooms

- **Home (`Aegis`):** Cross-room daily summary, priority cards, agenda, and quick capture.
- **Focus (`Vigil`):** Pomodoro / deep-work timer, daily lines, ambient soundscape mixer, and MPRIS2 media controls.
- **Boards (`Strategium`):** Multi-board kanban with columns, swimlanes, recurrence, reminders, and card history.
- **Lyceum (`Scriptorium`):** CodeMirror 6 Markdown studio with mountable local vaults and lossless YAML frontmatter.
- **Library (`Athenaeum`):** Local EPUB/PDF/Markdown bookshelf, optional Calibre-Web view, and Adler analytical study rail.
- **Conclave (`Chat`) & Agent Drawer:** Multi-agent rooms, live reasoning stream, tool pills, and per-room context handoffs.
