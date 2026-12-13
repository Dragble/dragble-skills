---
name: dragble-mcp
description: Connect AI agents and coding IDEs (Claude Code, Cursor, OpenCode, Codex) or your own backend AI copilot to a live Dragble editor session via the Model Context Protocol (MCP). Covers the three-credential model, BYOI deterministic session IDs, SDK MCP methods, live pairing, backend orchestration, and troubleshooting.
license: MIT
metadata:
  author: dragble
  version: "1.0"
---

# Dragble MCP Server (Agentic Design Integration)

## Overview

The Dragble **MCP server** (`https://mcp.dragble.com/mcp`) exposes structured editor tools (`add_row`, `add_heading`, `add_paragraph`, `add_button`, `apply_palette`, `export_html`, `export_json`, etc.) over the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Instead of prompting an LLM to emit brittle 50 KB JSON, the AI calls validated tools that stream live onto the user's active Dragble canvas.

---

## Three-Credential Security Model

Dragble separates browser-safe editor access, backend orchestration, and third-party AI client pairing across three distinct keys:

| Credential | Where Configured | Sent By | Domain Check |
|---|---|---|---|
| `editorKey` (`db_*` / `ek_*` / `px_*`) | Frontend component/SDK init (`editorKey`) | Browser editor iframe | **Required** (allowed domains enforced) |
| `mcp_key` (`db_mcp_*`) | Backend environment variables | Your AI backend orchestrator | None (server credential) |
| `mcp_client_key` (`db_mcp_client_*`) | Local AI client / IDE config | Third-party MCP clients | None (pairing-scoped credential) |

**CRITICAL:** NEVER put `mcp_key` or `mcp_client_key` in browser/frontend code. Browser code only uses `editorKey` and a session identifier (`id`).

---

## Enabling MCP in the SDK

MCP is **enabled by default** on Starter plans and above (`core.mcp` feature enabled). Use `editorVersion: "latest"` (the default) when mounting the editor. You can explicitly disable MCP for specific embeds:

```tsx
// Enabled by default on Starter+ plans
<DragbleEditor editorKey="db_your_editor_key" />

// Explicit opt-out for embeds that should not allow MCP
<DragbleEditor
  editorKey="db_your_editor_key"
  options={{ features: { mcp: false } }}
/>
```

```js
// Vanilla JS opt-out
dragble.init({
  containerId: "editor-container",
  editorKey: "db_your_editor_key",
  options: { features: { mcp: false } },
});
```

---

## Bring Your Own ID (BYOI) Session IDs

MCP requires a deterministic session `id` provided by your app so sessions survive browser refreshes, tab switches, and server restarts.

- **Pattern:** `/^[a-zA-Z0-9_-]{8,128}$/`
- **8–128 characters**, only `a-z`, `A-Z`, `0-9`, `-`, `_` (no spaces, `/`, `@`, or `.`).
- **Recommended:** Derive deterministically from domain entities (e.g. `` `user-${userId}-doc-${docId}` `` or `` `workspace_${orgId}_tpl_${tplId}` ``), not `crypto.randomUUID()`, so the same user opening the same document resumes the same AI session.

---

## SDK MCP Methods Reference

All MCP methods are available on the SDK instance after `editor:ready` (via `editorRef.current.editor` in React, component ref in Vue/Angular, or global `dragble` in Vanilla JS):

```ts
// Join or create/resume a live MCP session (for backend-orchestrated copilots)
await editor.joinMCP({ id: `user-${userId}-doc-${docId}` });
// Returns: { sessionId: string; resumed?: boolean }

// Join an MCP session AND generate/fetch its 8-digit pairing code in one step
await editor.startMCPPairing({ id: `user-${userId}-doc-${docId}` });
// Returns: { sessionId: string; resumed?: boolean; code: string; expiresAt: number }

// Generate or retrieve the current 8-digit pairing code for an active MCP session
const { code, expiresAt } = await editor.getPairingCode();

// Revoke the active pairing code without tearing down the MCP session
const { revoked } = await editor.endPairing();

// Disconnect the live editor from the MCP session
const { destroyed } = await editor.disconnectMCP();

// Inspect current MCP pairing/session state
const status = await editor.getMCPStatus();
// Returns: { paired: true; sessionId: string; mcpServerUrl: string } | { paired: false; reason?: string }

// Subscribe to live MCP tool execution events in the editor (returns unsubscribe function)
const unsubscribe = editor.onAIToolFired((event) => {
  console.log("AI tool fired:", event.kind, event.args);
});
```

---

## Pattern A — End-User AI Client Pairing (IDE / Chat Clients)

Let end-users connect Claude Code, Cursor, OpenCode, Codex, or custom MCP clients directly to their live editor using an 8-digit pairing code:

### 1. Frontend: Start Pairing & Show Code

```tsx
const startAI = async () => {
  const editor = editorRef.current?.editor;
  if (!editor) return;

  const { sessionId, code } = await editor.startMCPPairing({
    id: `user-${currentUser.id}-doc-${templateId}`,
  });

  setPairingInfo({ sessionId, code });
};
```

Show the user a copyable prompt containing their code:

```text
Connect with Dragble MCP using pairing code 47289153
```

*(Clients that expose explicit tool invocation can also run `pair_with_editor` with `{ "code": "47289153" }`.)*

### 2. AI Client Configurations

