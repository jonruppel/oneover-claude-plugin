---
name: hero
description: Make a hero image for the project's landing page with OneOver and save it into the repo.
argument-hint: "[what the page is about, or a direction for the picture]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_image, mcp__plugin_oneover_oneover__list_models, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(magick *), Bash(sips *)
---

# Hero image

Direction from the user: $ARGUMENTS

1. Read the project before writing a prompt: the README, the landing page or home route, and the theme (Tailwind config, CSS variables, brand colors). Note what the product is, who it is for, and the palette.
2. Write one prompt for a wide photograph or illustration that shows the product's world, not a screenshot of an app. Name the subject, the setting, the light, and two or three palette colors from the theme. Leave clear empty space on the side where the headline sits. No words in the picture.
3. Call `generate_image` with `model: "gemini-nano-banana-2.1"`, `aspect_ratio: "16:9"`, `resolution_tier: "2k"` (about 11 credits). If the user asked for illustration or a style that model is weak at, call `list_models` and pick a better fit; say which and why.
4. Save it with the rules in the `oneover` skill: `<static root>/images/hero-<subject>.jpg`. If `magick` is available, also write a 1600 px wide copy as `hero-<subject>-1600.jpg`.
5. Look at the image. If it has words, warped hands, or a busy area where the headline goes, say so and offer one retry.
6. If the page has a hero section, show the exact change to use the new file (with alt text), and make it if the user asked you to wire it in. Otherwise show the snippet.
7. End with the file paths, the model, and the credits spent.
