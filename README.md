# SparkPict Skill & Remote MCP Guide

An Agent Skill (`SKILL.md`) for Claude Code, Cursor, Codex, and other MCP-compatible AI assistants to generate 1K–4K watermark-free PNG images across 7 hosted AI image models using the [SparkPict remote MCP server](https://sparkpict.com/mcp).

- **Website**: https://sparkpict.com/
- **MCP Setup & Docs**: https://sparkpict.com/mcp
- **Skill Guide**: https://sparkpict.com/claude-image-generation-skill
- **Remote Streamable HTTP Endpoint**: `https://sparkpict.com/api/mcp`
- **Authentication**: OAuth 2.1 browser sign-in (or optional user API key; no passwords stored in config)
- **Official MCP Registry**: `com.sparkpict/sparkpict`

## Install the Skill

```bash
npx -y skills add lilike/sparkpict-skill
```

Or for Claude Code specifically:

```bash
npx -y skills add lilike/sparkpict-skill --agent claude-code
```

## Connect the Remote MCP Server

### Claude Code

```bash
claude mcp add --transport http sparkpict https://sparkpict.com/api/mcp
```

Then type `/mcp` inside Claude Code and choose `sparkpict` to sign in via OAuth.

### Cursor / JSON MCP Config

```json
{
  "mcpServers": {
    "sparkpict": {
      "url": "https://sparkpict.com/api/mcp"
    }
  }
}
```

### Claude Desktop / claude.ai

Open **Settings → Connectors → Add custom connector**, paste `https://sparkpict.com/api/mcp`, and complete OAuth sign-in.

## What It Covers

- Generating watermark-free 1K, 2K, and 4K PNG images directly inside coding and chat workflows (with commercial use rights included on paid credits)
- All 7 hosted models in one credit balance: **Nano Banana 3** (default), **Nano Banana Pro**, **GPT Image 2.6**, **GPT Image 2.5**, **FLUX 3 Klein**, **FLUX 3**, and **Qwen Image 3.0**
- All 3 SparkPict MCP tools (`get_credits`, `generate_image`, `get_image`)
- Built-in spend safeguards: upfront credit pricing lookup, optional per-request `max_credits` cap, 200 credits/day MCP spending cap, automatic credit refunds on failure, and idempotent retries via `request_id`
- Structured prompt formulas for product photography, SaaS hero banners, posters with readable lettering, editorial illustrations, isometric dioramas, and brand mascots

> SparkPict is an independent AI image tool built for Claude workflows and is not affiliated with Anthropic.

## License

MIT
