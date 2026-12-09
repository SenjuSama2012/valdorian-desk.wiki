# Hermes & Desk MCP Setup

Valdorian Desk uses a **two-way** integration with Hermes:

1. **Desk → Hermes (`:8642`):** Lets you chat with local or remote Hermes agents in Conclave and the Agent Drawer.
2. **Hermes → Desk (`:14210` Desk MCP):** Exposes 72 tools across Boards, Calendar, Focus, Writer, Library, and Conclave so your agents can read and act inside Valdorian Desk (with in-app approval dialogs before any delete).

---

## Part 1: Add Your Hermes Gateway (`:8642`)

1. Open **Settings → Hermes & Homelab**.
2. Add your gateway label and base URL (for example `http://127.0.0.1:8642` for this computer, or `http://<host>:8642` over Tailscale, NetBird, or LAN).
3. If the gateway requires authentication, paste its `API_SERVER_KEY` into the inline **Save Key & Re-probe** box. Keys are saved atomically with `0600` permissions.
4. Click **Add Default Agent** to add the gateway's default profile.
5. For additional named profiles on a remote gateway:
   - Click **Ask Agent for Slugs** to get a copyable comma-separated list of running profile slugs.
   - Paste one slug or a comma-separated list into **Verify & Add** to verify and add every reachable profile in one shot.

---

## Part 2: Connect Hermes to Desk MCP (`:14210`)

Open **Settings → Desk MCP** and follow the 3-step flow:

- **Same-machine Hermes (95% of users):**
  1. Leave Step 1 on `127.0.0.1:14210`.
  2. In Step 2 (**This computer**), click **Auto-Connect Local Hermes (1-Click)** — Valdorian Desk writes `mcp_servers.valdorian-desk` directly into `~/.hermes/config.yaml` with `0600` permissions.
  3. Reload/restart Hermes, then click **Step 3 · Test MCP in Agent Drawer**.
- **Remote Hermes (Tailscale / NetBird / Homelab):**
  1. In Step 1, click **Detect IP** to bind *this computer's* Tailscale or NetBird IP (`100.x.x.x`), then click **Save & Rebind**.
  2. In Step 2 (**Remote machine**), click **Quick Connect Remote Agent (5-Min Code)** and send the pre-filled prompt to your remote agent. Your agent claims the bearer token directly over your private mesh via `POST /mcp/pair`, saves it to `~/.hermes/.env` (`chmod 600`) without printing it, and reloads MCP.
  3. Click **Step 3 · Test MCP in Agent Drawer** to confirm your agent can list your boards.
