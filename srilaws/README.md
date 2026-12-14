# srilaws plugin · 0.1.4

Research Sri Lanka law with provisions and source links. Bundled skills:
`research-sri-lanka-law`, `verify-sri-lanka-citation`, `check-sri-lanka-law-changes`.

MCP address: `https://srilaws.com/mcp` (Streamable HTTP, OAuth).
Sign in with your free srilaws account in the browser and choose Allow. Each
connection is scoped to this site. Disconnect in srilaws's Settings → Connected AI.
No API key or shared credential is included or needed.

## ChatGPT connector

On chatgpt.com open Plugins → plus → Add custom MCP server. Enter srilaws and
`https://srilaws.com/mcp`, keep OAuth authentication, and choose Create as a plugin.
Finish sign-in, select the connection in a new question, and try:

> Find Sri Lanka's Anti-Corruption Act and read its contents, noting translation and status limits.

Account and workspace policies determine availability. This connector makes the
server's tools available; it does not install the skill files in this archive.

## ChatGPT plugin package

The `*-chatgpt-0.1.4.zip` is a portable Agent Plugins package with root
`plugin.json`, `mcp.json`, skills and the site's existing brand icon. It is for
supported local plugin tooling and OpenAI's plugin submission flow. For public
distribution, create a remote MCP submission with this endpoint and include the
skills in that draft. There is no public directory listing or approval yet.
Do not assume every ChatGPT surface accepts a ZIP import; use the connector
steps above wherever custom MCP connections are available.

## Claude connector

In Claude open Customize → Connectors → Add → Add custom connector. Name it
srilaws, enter `https://srilaws.com/mcp`, add it, then Connect and finish OAuth.
Enable it through the question's plus menu → Connectors. Team and Enterprise
workspaces may require an owner to add it first.

## Claude plugin and Claude Code

Use `*-claude-0.1.4.zip` with Claude's custom plugin upload where available.
For Claude Code, extract the archive and load the directory:

```sh
unzip srilaws-claude-0.1.4.zip -d srilaws
claude --plugin-dir ./srilaws
```

Run `/mcp` inside Claude Code and authenticate `srilaws-plugin` if prompted.
Invoke `/srilaws:research-sri-lanka-law` with your question. The portable manifest is not
Claude's manifest: the Claude ZIP has `.claude-plugin/plugin.json` and `.mcp.json`
with `type: "http"`. No local server, Node dependency or shell hook is required.

For a persistent install, open the extracted marketplace directory containing
`.claude-plugin/marketplace.json` and run these commands.

```sh
claude plugin marketplace add .
claude plugin install srilaws@aturio-readers
```

This installs the selected country from your local marketplace.
Avoid enabling a duplicate standalone connection during plugin acceptance tests.

## Coverage and verification

Sri Lanka legislation in the official English translation. Preserve the translation and authoritative-language notices returned with each provision. Corpus status is unverified: do not infer that a law is currently in force. Sri Lankan judgments are available only in the signed-in reader and are excluded from these AI tools; do not retrieve them through another tool or derive an answer from them.

Research tools read the corpus. `send_feedback`, when advertised, submits a report
only when you ask for one. No tool can edit legislation. Search results and
recorded changes cannot certify complete coverage or historical consolidation.
Information, not legal advice.

Package validation and connector discovery checks do not prove host acceptance.
Before publishing, install this exact version in each target host, finish OAuth,
run the positive and negative cases in `review-cases.json`, check the source links,
and record the host/version, results and any failures. Keep a real demonstration
recording and private reviewer credentials outside the package.

## Platform references

Documentation checked 2026-10-13:
- [OpenAI packaging](https://developers.openai.com/plugins/build/plugins)
- [ChatGPT connection](https://developers.openai.com/plugins/deploy/connect-chatgpt)
- [OpenAI remote MCP submission](https://developers.openai.com/plugins/guides/submit-claude-plugin)
- [Claude connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Claude plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Claude Code manifest](https://code.claude.com/docs/en/plugins-reference)
