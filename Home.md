# Valdorian Desk Wiki

Welcome to the **Valdorian Desk** wiki — documentation for the local-first desktop workspace built with Tauri v2, Rust, SQLite, React, and TypeScript.

## Quick Links

- **[Hermes & Desk MCP Setup](Hermes-and-MCP-Setup)** — Connect local or remote Hermes gateways (`:8642`) and give agents access to Desk MCP (`:14210`).
- **[Architecture](Architecture)** — How `focus-core`, `src-tauri`, the React glass, and the embedded MCP server fit together.
- **[Security & Privacy](Security-and-Privacy)** — Threat model, CSP, atomic secret handling, and sanitized diagnostics.

## Core Principles

1. **Local-first by default:** Your SQLite database, notes, and reading annotations stay on your own machine.
2. **Two-way AI integration:** Talk *to* your Hermes agents over `:8642`, and let your agents read and act *inside* Valdorian Desk via the embedded Desk MCP server (`:14210`) with approval prompts before destructive actions.
3. **Zero lock-in:** Plain Markdown drafts, portable SQLite storage, and standard OpenAI-compatible + MCP protocols.
