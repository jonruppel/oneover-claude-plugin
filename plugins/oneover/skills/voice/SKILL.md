---
name: voice
description: Turn text into a voiceover with OneOver (a demo narration, an intro, an app sound) and save the audio into the repo.
argument-hint: "[the text to read, or where to find it]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_audio, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(ffmpeg *)
---

# Voiceover

Text or source: $ARGUMENTS

1. Get the script. If the user pointed at a file or section (the README intro, a page's lead), read it and tighten it for speaking: short sentences, no markdown, no URLs, numbers written the way they are said. Show the script before generating if you changed it.
2. Call `generate_audio` with `model: "gemini-3.8-flash-tts"`, `audio_kind: "speech"`, and the script as `prompt` (about 1 credit). For music, use `audio_kind: "music"` and `model: "lyria-3-clip"`, and say the cost first.
3. Save it as `<static root>/audio/<slug>.wav`. If `ffmpeg` is available, also write an `.mp3` copy (`ffmpeg -i in.wav -codec:a libmp3lame -q:a 4 out.mp3`) and use that on the web.
4. Show an `<audio controls>` snippet, or how to lay it under the product clip with `ffmpeg` if both exist.
5. End with the file paths, the model, and the credits spent.
