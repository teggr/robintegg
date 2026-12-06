---
name: article-generation
description: Generate a landscape editorial cover image for an existing blog article, using its title and subject plus the site's established image style. Use when asked to create an article, blog post, or featured image.
---

# Article image generation

Create one article-specific cover image. This skill describes a workflow; loading it alone is not a request to generate an image.

## Read the article

1. Read the complete target article, including its front matter. If the article or target file is unclear, ask the user to identify it.
2. Use the article's exact title as the only visible text. Do not silently rewrite, shorten, or add text. If the title is too long to render clearly, ask the user how they want to handle it.
3. Derive a single visual scene or metaphor from the article's main subject and central point. Prefer a specific, tangible idea over a collage of every section.

## Match the site's visual style

- Use a landscape composition with a polished magazine-editorial feel: deliberate art direction, striking but controlled lighting, restrained colours, tactile detail, and confident framing.
- Take broad inspiration from Bloomberg business photography and Vogue editorials. Do not copy a particular photograph, cover, campaign, masthead, logo, or branding.
- Prefer photographic scenes and tangible objects over diagrams, dashboards, generic technology clip art, or busy collages.
- Do not include robots unless the user specifically asks for them, including for AI-related articles.
- Show only the article title and the image. Exclude subtitles, section names, labels, captions, explanatory copy, magazine furniture, logos, and incidental legible writing.

## Use previous article images as references

1. Look in `_static/images/` for 1-3 suitable existing article covers, preferring images from related posts that show the established editorial style.
2. When the image-generation tool supports reference images, provide these as visual-style references. They are references for overall art direction and image treatment only; do not repeat their title text, subjects, compositions, or article-specific details.
3. If no suitable image is available or the tool cannot accept references, follow the written visual direction above and say so only if it affects the result.

## Title placement and crop safety

- Prefer the left side or an upper corner, with an upper-centred title as an alternative. Keep the title well away from every edge.
- Never put the title near the bottom. The site's layout can crop lower text.
- Leave generous negative space around both title and subject. As a starting point, keep essential content within the central 60% of the image, with roughly 20% inset from the edges.
- Put the title over a quiet area with clear contrast. Keep every line, letter, and descender inside the safe area.
- Compose for a landscape display and narrower or centre-cropped previews. Do not assume that a generous margin guarantees safety; inspect the actual site container if a preview is available.

## Generate, save, and integrate

1. Confirm OpenCode's `generate_image` tool is available. Inspect the available image models with the model catalog (`type: "image"`) and choose an active model from a connected provider. A catalog entry alone does not prove the provider credentials are valid; use `/connect` to connect or repair provider access rather than asking the user to paste credentials into a file.
2. Set the project default in its existing `opencode.json` or `opencode.jsonc`, preserving all unrelated settings:

   ```jsonc
   {
     "$schema": "https://opencode.ai/config.json",
     "experimental": {
       "image_generate": {
         "model": "<available-provider>/<available-image-model>"
       }
     }
   }
   ```

   In this repository, `.opencode/opencode.json` currently uses `openai/gpt-image-2.6-flare`, which was available and worked for the latest article cover. Recheck the catalog before reusing that model; do not assume documentation examples such as `openai/gpt-image-2` are available. When the project default is set, call `generate_image` without a per-call model override so OpenCode uses that default.
3. Build a prompt containing the article-derived scene, exact title, landscape framing, title position, crop-safe margins, reference images, and exclusions. Pass suitable reference images through the tool's `images` argument and an explicit destination through `path`, for example `_static/images/<article-title-slug>.jpg`.
4. Check for an existing file with the proposed name before generating. Derive a lowercase kebab-case filename from the article title. Never overwrite an existing image without the user's permission; choose a different descriptive suffix if needed.
5. Provider charges may apply. The image tool runs in the background: use its completion notification, do not poll or check for the file while it is running, and do not repeat the request automatically. On success, use the exact saved path and actual file extension reported by the tool. If it fails, report the error; for an invalid credential, ask the user to connect or repair the provider with `/connect` before trying again.
6. Save the finished image under `_static/images/`, the repository's physical image directory. Prefer JPEG when the tool supports it. Keep the file extension consistent with the actual image format; do not rename a PNG to `.jpg` without converting it.
7. When creating an image for a post in this repository, update only its front matter `image:` field to `/images/<filename>`, unless the user asked for a standalone image without editing the post. Preserve all other article content and metadata.
8. Inspect the generated image for article relevance, exact title spelling, legibility, extra text, robots, composition, and unsafe cropping. Verify the saved file exists and the post's `/images/` reference maps to it. Do not claim responsive-layout verification unless you inspected the actual rendered layout.
9. After editing a post, load and run `post-edit-checks`. If PowerShell is unavailable, perform the relevant file and front matter checks manually and say the script was not run.
10. Report the generated asset path and, if integrated, link the updated article. Mention any visual or crop limitation that could not be verified.
