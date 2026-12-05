# OneOver for Claude Code and Codex

**Give your coding agent every generative tool.** Your agent writes the code. OneOver gives it images, video, voiceovers, and music from every top model, plus a second opinion from GPT, Gemini, or Grok, all through one MCP server and one credit balance. The files land in your project.

Keep your Claude or ChatGPT plan. This is the toolbox that plugs into it.

| Command | What you get | About |
|---------|--------------|-------|
| `/oneover:hero` | A 16:9 hero image (product shot, landscape, lifestyle) plus a web-sized copy | 11 credits |
| `/oneover:icons` | App icon, favicon set, apple-touch-icon, manifest entries | 12 credits |
| `/oneover:og` | 1200x630 share cards with each page's exact title set on them | 0 to 11 credits |
| `/oneover:demo` | A 5-second product clip and its poster frame | 25 credits |
| `/oneover:voice` | A voiceover of any text, as WAV and MP3 | 1 credit |
| `/oneover:music` | A 30-second track: a background loop, an intro, a bed for a video | 8 credits |
| `/oneover:second-opinion` | GPT, Gemini, or Grok reviews your diff; your agent weighs each point | 1 to 3 credits |

Or just ask in plain words: "make a photo of friends cooking for the landing page."

One credit is one cent. Create a free account to get started; it comes with 50 credits. See every example at https://oneover.com/agents.

## Claude Code

```
/plugin marketplace add jonruppel/oneover-claude-plugin
/plugin install oneover@oneover
```

Then run `/mcp`, choose `plugin:oneover:oneover`, and sign in at oneover.com. No key to paste.

Or add just the server, with a key from https://oneover.com/developers/dashboard:

```
claude mcp add --transport http oneover https://api.oneover.com/functions/v1/mcp --header "Authorization: Bearer oo_live_YOUR_KEY"
```

## Codex

See [codex/README.md](codex/README.md): one `config.toml` entry, `codex mcp login oneover`, and an `AGENTS.md` snippet.

## Other clients

[OneOver](https://oneover.com) is a remote [MCP](https://modelcontextprotocol.io) server. Any client that speaks Streamable HTTP can use it.

- **Endpoint:** `https://api.oneover.com/functions/v1/mcp`
- **Auth:** OAuth sign-in, or `Authorization: Bearer oo_live_<secret>`
- **Inspect without a key:** `initialize` and `tools/list` work unauthenticated
- **Server card:** https://oneover.com/.well-known/mcp/server-card.json

## Cursor

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "oneover": {
      "url": "https://api.oneover.com/functions/v1/mcp",
      "headers": { "Authorization": "Bearer oo_live_YOUR_KEY" }
    }
  }
}
```

## Claude Desktop and Claude.ai

Settings, Connectors, Add custom connector. Paste the endpoint URL and add the Authorization header if asked. For the desktop config file, use the same JSON as Cursor in `claude_desktop_config.json`.

## Tools

| Tool | What it does |
|------|--------------|
| `chat`, `list_models` | Stateless chat with any model your key can use; list the catalog |
| `generate_image` | Image from a prompt |
| `generate_video`, `check_video`, `get_job` | Async video. Submit, then poll until `complete` or `failed` |
| `generate_audio` | Speech or music |
| `run_app`, `create_run`, `get_run` | Run OneOver apps; durable runs that survive a disconnect |
| `list_assets` | Browse the library |
| `build_create`, `build_iterate`, `build_status`, `build_get_files`, `build_stop`, `build_publish` | Code Studio builds. Async. Needs the `code` scope. |
| `get_usage` | Balance and usage |
| `create_topup` | Stripe Checkout URL. Spends money, so confirm first |

## Examples

Ask Claude Code:

- "Use OneOver to ask Gemini to review this diff and tell me where it disagrees with your review."
- "Generate a 1:1 product image of a ceramic mug on a walnut desk with OneOver."
- "Use `list_models`, then run the same prompt on two text models and compare."

## Costs and limits

Calls spend credits from the key's organization. Image and video cost more than chat. Rate limit is 60 requests per minute per key, 300 for elevated keys. If you only need one vendor and already hold that vendor's key, call the vendor directly.

## Docs

[MCP docs](https://oneover.com/developers/mcp) · [Guide: GPT and Gemini from Claude Code](https://oneover.com/guides/gpt-and-gemini-in-claude-code) · [OpenAPI](https://oneover.com/openapi.json) · [llms.txt](https://oneover.com/llms.txt)

License: MIT
