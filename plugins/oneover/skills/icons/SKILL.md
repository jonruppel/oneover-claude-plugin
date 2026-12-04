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
2. Write a prompt for one bold, simple mark that reads at 16 px: a single shape, two or three colors from the theme, no words. Ask for artwork that fills the whole square edge to edge on a solid background, with no rounded corners, no border, no frame, and no transparency. Image models paint fake transparency checkerboards when asked for transparent backgrounds; round the corners in step 4 instead.
3. Call `generate_image` with `model: "ideogram-4.6"`, `aspect_ratio: "1:1"`, `resolution_tier: "1k"` (about 12 credits). Look at it; if it has a checkerboard, a border, or text, say so and offer one retry.
4. Save the original as `<static root>/icons/icon-source.png`. With `magick` (or `sips` for plain resizes), write:
   - `icon-512.png` and `icon-192.png` (for the web manifest)
   - `apple-touch-icon.png` at 180 px, square corners (iOS rounds them)
   - `favicon-32.png`, `favicon-16.png`, and `favicon.ico` holding 16, 32, and 48 (`magick icon-source.png -define icon:auto-resize=48,32,16 favicon.ico`)
   - Put `favicon.ico` at the static root, where browsers look for it.
5. Show the `<link rel="icon">`, `apple-touch-icon`, and manifest `icons` entries the project needs, and add them if the user asked you to wire them in.
6. End with the file list, the model, and the credits spent.
