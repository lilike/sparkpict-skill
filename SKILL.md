---
name: sparkpict
description: Generate watermark-free 1K-4K PNG images directly from Claude Code, Cursor, and other MCP clients using the SparkPict remote MCP server across 7 hosted AI models (Nano Banana 3, Nano Banana Pro, GPT Image 2.6, GPT Image 2.5, FLUX 3 Klein, FLUX 3, Qwen Image 3.0). Use when the user asks to generate product photos, SaaS hero visuals, posters with in-image text, editorial illustrations, isometric dioramas, or marketing artwork from a prompt.
---

# SparkPict Image Generation Workflow for AI Coding & Chat Agents

Turn natural-language prompts into watermark-free 1K–4K PNG images with commercial use rights by pairing this skill with the [SparkPict remote MCP server](https://sparkpict.com/mcp) (`https://sparkpict.com/api/mcp`).

No passwords or third-party model API keys are needed locally. The server runs over remote Streamable HTTP with browser OAuth sign-in (and also supports user API keys created in SparkPict account settings). SparkPict is an independent image generation tool built for Claude workflows and is not affiliated with Anthropic.

## 1. Connect the Remote MCP Server (Once)

If the `sparkpict` MCP tools are not yet available in the current session, add the remote server first:

- **Claude Code**:

```bash
claude mcp add --transport http sparkpict https://sparkpict.com/api/mcp
```

Then run `/mcp` inside Claude Code, pick `sparkpict`, and complete OAuth sign-in in your browser.

- **Cursor / Windsurf / JSON-configured MCP clients**:

```json
{
  "mcpServers": {
    "sparkpict": {
      "url": "https://sparkpict.com/api/mcp"
    }
  }
}
```

- **Claude Desktop / claude.ai**: Open **Settings → Connectors → Add custom connector**, paste `https://sparkpict.com/api/mcp`, and sign in to approve access.

After connecting, call `get_credits` (read-only, free) to confirm the connection, check remaining purchased credits, inspect today's MCP spend against the 200-credit daily cap, and read live per-model prices. Full setup instructions are available at [https://sparkpict.com/mcp](https://sparkpict.com/mcp).

## 2. Standard Image Generation Workflow

Follow this sequence whenever the user requests a raster PNG image asset:

1. **Check balance and model prices first**
   - Call `get_credits` (free, read-only) to inspect `paidCredits`, `spentToday`, `dailyLimit` (200 credits/day UTC), and the exact credit price for every model and resolution.
   - Confirm with the user before spending credits if generating a batch or using flagship high-credit tiers.

2. **Match the task to the right model, style, and resolution**
   - **`nano-banana-3-ext` (Nano Banana 3, default)**: All-around choice for product shots, illustrations, and everyday scenes (5 credits for 1K/2K, 6 credits for 4K).
   - **`gpt-image-2.6-ext` (GPT Image 2.6, latest)**: Best for crisp in-image typography, posters, structured layouts, and detailed multi-element briefs (4 credits 1K, 9 credits 2K, 12 credits 4K).
   - **`flux-3-image-klein` (FLUX 3 Klein, fast)**: Fast low-credit drafts and concepts (4 credits 1K, 5 credits 2K, 11 credits 4K).
   - **`flux-3-image` (FLUX 3, flagship)**: Flagship commercial lighting, textures, and hero photography (14 credits 1K, 27 credits 2K).
   - **`qwen-image-3.0` (Qwen Image 3.0, bilingual)**: Flat 7 credits (1K/2K) for stylized editorial art and English/Chinese prompts or text rendering.
   - **`gemini-3-pro-image-preview` (Nano Banana Pro)** and **`gpt-image-2.5-ext` (GPT Image 2.5)**: Classic alternatives for steady composition and instruction adherence.
   - Start with `1k` or `2k` to validate composition before rendering `4k`.

3. **Submit with idempotent `request_id` and optional `max_credits`**
   - Call `generate_image` with:
     - `prompt`: 8–1,000 characters specifying subject, composition, lighting, color palette, and exact quoted wording if text is needed.
     - `request_id`: a unique string (8–128 chars) generated per image. Reuse the same `request_id` **only** when retrying a timed-out or interrupted submission so it is never charged twice. Generate a fresh `request_id` for a new image or after a failed/refunded job.
     - `model`: one of the 7 model IDs above (defaults to `nano-banana-3-ext`).
     - `resolution`: `1k`, `2k` (default), or `4k` (where supported by the model).
     - `aspect_ratio`: `1:1` (default), `16:9`, `4:3`, `3:4`, `9:16`, or `auto`.
     - `style`: `photorealistic` (default), `product-studio`, `editorial-vector`, `ui-poster`, `cinematic`, or `custom` (provide `custom_style` when `style` is `"custom"`).
     - `max_credits`: optional integer ceiling to refuse generation if the chosen model/resolution exceeds budget.

4. **Poll until complete and return the PNG link**
   - `generate_image` returns a job `id` immediately.
   - Wait roughly 10–15 seconds, then call `get_image` (free) with the job `id` until `status` finishes and `imageUrl` is populated.
   - Never resubmit `generate_image` while a job is still `pending` or `processing`.

## 3. Prompting & Scope Guidelines

- **Write structured prompts**: Combine subject, material/texture, framing, lighting direction, backdrop, and mood in 1–3 concise sentences (within 1,000 characters).
- **Text in images**: Put exact words inside double quotes and prefer `gpt-image-2.6-ext` or `qwen-image-3.0` with `ui-poster` style.
- **Know the limits**:
  - MCP generates still PNG images from text prompts only (no video, audio, or uploaded reference photo editing via MCP; single reference-photo guidance is available in the [SparkPict browser studio](https://sparkpict.com/)).
  - If the user wants editable technical diagrams or icons with zero credit cost, generate clean inline SVG directly instead of calling a raster model.

For deeper prompt templates, workflow comparisons, and local setup alternatives, see:
- [Claude Image Generation Skill Guide](https://sparkpict.com/claude-image-generation-skill)
- [Claude Code Image Generation Guide](https://sparkpict.com/claude-code-image-generation)
- [Compare Claude Image Generation Tools](https://sparkpict.com/claude-image-generation-tools)

## 4. Available MCP Tools (3)

| Tool | Cost | Purpose |
| --- | --- | --- |
| `get_credits` | Free | Read purchased credit balance, daily MCP spend (`dailyLimit`: 200), and live per-model/resolution credit prices |
| `generate_image` | 4–27 credits | Queue a 1K–4K watermark-free PNG job from a text prompt with `request_id` idempotency and optional `max_credits` cap |
| `get_image` | Free | Check status of an image job by `id` and retrieve the final PNG `imageUrl` |

## 5. Credits, Billing, and Safety

- MCP spends purchased credits at the exact same rates as the web workspace (no extra MCP surcharge; free sign-up or check-in credits cannot be spent via MCP). Failed or timed-out jobs are refunded automatically. See full pricing and credit packs at [https://sparkpict.com/pricing](https://sparkpict.com/pricing).
- All paid PNG outputs include commercial use rights ([https://sparkpict.com/commercial-license](https://sparkpict.com/commercial-license)).
- Never paste account passwords or OAuth tokens into prompts. Connected AI apps can be inspected or revoked anytime on [https://sparkpict.com/mcp](https://sparkpict.com/mcp).
