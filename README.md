<p align="center"><img src="assets/knwn-icon.svg" width="72" height="72" alt="KNWN"></p>

<h1 align="center">KNWN MCP server</h1>

<p align="center">See how ChatGPT, Perplexity, Gemini, Google AI Overviews and other AI engines mention and cite your brand, with the answers behind every number. Right inside your AI assistant.</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=knwn&config=eyJ1cmwiOiJodHRwczovL21jcC5rbnduLmFwcCJ9">Add to Cursor</a> ·
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=knwn&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//mcp.knwn.app%22%7D">Add to VS Code</a> ·
  <a href="https://knwn.app/docs/mcp">Documentation</a> ·
  <a href="https://knwn.app">knwn.app</a>
</p>

```
https://mcp.knwn.app
```

[KNWN](https://knwn.app) asks AI engines the questions your buyers ask, saves every answer, and shows whether AI names your brand, who it names instead, and which websites it cites. This server connects your assistant to your KNWN projects over the [Model Context Protocol](https://modelcontextprotocol.io): a remote server with OAuth sign-in. There is nothing to install or host.

## What you can ask

- *How visible is my brand in AI answers this month, and which competitors are ahead?*
- *Which websites do AI engines cite for my topics, and where are competitors cited but we are not?*
- *Show me an answer where ChatGPT named a competitor but not us, with its sources.*
- *Compare us with our top competitor across topics and engines.*
- *Suggest ten questions buyers ask AI about my category, show what tracking them would use, then start it.*

## Connect

You need a [KNWN account](https://knwn.app/auth/signup) with at least one project you own. When you connect, you choose which projects the assistant can see.

<details open>
<summary><b>Claude</b> (web, desktop and mobile)</summary>

1. In Claude, go to **Customize → Connectors**, choose **Add**, then **Add custom connector**.
2. Name it **KNWN**, paste `https://mcp.knwn.app` and choose **Add**.
3. Choose **Connect**, sign in to KNWN and approve.

On Team and Enterprise plans, an Owner adds it once in **Organization settings → Connectors**.
</details>

<details>
<summary><b>ChatGPT</b></summary>

1. In ChatGPT on the web, open **Plugins**, choose **+**, then **Add custom MCP server**.
2. Name it **KNWN**, paste `https://mcp.knwn.app` and choose **OAuth**.
3. Accept the warning, choose **Create as a plugin**, then install it and sign in to KNWN.
4. In a chat, type **@** and choose **KNWN**.

Custom MCP servers depend on your ChatGPT plan and workspace settings.
</details>

<details>
<summary><b>Claude Code</b></summary>

Add the server:

```sh
claude mcp add --transport http knwn https://mcp.knwn.app
```

Then run `/mcp`, choose **knwn** and sign in to KNWN in the browser. Add `--scope user` to use KNWN in every project.

Or install the plugin, which adds the server plus the [AI visibility audit](skills/ai-visibility-audit/SKILL.md) and [competitor gap report](skills/competitor-gap-report/SKILL.md) skills:

```
/plugin marketplace add caspianmoon/knwn-mcp
/plugin install knwn-mcp@knwn
```
</details>

<details>
<summary><b>Codex</b></summary>

```sh
codex mcp add knwn --url https://mcp.knwn.app
codex mcp login knwn
```

The Codex app and IDE extension share these settings.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

```sh
gemini extensions install https://github.com/caspianmoon/knwn-gemini
```

Gemini CLI opens the KNWN sign-in the first time it uses the server. The extension lives in [caspianmoon/knwn-gemini](https://github.com/caspianmoon/knwn-gemini).
</details>

<details>
<summary><b>Cursor</b></summary>

Use **Add to Cursor** above, or add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` for one project):

```json
{
  "mcpServers": {
    "knwn": { "url": "https://mcp.knwn.app" }
  }
}
```

When Cursor offers to sign in, sign in to KNWN and approve.
</details>

<details>
<summary><b>VS Code</b></summary>

Use **Add to VS Code** above, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "knwn": { "type": "http", "url": "https://mcp.knwn.app" }
  }
}
```

When VS Code asks, sign in to KNWN and approve.
</details>

<details>
<summary><b>Other clients</b></summary>

Add `https://mcp.knwn.app` and choose OAuth. KNWN supports OAuth discovery, client ID metadata documents and dynamic client registration, so a standard client needs no client ID. If your client only accepts headers, create an MCP key in KNWN under **Team & developer access → MCP** and send it as `Authorization: Bearer <key>`.
</details>

## Tools

Read tools only read. Tools that change something or use credits need write permission for that project, which you approve separately, and your assistant should ask before starting paid work.

| Area | Read | Change |
|---|---|---|
| Projects | `list_projects`, `get_project`, `project_readiness`, `account_status` | |
| Reports | `visibility_report`, `brand_report`, `citation_report`, `compare_competitor`, `source_detail`, `fanout_report`, `brand_perception`, `social_citations`, `page_inventory` | `update_action_status` |
| Answers | `list_answers`, `get_answer`, `get_conversations` | `ask_visibility` |
| Tracking | `list_prompts`, `suggest_prompts`, `get_prompt_discovery`, `preview_scan`, `get_scan`, `collection_update_status` | `create_prompt`, `create_prompts`, `update_prompt`, `organize_prompts`, `discover_prompts`, `accept_prompt_suggestions`, `add_competitor`, `update_competitor`, `start_scan`, `advance_scan`, `retry_scan` |
| Demand and traffic | `search_volume`, `ai_traffic_report`, `analytics_report` | `lookup_search_volume`, `save_search_volumes`, `sync_google_analytics` |
| Knowledge | `get_knowledge`, `get_source_library` | `save_profile`, `save_fact`, `save_knowledge_source`, `review_claim`, `check_facts`, `save_source_rule`, `capture_snapshot` |
| Content and tasks | `get_content`, `get_tasks` | `create_content_brief`, `create_source_brief`, `draft_article`, `send_draft_to_wordpress`, `save_task`, `save_annotation` |
| Workflows | `get_workflows`, `get_workflow_builder` | `save_workflow`, `run_workflow`, `run_workflow_batch`, `review_workflow_run`, `retry_workflow_run` |

Every tool carries read-only and destructive hints, a title and a description of each argument. Full details are in the [MCP documentation](https://knwn.app/docs/mcp).

## Security and privacy

- Sign-in is OAuth 2.1 with PKCE. Access is limited to the projects you tick, and each connection can be disconnected in KNWN under **Team & developer access → MCP**.
- Connections expire after 90 days and are rate-limited per minute.
- [Privacy policy](https://knwn.app/privacy) · [Terms](https://knwn.app/terms) · [Report a vulnerability](https://knwn.app/security)

## Support

[knwn.app/contact](https://knwn.app/contact) or support@knwn.app.

This repository holds the connection files, skills and listing metadata for the hosted KNWN server; the server itself runs at `https://mcp.knwn.app`. Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=app.knwn/knwn) as `app.knwn/knwn`.
