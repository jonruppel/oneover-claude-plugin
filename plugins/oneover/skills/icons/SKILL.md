---
name: icons
description: Make an app icon with OneOver, then the favicon and touch-icon set and the web manifest entries, saved into the repo.
argument-hint: "[product name or a direction for the mark]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_image, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(magick *), Bash(sips *)
---

# Icons

Direction from the user: $ARGUMENTS

1. Read the project for the product name, what it does, and its colors. If it already has a logo file, ask whether to build the icon from that instead of generating one.
2. Write a prompt for one bold, simple mark that reads at 16 px: a single shape, two or three colors from the theme, no words, no border or frame, filling most of the square. Do not describe the background or ask for transparency in the prompt; the `background` option handles it.
3. Call `generate_image` with `model: "ideogram-4.6"`, `aspect_ratio: "1:1"`, `resolution_tier: "1k"`, `background: "transparent"` (about 12 credits; Ideogram draws transparency itself, so there is no cut-out charge). A result that says `background: "transparent"` is a PNG with a real alpha channel; trust it rather than judging from a preview, which may show the empty area as black, white, or a checkerboard. If the mark has a border, a frame, or text, say so and offer one retry.
4. Save the original as `<static root>/icons/icon-source.png`, keeping its alpha. With `magick`, write:
   - `favicon-32.png`, `favicon-16.png`, and `favicon.ico` holding 16, 32, and 48 from the transparent mark, so it sits on any tab color (`magick icon-source.png -define icon:auto-resize=48,32,16 favicon.ico`). Put `favicon.ico` at the static root, where browsers look for it.
   - `apple-touch-icon.png` at 180 px, `icon-512.png`, and `icon-192.png` on a solid square in the theme's background color, with the mark at about 80% of the width and square corners (iOS and launchers round them; iOS fills transparency with black): `magick -size 512x512 xc:"$BG" \( icon-source.png -resize 410x410 \) -gravity center -composite -alpha off icon-512.png`, then resize that for 192 and 180.
5. Show the `<link rel="icon">`, `apple-touch-icon`, and manifest `icons` entries the project needs, and add them if the user asked you to wire them in.
6. End with the file list, the model, and the credits spent.
