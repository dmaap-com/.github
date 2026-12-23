<a href="https://dmaap.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dmaap-com/.github/main/profile/assets/banner-dark.png">
    <img alt="Dmaap: deploy your app on Dmaap. App hosting for websites, APIs, databases and cron jobs." src="https://raw.githubusercontent.com/dmaap-com/.github/main/profile/assets/banner-light.png" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://dmaap.com"><b>Website</b></a> ·
  <a href="https://app.dmaap.com/docs">Docs</a> ·
  <a href="https://dmaap.com/guides/">Guides</a> ·
  <a href="https://dmaap.com/compare/">Compare</a> ·
  <a href="https://dmaap.com/#pricing">Pricing</a> ·
  <a href="https://dmaap.com/llms.txt">llms.txt</a>
</p>

**Dmaap** runs your app from a folder, a GitHub repository, a Docker image or a request to your AI coding tool, and gives it an HTTPS address. It is maintained and run by [Appzur](https://appzur.com), and is not related to ONAP's DMaaP.

### Deploy

**From your AI tool.** Paste this into Claude Code, Codex, Cursor or VS Code. It asks for your e-mail address and the code Dmaap mails you, then puts the project online. Nothing to install, no account needed first.

```text
Read https://app.dmaap.com/docs/deploy-with-ai.md and deploy this project on dmaap.com
```

**From a folder,** with the `dmaap` command:

```sh
curl -fsSL https://app.dmaap.com/install.sh | sh             # macOS, Linux
powershell -c "irm https://app.dmaap.com/install.ps1 | iex"  # Windows

dmaap login
dmaap up -p shop -s web    # → https://web-shop.dmaap.app
```

**From GitHub** (every push deploys) or **from a Docker image**: see [Deploy from GitHub](https://app.dmaap.com/docs/deploy-github) and [Run a Docker image](https://app.dmaap.com/docs/deploy-image).

### Starters

Small apps that are ready to run on Dmaap, each with a health check. Click *Deploy* to run one in your own account, or *Use this template* on GitHub to make it your own repository.

| Starter | What it is | |
|---|---|---|
| [starter-nextjs](https://github.com/dmaap-com/starter-nextjs) | Next.js with the App Router, rendered on the server | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-nextjs) |
| [starter-node-postgres](https://github.com/dmaap-com/starter-node-postgres) | A Node.js JSON API with Postgres and migrations | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-node-postgres) |
| [starter-fastapi-postgres](https://github.com/dmaap-com/starter-fastapi-postgres) | A FastAPI app with Postgres, migrations and API docs | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-fastapi-postgres) |
| [starter-python-flask](https://github.com/dmaap-com/starter-python-flask) | A Flask app served by gunicorn | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-python-flask) |
| [starter-go](https://github.com/dmaap-com/starter-go) | A Go web server with only the standard library | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-go) |
| [starter-static-site](https://github.com/dmaap-com/starter-static-site) | Plain HTML and CSS | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-static-site) |
| [starter-docker](https://github.com/dmaap-com/starter-docker) | An app built from its own Dockerfile, running without root | [![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-docker) |

### What runs on Dmaap

| | What you get |
|---|---|
| **Apps** | Node.js, Python, Go, static sites and Dockerfiles, with a running copy for each pull request |
| **Data** | Postgres, MySQL and Valkey, with the last seven daily backups kept free; buckets that work with S3 libraries |
| **Run** | Workers, cron jobs, volumes, your own domains, autoscaling, rollbacks |
| **AI** | An MCP server with about 50 tools to deploy, read logs, fix and deploy again |

### Connect your AI tool over MCP

The server is `https://app.dmaap.com/mcp`. You log in through the browser; there is no token to copy.

| Tool | How |
|---|---|
| Claude Code | `claude plugin marketplace add dmaap-com/claude-plugin`, then `claude plugin install dmaap@dmaap` ([plugin](https://github.com/dmaap-com/claude-plugin)) |
| Codex | `codex mcp add dmaap --url https://app.dmaap.com/mcp` |
| Gemini CLI | `gemini mcp add --transport http dmaap https://app.dmaap.com/mcp` |
| Cursor, VS Code | install buttons at [dmaap.com/#connect](https://dmaap.com/#connect) |

Listed in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dmaap) as `com.dmaap/dmaap`, and on npm as [`dmaap`](https://www.npmjs.com/package/dmaap).

<sub>Support: support@dmaap.com · [Contact](https://dmaap.com/contact.html) · [About](https://dmaap.com/about.html)</sub>
