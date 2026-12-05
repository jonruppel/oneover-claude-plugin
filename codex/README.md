# OneOver for Codex

The same toolbox for OpenAI's Codex CLI: images, icons, share cards, product clips, voiceovers, music, and a second opinion from Claude, Gemini, or Grok, saved into your project.

## 1. Add the server

In `~/.codex/config.toml` (or `.codex/config.toml` in a trusted project):

```toml
[mcp_servers.oneover]
url = "https://api.oneover.com/functions/v1/mcp"
```

Then sign in once. It opens oneover.com; create a free account there to get started (it comes with 50 credits):

```bash
codex mcp login oneover
```

Prefer a key? Create one at https://oneover.com/developers/dashboard, export it, and point Codex at the variable instead of signing in:

```toml
[mcp_servers.oneover]
url = "https://api.oneover.com/functions/v1/mcp"
bearer_token_env_var = "ONEOVER_API_KEY"
```

## 2. Teach Codex the conventions

Paste [AGENTS.snippet.md](AGENTS.snippet.md) into your project's `AGENTS.md`. It tells Codex which model to use for each job, where to save files, and when to ask before spending credits.

## 3. Ask for things

- "Make a hero image for the landing page with OneOver."
- "Make an app icon and the favicon set with OneOver."
- "Make a share card for every page."
- "Make a 5-second product clip for the hero section."
- "Turn the README intro into a voiceover."
