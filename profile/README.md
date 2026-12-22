## Dmaap: app hosting for websites, APIs, databases and cron jobs

[Dmaap](https://dmaap.com) runs your app from a folder, a GitHub repository, a Docker image or a request to your AI coding tool, and gives it an HTTPS address.

- **Deploy** Node.js, Python, Go, static sites and Dockerfiles, with deploys on every `git push`
- **Data:** Postgres, MySQL and Valkey, with backups
- **Run:** workers, cron jobs, volumes, your own domains, scaling
- **From your AI:** an MCP server at `https://app.dmaap.com/mcp` with about 50 tools to deploy, read logs, fix and redeploy

### Get started

```sh
# macOS or Linux
curl -fsSL https://app.dmaap.com/install.sh | sh
# Windows
powershell -c "irm https://app.dmaap.com/install.ps1 | iex"

dmaap login
dmaap up
```

### Connect your AI tool

| Tool | How |
|---|---|
| Claude Code | `claude plugin marketplace add dmaap-com/claude-plugin` then `claude plugin install dmaap@dmaap` ([plugin](https://github.com/dmaap-com/claude-plugin)) |
| Codex | `codex mcp add dmaap --url https://app.dmaap.com/mcp` |
| Gemini CLI | `gemini mcp add --transport http dmaap https://app.dmaap.com/mcp` |
| Cursor, VS Code | install buttons at [dmaap.com/#connect](https://dmaap.com/#connect) |

Also listed in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dmaap) as `com.dmaap/dmaap`, and on npm as [`dmaap`](https://www.npmjs.com/package/dmaap).

### Links

[Website](https://dmaap.com) · [Docs](https://app.dmaap.com/docs) · [Guides](https://dmaap.com/guides/) · [Compare](https://dmaap.com/compare/) · [llms.txt](https://dmaap.com/llms.txt) · Support: support@appzur.com

Dmaap is maintained and run by [Appzur](https://appzur.com). It is not related to ONAP's DMaaP (Data Movement as a Platform).
