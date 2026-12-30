# Octoparse MCP Server

[![Octoparse](https://img.shields.io/badge/Octoparse-Official%20Website-0055FF?style=flat-square)](https://www.octoparse.com/)
[![Docs](https://img.shields.io/badge/Docs-MCP%20Guide-00A870?style=flat-square)](https://docs.octoparse.com/en/mcp)
[![MCP](https://img.shields.io/badge/MCP-17_tools-6E40C9?style=flat-square)](https://docs.octoparse.com/en/mcp)

[English](README.md) | [日本語](README-ja.md)

Octoparse MCP Server connects MCP-compatible AI agents and clients to Octoparse Cloud over Streamable HTTP. Agents can search and run 680+ maintained templates in the Template Gallery, build or run custom scrapers in plain language with Cloud Agent (Quick Run and Build & Run), manage existing tasks and recurring schedules, inspect logs and page screenshots, and export structured data.

Using a coding agent (Claude Code, Cursor, Codex, Antigravity, Gemini CLI, VS Code, Windsurf, or OpenClaw)? Install the official Agent Skills for built-in template routing, paid-proxy consent, diagnostics, and guided MCP setup:

```bash
npx skills add octoparse/agent-skills
```

## Hosted server

Use the hosted Streamable HTTP endpoint:

```text
https://mcp.octoparse.com
```

- **Transport:** Streamable HTTP (stateful session management via `Mcp-Session-Id`).
- **Rate limit:** 300 requests per minute across both OAuth 2.1 and API key authentication.
- **Data Hub Apps:** Pay-per-use Data Hub Apps run on a separate Data Hub MCP endpoint (`https://mcp-v2.octoparse.com`); see [Data Hub MCP capabilities](https://docs.octoparse.com/en/datahub/mcp-capabilities).

## Authentication

The hosted server supports two official authentication methods:

- **OAuth 2.1 (recommended for interactive clients):** Browser-based sign-in supporting RFC 9728 Protected Resource Metadata, Dynamic Client Registration (DCR), PKCE (`S256`), and Client ID Metadata Document (CIMD). No API key required.
- **API key (recommended for headless, CLI, and automated setups):** Uses the same `op_sk_...` API key as Octoparse API v2, sent in the **`Authorization: Bearer YOUR_API_KEY`** header (not `x-api-key`). Generate keys in the [Octoparse API Keys console](https://www.octoparse.com/console/open-platform/api-keys).

Keep API keys and OAuth tokens out of Git, logs, screenshots, and public issues.

## Quick start

### Claude Code

```bash
claude mcp add --transport http octoparse https://mcp.octoparse.com
```

Run `/mcp` in Claude Code and select **octoparse** to sign in with OAuth 2.1, or pass `--header "Authorization: Bearer YOUR_API_KEY"` for API key authentication.

### Codex

```bash
codex mcp add octoparse --url https://mcp.octoparse.com
codex mcp login octoparse
```

Or pass `--bearer-token-env-var OCTOPARSE_API_KEY` on `codex mcp add`.

### Generic Streamable HTTP JSON config (Cursor, Antigravity, Windsurf, Gemini CLI, Cline)

```json
{
  "mcpServers": {
    "octoparse": {
      "type": "http",
      "url": "https://mcp.octoparse.com",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Omit `"headers"` to sign in with OAuth 2.1. VS Code uses `"servers"` instead of `"mcpServers"`.

### Web and mobile apps (ChatGPT, Gemini, Claude, Grok)

Add `https://mcp.octoparse.com` as a custom remote MCP server URL and sign in via OAuth 2.1:

- **ChatGPT:** Plugins, Add, Add custom MCP server
- **Gemini:** Customize, Connectors, + Custom, Cloud MCP
- **Claude:** Settings, Connectors, Add Connector
- **Grok:** Connect Apps (`grok.com/connectors`), Add a custom connector

Full per-client instructions (including OpenClaw, VS Code, Cursor one-click install, and custom Python/TypeScript SDKs) live at [docs.octoparse.com/en/mcp](https://docs.octoparse.com/en/mcp).

## Tools (17 tools on the hosted server)

The hosted server at `https://mcp.octoparse.com` exposes 17 tools across four domains:

### Templates (3 tools)

| Tool | Purpose |
|---|---|
| `search_templates` | Semantic search across 680+ maintained templates in the Template Gallery. |
| `get_template` | Fetch a template's live slug (`templateName`), `inputSchema`, `sourceTree`, `executionMode`, and `pricing`. |
| `create_template_scraper` | Validate parameters, create a cloud scraper from a template, and start extraction (24-hour idempotency). |

### Cloud Agent (5 tools)

| Tool | Purpose |
|---|---|
| `create_agent_scraper` | **Build & Run:** generate a reusable, schedulable Python cloud scraper from a plain-language prompt. |
| `create_agent_data_task` | **Quick Run:** collect a one-off structured dataset in Octoparse Cloud without saving a reusable scraper. |
| `send_agent_message` | Answer Cloud Agent prompts, steer collection, feed diagnostic fixes back to an `agent_scraper`, or resume after failure. |
| `get_agent_progress` | Poll Cloud Agent progress, messages, and completion status with cursor pagination (`after`). |
| `cancel_agent_run` | Cancel an active Cloud Agent execution and clear queued messages. |

### Tasks and cloud runs (8 tools)

| Tool | Purpose |
|---|---|
| `list_tasks` | List all tasks on the account (`template_scraper`, `custom_scraper` from Octoparse Desktop, `agent_scraper`, and `agent_data_task`). |
| `get_scraper` | Read a scraper's configuration, schedule settings, `timeZoneOffset`, and Python `inputSchema`. |
| `update_scraper` | Configure `OneTime` or `Recurring` cloud schedules (Standard plan and above), cloud settings, or Python `agent_scraper` inputs. |
| `start_cloud_run` | Start a cloud run for an existing scraper. |
| `stop_cloud_run` | Stop an active cloud run. |
| `list_cloud_runs` | Inspect cloud run history, status, `lotNo`, and saved row counts. |
| `list_cloud_run_subtasks` | List subtasks and per-subtask status for a cloud run. |
| `get_cloud_run_diagnostics` | Read subtask execution logs and up to 10 page screenshots to diagnose 0-row or failing runs. |

### Data and export (1 tool)

| Tool | Purpose |
|---|---|
| `get_data` | Read paginated rows inline (`offset`, `size`) or generate asynchronous downloadable exports in `Excel`, `CSV`, `JSON`, `XML`, or `HTML`. |

Full tool reference: [docs.octoparse.com/en/mcp](https://docs.octoparse.com/en/mcp).

## Scope and limits

Octoparse MCP Server can:

- Search, inspect live schemas, and run cloud-capable templates from the Template Gallery.
- Build reusable custom scrapers (`agent_scraper`) or run one-off extraction (`agent_data_task`) in plain language via Cloud Agent.
- List, schedule (Standard plan and above), start, stop, diagnose, and export existing cloud-capable tasks, including tasks built in Octoparse Desktop.
- Return inline row previews and async exports in 5 formats (`Excel`, `CSV`, `JSON`, `XML`, `HTML`).

It does not:

- Run local-only Desktop templates (`executionMode: ["Local"]`) or legacy Browser Use tasks.
- Edit step-by-step Octoparse Desktop (`Xoml`) visual workflow actions directly.
- Delete tasks, manage task groups, or modify account billing and plan settings.

Any Octoparse account can connect, Free included:

- **Free ($0):** 2,000 monthly rows (100 rows per run) across templates, Cloud Agent, MCP, and API v2, plus a one-time Cloud Agent trial allowance.
- **Basic ($19/month):** 10,000 monthly rows with no per-run cap.
- **Standard ($69/month, billed annually) and above:** Unlimited monthly rows and scheduled cloud runs.

See [octoparse.com/pricing](https://www.octoparse.com/pricing) and [Credits and plans](https://docs.octoparse.com/en/ai-assistant/credits-and-plans).

## Documentation and links

- **[Octoparse MCP Docs](https://docs.octoparse.com/en/mcp):** Authoritative setup, tool reference, rate limits, and troubleshooting.
- **[Octoparse Agent Skills](https://github.com/octoparse/agent-skills):** Official skill pack (`npx skills add octoparse/agent-skills`).
- **[Octoparse API v2 Docs](https://docs.octoparse.com/en/api-reference/v2):** Direct REST API reference.
- **[Help Center](https://helpcenter.octoparse.com)** & **[Support](mailto:support@octoparse.com)**

## Local reference source

The TypeScript source under `src/` in this repository is an earlier reference implementation snapshot. For production use, connect to the hosted server at `https://mcp.octoparse.com` (documented at [docs.octoparse.com/en/mcp](https://docs.octoparse.com/en/mcp)).

```bash
npm install
npm run build
npm test
```

For local environment variables, copy `.env.example` to `.env` and never commit `.env`.

## Security and license

- Report vulnerabilities privately. See [SECURITY.md](SECURITY.md).
- MIT License. See [LICENSE.md](LICENSE.md).
