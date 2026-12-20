# Aturio Regional Law Readers (`llms-install.md`)

Aturio operates four **hosted remote Streamable HTTP MCP servers** for official legislation and court judgments across Southeast and South Asia:

- **Laws.sg (Singapore):** `https://laws.sg/mcp`
- **MyLaw.my (Malaysia):** `https://mylaw.my/mcp`
- **BruneiLaws (Brunei Darussalam):** `https://bruneilaws.com/mcp`
- **SriLaws (Sri Lanka):** `https://srilaws.com/mcp`

**Do NOT clone, build, or run a local server process.** Connect directly to the hosted HTTPS endpoint(s) for the jurisdiction(s) the user needs.

## Configuration (OAuth 2.1 — Streamable HTTP)

Add one or more countries to the client's MCP configuration file (for Cline: `cline_mcp_settings.json`; for generic MCP clients: `.mcp.json`):

```json
{
  "mcpServers": {
    "laws-sg": {
      "type": "streamableHttp",
      "url": "https://laws.sg/mcp",
      "disabled": false
    },
    "mylaw-my": {
      "type": "streamableHttp",
      "url": "https://mylaw.my/mcp",
      "disabled": false
    },
    "bruneilaws": {
      "type": "streamableHttp",
      "url": "https://bruneilaws.com/mcp",
      "disabled": false
    },
    "srilaws": {
      "type": "streamableHttp",
      "url": "https://srilaws.com/mcp",
      "disabled": false
    }
  }
}
```

When prompted, complete browser OAuth 2.1 sign-in (Dynamic Client Registration + PKCE `S256`) with a free account on the selected reader site.

## Verification

- **Laws.sg:** call `resolve_law` for `"Employment Act 1968"`
- **MyLaw.my:** call `resolve_law` for `"Akta Kerja 1955"`
- **BruneiLaws:** call `resolve_law` for `"Employment Act"`
- **SriLaws:** call `resolve_law` for `"Anti-Corruption Act 2023"`
