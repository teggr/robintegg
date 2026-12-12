---
name: article-generation
description: 'Generate a consistent landscape editorial cover image for an existing blog article. Use when asked to create a blog post, article, or featured image.'
---

# Article Image Generation

Create one article-specific cover image. Loading this skill is not a request to generate an image.

## Read the article

1. Read the complete target article, including its front matter. If the article or target file is unclear, ask the user to identify it.
2. Use the article's exact title as the only visible text. Do not silently rewrite or shorten it. If the title is too long to render clearly, ask the user how they want to handle it.
3. Derive one specific visual scene or metaphor from the article's main subject and central point. Prefer one tangible idea over a collage of every section.

## Match the site's visual style

- Use a landscape composition with a polished magazine-editorial feel: deliberate art direction, striking but controlled lighting, restrained colours, tactile detail, and confident framing.
- Take broad inspiration from Bloomberg business photography and Vogue editorials. Do not copy a particular photograph, cover, campaign, masthead, logo, or branding.
- Prefer photographic scenes and tangible objects over diagrams, dashboards, generic technology clip art, or busy collages.
- Do not include robots unless the user specifically asks for them, including for AI-related articles.
- Include only the article title and the image. Exclude subtitles, section names, labels, captions, explanatory copy, magazine furniture, logos, and incidental legible writing.

## Use existing article images as references

1. Look in `_static/images/` for one to three suitable existing article covers, preferring related posts that show the established editorial style.
2. Use these as visual-style references only. Do not repeat their title text, subjects, compositions, or article-specific details.
3. Supply existing images as model references only when the user asks to use references and the available tool supports image inputs.
4. If no suitable image is available or the image-generation tool cannot accept references, follow the written visual direction above.

## Title placement and crop safety

- Prefer the left side or an upper corner, with an upper-centred title as an alternative. Keep the title well away from every edge.
- Never place the title near the bottom. The site's layout can crop lower text.
- Leave generous negative space around both title and subject. Keep essential content roughly 20% inset from the edges.
- Put the title over a quiet area with clear contrast. Keep every line, letter, and descender inside the safe area.
- Compose for a landscape display and for narrower or centre-cropped previews.

## Generate, save, and integrate

1. Build a prompt containing the article-derived scene, exact title, landscape framing, title position, crop-safe margins, reference-image direction, and exclusions.
2. Use an image-generation tool only in response to an explicit image request and only when a compatible tool is available in the current session. Copilot does not guarantee image generation in every environment; do not invent a model, configuration, or API. If generation is unavailable or fails, report that and provide manual visual guidance when useful. Do not present a prompt or placeholder as a generated image or automatically retry.
3. Check for an existing file with the proposed name before generating. Derive a lowercase kebab-case filename from the article title. Never overwrite an existing image without the user's permission; choose a different descriptive suffix if needed.
4. Save the finished image under `_static/images/`. Prefer JPEG when the tool supports it and preserve the actual image format.
5. Inspect the generated image for article relevance, exact title spelling, legibility, extra text, robots, composition, and unsafe cropping. Report any visual or crop limitation that cannot be verified.
6. When creating an image for a post, update only its front matter `image:` field to `/images/<filename>`, unless the user asked for a standalone image. Preserve all other article content and metadata.
7. Before editing a post, follow `.github/instructions/post.instructions.md` and `.github/skills/voice-skill/SKILL.md`. After editing a post, run `.github/skills/post-edit-checks/SKILL.md`.
8. Verify that the saved file exists and the post's `/images/` reference maps to it. Do not claim responsive-layout verification unless the actual rendered layout was inspected.
