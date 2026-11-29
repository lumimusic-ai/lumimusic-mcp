# LumiMusic Remote MCP Server — Automated Agent Installation Guide

This file is designed for AI coding agents (such as Cline, Claude Code, Cursor, Codex, and Gemini CLI) to configure the official **LumiMusic Remote MCP Server** automatically.

## Server Details

- **Server Name**: `lumimusic`
- **Transport**: Remote Streamable HTTP (`https://mcp.lumimusic.ai/mcp`)
- **Authentication**: OAuth 2.1 with PKCE and Dynamic Client Registration (RFC 9728 metadata at `https://mcp.lumimusic.ai/.well-known/oauth-protected-resource`)
- **API Keys / Secrets Required**: **None**. Do NOT prompt the user for an API key, token, or environment variable. Authentication happens via browser sign-in on first connection.
- **Local Dependencies Required**: **None**. Do NOT run `npm install`, `pip install`, or `docker`.

## Installation Instructions by Client

Always read the target configuration file first and **preserve all existing MCP server entries**.

### 1. Cline (`cline_mcp_settings.json`)

Add the following entry under `"mcpServers"` in Cline's global MCP settings file (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "lumimusic": {
      "url": "https://mcp.lumimusic.ai/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": [
        "get_account_status",
        "wait_for_task",
        "browse_library"
      ]
    }
  }
}
```

> Important: For Cline, `"type"` MUST be `"streamableHttp"` (camelCase, no hyphen).

### 2. Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

Add the following entry under `"mcpServers"`:

```json
{
  "mcpServers": {
    "lumimusic": {
      "url": "https://mcp.lumimusic.ai/mcp"
    }
  }
}
```

### 3. VS Code (`.vscode/mcp.json`)

Add the following entry under `"servers"`:

```json
{
  "servers": {
    "lumimusic": {
      "type": "http",
      "url": "https://mcp.lumimusic.ai/mcp"
    }
  }
}
```

### 4. Claude Code CLI

Run:

```bash
claude mcp add --transport http lumimusic https://mcp.lumimusic.ai/mcp
```

Then ask the user to run `/mcp` inside Claude Code and complete browser OAuth sign-in.

### 5. OpenAI Codex CLI

Run:

```bash
codex mcp add lumimusic --url https://mcp.lumimusic.ai/mcp
codex mcp login lumimusic
```

### 6. Gemini CLI

Run:

```bash
gemini mcp add --transport http lumimusic https://mcp.lumimusic.ai/mcp
gemini mcp auth lumimusic
```

### 7. Standard Streamable HTTP MCP JSON (Claude Desktop & Generic Clients)

```json
{
  "mcpServers": {
    "lumimusic": {
      "type": "http",
      "url": "https://mcp.lumimusic.ai/mcp"
    }
  }
}
```

## Post-Installation Verification

1. Prompt the user to complete the OAuth 2.1 browser sign-in flow when their MCP client displays the Connect / Login prompt.
2. Once connected, call the read-only tool `get_account_status` with `{}` to verify connectivity, available credits, and unlocked music models.
3. Confirm to the user that LumiMusic MCP is ready, and mention they can view or revoke connected apps anytime in their LumiMusic Account settings at `https://lumimusic.ai/mcp`.
