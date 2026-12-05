---
name: og
description: Make social share cards (Open Graph images, 1200x630) for the site's pages with OneOver, with each page's exact title set on the image, saved into the repo.
argument-hint: "[page path, or 'all' for every page]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__generate_image, Bash(mkdir -p *), Bash(curl -fsSL https://d2ktb02yd0p6aq.cloudfront.net/*), Bash(magick *), Bash(fc-list *)
---

# Share cards

Which pages: $ARGUMENTS (default: the home page only)

Image models misspell words. So the picture comes from OneOver and the words are set on it locally, letter for letter.

1. List the pages to cover and each page's title (from its `<title>`, metadata export, or main heading). For more than three pages, say the count and the cost first: one background image covers every card, about 11 credits, unless the user wants a picture per page.
2. If the project already has a hero image, ask whether to use it as the background. Otherwise call `generate_image` with `model: "gemini-nano-banana-2.1"`, `aspect_ratio: "16:9"`, `resolution_tier: "2k"`, prompting for a calm, dark-enough picture in the theme's palette with empty space on the left and no words.
3. Save the background as `<static root>/images/og-background.jpg`.
4. Find a font: the project's own `.ttf` or `.otf` files first (`public/fonts`, `node_modules/@fontsource/*`), else a system font (`fc-list`, or `/System/Library/Fonts/Supplemental` on macOS). For each page, with `magick`, crop to 1200x630, darken the left side so text reads, then set the title (wrapped) and the site name:

   ```bash
   magick og-background.jpg -resize 1200x630^ -gravity center -extent 1200x630 \
     \( -size 630x1200 gradient:'rgba(0,0,0,0.88)-rgba(0,0,0,0)' -rotate -90 \) -gravity west -composite \
     \( -background none -fill white -font "$TITLE_FONT" -pointsize 66 -interline-spacing -6 -size 560x caption:"$TITLE" \) \
       -gravity northwest -geometry +72+150 -composite \
     \( +size -background none -fill "$ACCENT" -font "$BODY_FONT" -pointsize 26 label:"$SITE_NAME" \) \
       -gravity southwest -geometry +74+72 -composite \
     <static root>/og/<page-slug>.png
   ```

   Lower `-pointsize` for titles over about 40 characters so they stay within four lines. Use the theme's accent color for `$ACCENT`.
5. Open one card and check the text is inside the frame and readable.
6. Add or show the `og:image`, `og:image:width` (1200), `og:image:height` (630), and `twitter:card` (`summary_large_image`) tags for each page, with absolute URLs if the site's origin is known.
7. End with the file list and the credits spent.
