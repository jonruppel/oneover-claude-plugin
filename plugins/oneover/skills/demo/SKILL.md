---
name: demo
description: Make a short product video clip with OneOver for a landing page or launch post and save it into the repo.
argument-hint: "[what the clip should show]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_video, mcp__plugin_oneover_oneover__check_video, mcp__plugin_oneover_oneover__get_job, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(ffmpeg *)
---

# Product clip

What to show: $ARGUMENTS

1. Read the project for what the product is and its palette. A clip shows a moment, not a feature list: one subject, one motion, one camera move ("slow push-in on...", "steam rising from..."). No words on screen; add text in the page instead.
2. Default: `generate_video` with `model: "grok-imagine-video-1.5-lite"`, `duration: 5`, `aspect_ratio: "16:9"` (about 25 credits). Anything longer, higher-end, or with audio costs more: say the model and cost and wait for a yes.
3. Poll `check_video` with the `request_id` every 15 to 20 seconds until `complete` or `failed`. Tell the user it takes a minute or two.
4. Save it as `<static root>/video/<subject>.mp4`. If `ffmpeg` is available, also write a poster frame (`ffmpeg -i in.mp4 -frames:v 1 -q:v 3 <subject>-poster.jpg`) and a muted, web-sized copy if the file is over 5 MB.
5. Show a `<video autoplay muted loop playsinline poster="...">` snippet for the page, and wire it in if asked.
6. End with the file paths, the model, and the credits spent.
