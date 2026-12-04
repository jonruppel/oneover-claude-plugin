## Media with OneOver

This project uses the OneOver MCP server (`oneover`) for images, video, voice, and music. One credit is one US cent.

**Models.** Photos and scenes: `generate_image` with `gemini-nano-banana-2.1` at `2k` (about 11 credits). Icons and artwork with words: `ideogram-4.6` (about 12). Five-second clips: `generate_video` with `grok-imagine-video-1.5-lite` (about 25), then poll `check_video` every 15 to 20 seconds. Voiceover: `generate_audio` with `gemini-3.8-flash-tts` and `audio_kind: "speech"` (about 1). Call `list_models` before using any other model.

**Saving.** Results are CDN URLs; the deliverable is the file in the repo. Save under the project's static root (`public/`, `static/`, or `src/assets/`) in `images/`, `icons/`, `video/`, or `audio/`, with descriptive kebab-case names. Download with `curl -fsSL`. Never overwrite an existing file without asking. Write real alt text when referencing an image.

**Words.** Image models misspell text. Keep words out of generated pictures; set them in code, or with ImageMagick on top of the picture (share cards).

**Icons.** Ask for full-bleed square artwork on a solid background with no rounded corners and no transparency, then make the sizes locally: 512, 192, 180 (apple-touch-icon), 32, 16, and `favicon.ico`.

**Spending.** Say the count and cost and wait for a yes before anything over about 50 credits in one go. Never call `create_topup` unless asked to buy credits.

**Reporting.** End with each file's path, the model, and the credits spent.
