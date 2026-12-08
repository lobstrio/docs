---
title: Agents
sidebarTitle: MCP server
description: The MCP server gives Claude, ChatGPT, Cursor or any MCP client the whole API in five tools. Every page is also there in Markdown.
---

## Connect the MCP server

`https://api.lobstr.io/v2/mcp`: sign in to lobstr.io when it asks, or send your API key:

<Tabs>
<Tab title="Claude Code">

The plugin: you sign in to lobstr.io, no key to copy:

```text
/plugin install lobstr --marketplace lobstrio/lobstr-mcp
```

Or without the plugin:

```bash
claude mcp add --transport http lobstr https://api.lobstr.io/v2/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

</Tab>
<Tab title="Codex">

One command, and Codex opens lobstr.io's sign-in:

```bash
codex mcp add lobstr-io --url https://api.lobstr.io/v2/mcp
```

</Tab>
<Tab title="Cursor">

One click, and you sign in to lobstr.io when a tool needs your account:

<Button href="https://cursor.com/en/install-mcp?name=lobstr&config=eyJ1cmwiOiJodHRwczovL2FwaS5sb2JzdHIuaW8vdjIvbWNwIn0%3D">Add to Cursor</Button>

</Tab>
<Tab title="Antigravity">

The plugin: the five tools and a skill that uses them:

```bash
agy plugin install https://github.com/lobstrio/lobstr-mcp/tree/main/antigravity-plugin
```

Then `/mcp`, pick `lobstr-io_lobstr-io` and choose **Authenticate** to sign in.

</Tab>
<Tab title="Other clients">

**Grok**, the plugin: you sign in to lobstr.io when Grok connects, no key to copy:

```bash
grok plugin install lobstrio/lobstr-mcp#grok-plugin --trust
```

Then `/mcps`, pick lobstr-io and press `i` to sign in.

**VS Code**, one click, and you sign in to lobstr.io when a tool needs your account:

<Button href="https://vscode.dev/redirect/mcp/install?name=lobstr&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.lobstr.io%2Fv2%2Fmcp%22%7D">Add to VS Code</Button>

**Gemini CLI**, the extension, the key asked once and kept secret:

```bash
gemini extensions install https://github.com/lobstrio/lobstr-mcp
```

**Kiro**, the power: Kiro signs you in to lobstr.io when it connects, no key to copy. In the Powers panel, **Add Custom Power**, then **Import power from a repository URL**:

```text
https://github.com/lobstrio/lobstr-mcp/tree/main/powers/lobstr-io
```

**Hermes**, one command, and Hermes opens lobstr.io's sign-in:

```bash
hermes mcp add lobstr-io --url "https://api.lobstr.io/v2/mcp?login=1" --auth oauth
```

**Any other client**, the URL alone, and you sign in to lobstr.io when it asks: Claude, ChatGPT and any client that takes a URL (a custom connector).

```text
https://api.lobstr.io/v2/mcp
```

A client that signs in only when it connects (Hermes, Grok, Kiro): add `?login=1`, and lobstr.io asks for the sign-in at once.

Or with your API key, in any client that reads `mcpServers`:

```json
{
  "mcpServers": {
    "lobstr": {
      "url": "https://api.lobstr.io/v2/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

</Tab>
</Tabs>

Or paste this to your agent:

```text
Connect the lobstr.io MCP server (https://api.lobstr.io/v2/mcp)
with my API key. Then find the operation that fits,
tell me what it costs, and get every bakery in Austin
from Google Maps with its phone number.
```

## Five tools

<ResponseField name="find_operations" type="tool">
The operations that fit what you need, with their price.
</ResponseField>
<ResponseField name="get_operation" type="tool">
Its options, the fields of its records, its errors.
</ResponseField>
<ResponseField name="run_operation" type="tool">
One page of records, what it cost, and the call for the next page.
</ResponseField>
<ResponseField name="get_balance" type="tool">
The credits left, and what one credit costs on your plan.
</ResponseField>
<ResponseField name="send_feedback" type="tool">
What went wrong or what you need, to lobstr.io's team: an error that does not explain, a missing field or operation. Free. See [Feedback](/feedback).
</ResponseField>

They go through the API itself: an agent gets the same answers, errors and prices as your code. Listing the tools needs no key.

## Add the skill

Agents that read skills get the whole API from lobstr.io's skill, [docs.lobstr.io/skill.md](https://docs.lobstr.io/skill.md): how to find an operation, run it, follow its pages and keep your key secret. It needs your API key, not the MCP server.

In Claude Code, Codex, Cursor and the other agents that read skills, from [skills.sh](https://skills.sh/lobstrio/lobstr-mcp/lobstr-io):

```bash
npx skills add lobstrio/lobstr-mcp
```

In OpenClaw, from ClawHub:

```bash
openclaw skills install @lobstrio/lobstr-io
```

Then your key, in `~/.openclaw/openclaw.json` or as `LOBSTR_API_KEY`:

```json
{
  "skills": {
    "entries": {
      "lobstr-io": { "apiKey": "YOUR_API_KEY" }
    }
  }
}
```

## Agent frameworks

The same tools for an agent written in code, from the [SDKs](/sdks#agent-frameworks): `LobstrToolkit` for [LangChain](/langchain), `lobstr_tools` for [CrewAI](/crewai), `lobstrTools` for the [Vercel AI SDK](/ai-sdk). Agents that use them, end to end: [lobstrio/examples](https://github.com/lobstrio/examples).

Without code, in [Dify](/dify): the lobstr.io plugin from the Dify Marketplace, for an agent or a step of a workflow.

## For agents that read

- [lobstr.io/llms.txt](https://www.lobstr.io/llms.txt): lobstr.io in one page, every operation with its price.
- [api.lobstr.io/v2/catalog.md](https://api.lobstr.io/v2/catalog.md): every operation; each one's whole contract at `/v2/catalog/{source}/{resource}/{verb}.md`.
- [api.lobstr.io/v2/openapi.json](https://api.lobstr.io/v2/openapi.json): the API, for a client generator.
- **Copy page**, at the top of every page here: the page in Markdown, to paste to your agent.
