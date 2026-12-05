---
name: music
description: Make a short music track with OneOver (a background loop, an intro sting, a bed for a product video) and save it into the repo.
argument-hint: "[mood, use, and length, e.g. 'calm 30s loop for onboarding']"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_audio, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(ffmpeg *), Bash(ffprobe *)
---

# Music

What it is for: $ARGUMENTS

1. Work out the use and the mood. If the user gave only a use ("for the onboarding screen"), read the project's README and landing copy and pick a mood that fits the brand. Say it in one line before generating.
2. Write a music prompt: the mood, two or three instruments, the tempo in BPM, and "no vocals" unless the user wants singing. Keep brand names and lyrics out.
3. Call `generate_audio` with `model: "lyria-3-clip"`, `audio_kind: "music"`, and the prompt (about 8 credits for a 30-second clip).
4. Save it as `<static root>/audio/<slug>.mp3`. If `ffmpeg` is available and the user wants a loop, add a short fade at both ends (`ffmpeg -i in.mp3 -af "afade=t=in:d=0.5,areverse,afade=t=in:d=1.5,areverse" out.mp3`). If it goes under a video in the project, offer to lay it under with `ffmpeg` and match the video's length.
5. Show how to use it: an `<audio>` tag, or for background music a snippet that starts muted and plays only after the user taps, since browsers block sound on load.
6. End with the file path, the model, and the credits spent.
