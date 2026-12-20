# Aturio Readers — Regional Law MCPs & Plugins

Hosted Streamable HTTP MCP servers (OAuth 2.1, free account) and Claude Code / Gemini CLI plugins for official legislation and court judgments across Singapore, Malaysia, Brunei Darussalam, and Sri Lanka.

Select one country in the `aturio-readers` marketplace. Read its README and privacy policy before connecting. Sign in through that site's consent screen. Review the source links returned by the tools.

## Regional Servers

| Jurisdiction | Hosted MCP Endpoint | Links & One-Click Install | Privacy & Support |
|---|---|---|---|
| [Laws.sg — Singapore Law](laws-sg/README.md) | `https://laws.sg/mcp` | [Website](https://laws.sg) · [Setup](https://laws.sg/legal-ai) · [Glama](https://glama.ai/mcp/connectors/io.github.Aturio/laws-sg) · [Add to Kiro](https://kiro.dev/launch/mcp/add?name=laws-sg&config=%7B%22url%22%3A%22https%3A%2F%2Flaws.sg%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) | [Privacy](https://laws.sg/privacy) · [Contact](https://laws.sg/contact) |
| [MyLaw.my — Malaysia Law](mylaw-my/README.md) | `https://mylaw.my/mcp` | [Website](https://mylaw.my) · [Setup](https://mylaw.my/legal-ai) · [Glama](https://glama.ai/mcp/connectors/io.github.Aturio/mylaw-my) · [Add to Kiro](https://kiro.dev/launch/mcp/add?name=mylaw-my&config=%7B%22url%22%3A%22https%3A%2F%2Fmylaw.my%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) | [Privacy](https://mylaw.my/privacy) · [Contact](https://mylaw.my/contact) |
| [BruneiLaws — Brunei Law](bruneilaws/README.md) | `https://bruneilaws.com/mcp` | [Website](https://bruneilaws.com) · [Setup](https://bruneilaws.com/legal-ai) · [Glama](https://glama.ai/mcp/connectors/io.github.Aturio/bruneilaws) · [Add to Kiro](https://kiro.dev/launch/mcp/add?name=bruneilaws&config=%7B%22url%22%3A%22https%3A%2F%2Fbruneilaws.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) | [Privacy](https://bruneilaws.com/privacy) · [Contact](https://bruneilaws.com/contact) |
| [SriLaws — Sri Lanka Law](srilaws/README.md) | `https://srilaws.com/mcp` | [Website](https://srilaws.com) · [Setup](https://srilaws.com/legal-ai) · [Glama](https://glama.ai/mcp/connectors/io.github.Aturio/srilaws) · [Add to Kiro](https://kiro.dev/launch/mcp/add?name=srilaws&config=%7B%22url%22%3A%22https%3A%2F%2Fsrilaws.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) | [Privacy](https://srilaws.com/privacy) · [Contact](https://srilaws.com/contact) |

*(For Indonesian legislation and Constitutional Court decisions, see [Aturio/pasal-id-mcp](https://github.com/Aturio/pasal-id-mcp).)*

## Connect

### Claude Code (Marketplace Plugins)

```text
/plugin marketplace add Aturio/aturio-readers
/plugin install laws-sg@aturio-readers
/plugin install mylaw-my@aturio-readers
/plugin install bruneilaws@aturio-readers
/plugin install srilaws@aturio-readers
```

### Gemini CLI (Extension)

```bash
gemini extensions install https://github.com/Aturio/aturio-readers
```

Then run `/mcp auth laws-sg` (or `mylaw-my`, `bruneilaws`, `srilaws`) to sign in with a free account.

### Cline & Generic MCP Clients

See [`llms-install.md`](llms-install.md) for Streamable HTTP JSON configuration snippets.

## Support & License

- Support: [halo@pasal.id](mailto:halo@pasal.id) or each country reader's contact page above.
- Privacy Policies: [laws.sg/privacy](https://laws.sg/privacy) · [mylaw.my/privacy](https://mylaw.my/privacy) · [bruneilaws.com/privacy](https://bruneilaws.com/privacy) · [srilaws.com/privacy](https://srilaws.com/privacy)
- License: [AGPL-3.0](LICENSE) · Built by [Aturio](https://aturio.ai)
