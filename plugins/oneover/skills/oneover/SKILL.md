---
name: oneover
description: Make images, video, voiceovers, and music with OneOver, and save them into the project when there is one. Use when the work needs a picture, icon, favicon, social share card, product clip, voiceover, or background music, or when the user mentions OneOver. Also covers asking GPT, Gemini, or Grok for a second opinion through OneOver's chat tool.
---

# OneOver

OneOver puts the top image, video, voice, and music models behind one MCP server and one credit balance. You write the code; OneOver makes the assets; you save them into the project.

Slash commands in this plugin do the common jobs end to end: `/oneover:hero`, `/oneover:icons`, `/oneover:og`, `/oneover:demo`, `/oneover:voice`, `/oneover:music`, `/oneover:second-opinion`. When the user asks for one of those jobs in plain words, follow the same steps as that command's skill.

## Connecting

The plugin adds the server `oneover` at `https://api.oneover.com/functions/v1/mcp`. The first call asks the user to sign in: run `/mcp`, pick `plugin:oneover:oneover`, and sign in at oneover.com. If they have no account, they can create a free one there to get started; it comes with 50 credits.

In the Claude app (claude.ai or Claude Desktop, after uploading the plugin), the server is listed under Connectors on the plugin's page: the user clicks Connect there and signs in.

If the tools are missing or every call returns 401, tell the user to sign in: `/mcp` in Claude Code, or Connect on the plugin's page in the Claude app. Do not say OneOver has no MCP server.

## Tools

| Tool | Use |
|------|-----|
| `list_models` | Image and video models available now, with credits per request. Call it before picking an image or video model you have not used this session |
| `generate_image` | `model`, `prompt`, optional `aspect_ratio` (`16:9`, `1:1`, `4:3`, `9:16`...) and `resolution_tier` (`1k`, `2k`, `4k`). Returns `image_url` |
| `generate_video` | Async. Returns `request_id`; poll `check_video` every 15 to 20 seconds until `complete` or `failed`. Returns `video_url` |
| `generate_audio` | `model`, `prompt`, `audio_kind` (`speech` or `music`). Returns `audio_url` |
| `get_usage` | Credit balance |
| `chat` | Ask another model (GPT, Gemini, Grok) for a second opinion |

Good defaults when the user has no preference:

| Job | Model | Cost |
|-----|-------|------|
| Photo or scene | `gemini-nano-banana-2.1` at `2k` | about 11 credits |
| Artwork with words, logos, icons | `ideogram-4.6` | about 12 credits |
| Cheap draft image | `flux-2-klein` | about 3 credits |
| Short clip, 5 seconds | `grok-imagine-video-1.5-lite` | about 25 credits |
| Voiceover | `gemini-3.8-flash-tts` (not in `list_models` yet) | about 1 credit |
| Music, 30 seconds | `lyria-3-clip` with `audio_kind: "music"` | about 8 credits |
| Second opinion on code | `chat` with `gpt-6.2-sol`, or a Gemini or Grok model | 1 to 3 credits |

One credit is one US cent.

## Saving assets into the project

Every result is a URL on OneOver's CDN. When you are working in a project you can write to, a link is not the deliverable; the file in the repo is. In a chat with no project folder, show the result and give its link, the model, and the credits it cost, and skip the steps below.

1. Find where the project keeps static files: `public/` (Vite, Next.js, CRA), `static/` (SvelteKit, Hugo), `src/assets/` (Angular, some Vite apps), or `assets/`. Use the one the project already uses. If there is none, ask.
2. Put each kind in its own folder: `images/`, `icons/`, `video/`, `audio/` under that root. Name files for what they show, in kebab-case: `hero-pour-over.jpg`, not `image1.jpg`.
3. Download with `curl -fsSL "<url>" -o <path>`. Never overwrite an existing file without asking; add a suffix like `-2` instead.
4. Images come back large. If ImageMagick (`magick`) or macOS `sips` is available, make a web copy no wider than 2400 px; keep `.jpg` for photos.
5. When you reference the file in code, write real alt text that says what the picture shows.
6. Finish with a short list: each file's path, the model, and the credits it cost.

## Prompts

Write prompts from the project itself: read the README, the landing page copy, and the theme colors before writing. Say the subject, the setting, the light, the palette, and where empty space should go for text. Image models misspell words; keep text out of photos and set it in code or with ImageMagick instead.

For a logo, icon, sticker, or sprite that needs a see-through background, pass `background: "transparent"` to `generate_image` instead of asking for it in the prompt. It works on every image model (models that cannot draw transparency get the background cut out, for about 2 extra credits) and returns a PNG with a real alpha channel. When the result says `background: "transparent"`, the file has one; a result without that field says nothing about transparency either way. Keep the `.png` when saving.

## Rules

- Generation spends the user's credits. For anything over about 50 credits in one go (several images, any video longer than 5 seconds, 4k), say the count and cost first and wait for a yes.
- Never call `create_topup` unless the user asks to buy credits in this conversation.
- Poll video every 15 to 20 seconds, not in a tight loop.
- If a result is bad (garbled text, wrong shape, a checkerboard painted into an image that was not requested with `background: "transparent"`), say so and offer one retry with a better prompt. Do not retry silently.