All third-party clients connect via Streamable HTTP to `https://mcp.dragble.com/mcp` with `X-API-Key: <db_mcp_client_...>`:

**Claude Code (CLI):**
```bash
claude mcp add dragble --transport http \
  --url https://mcp.dragble.com/mcp \
  --header "X-API-Key: db_mcp_client_your_key"
```

**Cursor (`~/.cursor/mcp.json`):**
```json
{
  "mcpServers": {
    "dragble": {
      "url": "https://mcp.dragble.com/mcp",
      "headers": {
        "X-API-Key": "db_mcp_client_your_key"
      }
    }
  }
}
```

**OpenCode (`~/.config/opencode/opencode.json`):**
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "dragble": {
      "type": "remote",
      "url": "https://mcp.dragble.com/mcp",
      "headers": {
        "X-API-Key": "db_mcp_client_your_key"
      },
      "enabled": true
    }
  }
}
```

**Codex (`~/.codex/config.toml`):**
```toml
[mcp_servers.dragble]
transport = "http"
url = "https://mcp.dragble.com/mcp"

[mcp_servers.dragble.headers]
"X-API-Key" = "db_mcp_client_your_key"
```

---

## Pattern B — Backend-Managed AI Copilot (No Pairing Codes)

For an in-app AI copilot where **your backend** owns the LLM key and drives tool calls directly onto the user's canvas:

### 1. Frontend Connects Editor & Sends `sessionId` to Backend

```ts
const { sessionId } = await editor.joinMCP({
  id: `user-${userId}-doc-${documentId}`,
});

// Send your prompt + sessionId to your backend copilot endpoint
await fetch("/api/copilot", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ sessionId, prompt: userPrompt }),
});
```

### 2. Backend Connects to Dragble MCP with `DRAGBLE_MCP_KEY`

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://mcp.dragble.com/mcp"),
  {
    requestInit: {
      headers: { "X-API-Key": process.env.DRAGBLE_MCP_KEY! }, // db_mcp_...
    },
  },
);

const mcpClient = new Client(
  { name: "your-app-copilot", version: "1.0.0" },
  { capabilities: {} },
);
await mcpClient.connect(transport);

// Execute structured design tools against the live editor sessionId
await mcpClient.callTool({
  name: "add_row_with_contents",
  arguments: {
    sessionId,
    cells: [100],
    contents: [
      { type: "heading", values: { text: "Monthly Update", headingType: "h1" } },
      { type: "paragraph", values: { text: "<p>Here is what launched this month.</p>" } },
      { type: "button", values: { text: "Read More", href: "https://example.com" } },
    ],
  },
});
```

### 3. Force-Destroy a Session from Your Backend

To immediately revoke an active session (e.g., user logout, subscription ended, or document closed):

```bash
curl -X DELETE https://mcp.dragble.com/sessions/$SESSION_ID \
  -H "X-API-Key: $DRAGBLE_MCP_KEY"
```

---

## Core MCP Tool Categories

- **Session & batching:** `pair_with_editor`, `begin_batch`, `commit_batch`, `rollback_batch` (`create_session` and `destroy_session` are backend `mcp_key` only)
- **Layout:** `add_row`, `update_row`, `delete_row`, `move_row`, `duplicate_row`, `get_rows`, `get_row_info`, `set_column_layout`, `get_columns`, `update_column`
- **Content blocks:** `add_heading`, `add_paragraph`, `add_button`, `add_image`, `add_divider`, `add_spacer`, `add_menu`, `add_social`, `add_html`, `add_video`, `add_table`, `add_timer`, `add_form`, `add_carousel` + corresponding `update_*` and `delete_content` / `move_content` / `duplicate_content` / `reorder_content`
- **Body & bulk styling:** `update_body`, `get_body`, `add_row_with_contents`, `bulk_update_style`, `apply_palette`, `apply_typography`, `add_preset_section`, `search_preset_sections`, `apply_mobile_overrides`
- **Inspect & export:** `get_session_readiness`, `get_stats`, `get_condensed`, `get_content_hierarchy`, `validate`, `analyze_design`, `template_readiness_report`, `export_html`, `export_json`, `export_section_html`, `export_element_html`

---

## Rules & Troubleshooting

### One Controller Per Session
Each session locks on first tool call to either `"backend"` (`mcp_key`) or `"paired_client"` (`mcp_client_key`). A backend session rejects pairing codes with `SESSION_CONTROLLED_BY_BACKEND`, and vice versa, preventing two AI sources from overwriting each other.

### Common Error Codes

| Code | Cause & Fix |
|---|---|
| `MCP_NOT_AVAILABLE_ON_PLAN` | Project plan does not include MCP (requires Starter plan or higher). |
| `MCP_DISABLED_BY_SDK` | SDK mounted with `options: { features: { mcp: false } }`. Remove or set to `true`. |
| `INVALID_MCP_SESSION_ID` | Session `id` does not match `/^[a-zA-Z0-9_-]{8,128}$/`. Avoid spaces, `@`, `.`, `/` or IDs under 8 chars. |
| `MCP_KEY_REQUIRED` | Wrong credential passed to MCP endpoint. Use `db_mcp_client_*` for AI clients or `db_mcp_*` for backend orchestrators (never `editor_key`). |
| `SESSION_CONTROLLED_BY_BACKEND` | Session is already driven by your backend `mcp_key`; pairing clients cannot attach to it. |
