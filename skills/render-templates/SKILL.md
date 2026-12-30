---
name: render-templates
description: Render JamFrame templates into images, carousels, PDFs or MP4 videos. Use when the user wants to find one of their JamFrame templates (or a template-library design), see which values it takes, fill it with their text, photos or brand assets, render it once or for every name or product on a list, set up the brand library from a website, follow a video render, or check render credits and past renders.
license: MIT
compatibility: Needs the JamFrame MCP server (https://app.jamframe.com/mcp) connected to the agent.
metadata:
  openclaw:
    homepage: https://jamframe.com
---

# Render templates with JamFrame

JamFrame renders designs the user made once (templates) with new values. Every tool works in the one JamFrame workspace the user chose when connecting. Renders come from the template's own layout; no AI model is involved. To design a new template or change one, see the design-templates skill.

## Find and inspect a template

1. `list_templates` lists the workspace's templates first, then the template library. Pass `source` (`workspace`, `library` or `all`) and `query` (what it is or is for, in one or two words, such as `invoice` or `coffee shop`; or its name) to narrow it down, and `cursor` with the previous `nextCursor` for the next page.
2. Match the user's wording to a template. If several could match, ask which one they mean.
3. `get_template` returns its pages (size, video duration), whether it is animated, its parameters and `exampleModifications`. Use the parameter keys exactly as listed, and keep each text within its `maxChars` (about how many characters its box holds).

## Render

- Call `render_template` with `templateId`, `modifications` and `format`:
  - `png` (default), `jpeg` or `webp`: one URL per page, so a multi-page template gives a carousel.
  - `pdf`: one file with every page. For a print shop, the `pdf` argument takes `bleed` (`"3mm"`), `cropMarks: true`, `outlineText: true` when the shop asks for outlined text, and `cmyk` with the shop's colour profile (`"fogra39"` in Europe, `"gracol2013"` in the USA) when it asks for a CMYK file.
  - `mp4`: one video, the pages playing as scenes. Suggest it for animated templates.
- Modification keys: `title` sets every layer with that key; `page2@title` only page 2; `title.color`, `title.fontSize` or `badge.hidden` override a style; HTML in a text styles some of its words (`Save <b style="color:#e11d48">50%</b> today`); `audio` replaces a video's soundtrack (MP4 and WebM) and `audio.volume` (0–1) sets its volume. A video template with a voiceover script lists a `voiceover` parameter: the script already says the values you send, so leave it out to keep it; send `voiceover` (one paragraph per page, `{{keys}}` filled from the same values) only to replace it, and `voiceover.voice` to pick another voice.
- A `table` parameter (an invoice's items, or a repeating group with `"repeat": true`, drawn once per item) takes one row or item per line, cells split by `|` in the order of its `columns`. An image key's `.autoCrop` (`{"photo.autoCrop": true}`) crops that picture around its faces and main subject, for free.
- `includePages` renders only some pages, `scale` (1–3) sharpens images, `quality` (1–100) sets JPEG and WebP compression.
- `warnings` lists keys that match nothing; mention them so the user can fix a typo. It also lists a text that is too long for its box (cut off, or drawn smaller than the layer's `minFontSize`), with about how many characters fit: tell the user, and shorten that text before the next render.
- Give the user the URLs and the credits used.

## Many at once

For one file per person, product or date (certificates, name tags, price cards), call `render_template_batch` once instead of `render_template` again and again: `rows` has an entry per file with its `modifications` and a `name`, and `modifications` beside it holds what is the same in all of them.

- Up to 25 rows and 50 pages in one call, as images or PDFs. Send a longer list in several calls.
- Say how many credits it takes first (one per image or PDF page). If the user hasn't seen the design with their details yet, render one with `render_template` and show it before the rest.
- Give the user each row's link by its name. `failed` rows say why and cost nothing; send `notRendered` rows again in a new call.
- For a list that lives in a sheet or keeps growing, offer a workflow instead (the run-workflows skill).

## Videos that take longer

An MP4 that takes more than about a minute comes back with `status` `queued` or `running` and a `jobId`. Call `get_render_job` with it right away, in the same answer: it waits up to 100 seconds for the video to finish. Call it again while `status` is still `queued` or `running`, up to three times in all. Then:

- `succeeded`: give the URL and `duration`.
- `failed`: give the `error` (a failed render costs nothing).
- `canceled`: the job was canceled and nothing was charged.
- Still `queued` or `running` after three calls: tell the user the video is still rendering, give them the render log link from the `note`, and say they can ask you to check again in a minute or two.
- Any other status: tell the user what it says instead of checking again.

## Brand assets

- `list_brand_assets` lists logos and images, videos, audio, fonts and brand colours. Filter with `kind` or `tag` (for example `logo`, `brand-color`, or a website domain), or search with `query`.
- Use an image URL as an image parameter's value, a video URL for a video parameter, an audio URL as `audio`, a colour's `hex` as a `.color` (text) or `.fill` (shape) override, and a font's `family` as `.fontFamily`.
- `import_brand_from_website` fills the library from the user's own website: logos, main colours and fonts. Offer it when the library is empty and the user has a website, then show what it found.
- `upload_brand_asset_from_url` adds a public file to the library, and `add_brand_color` a colour. Only use them when the user asks to add one.
- `update_brand_asset` renames or retags a file or colour. `delete_brand_asset` deletes one for good: get the user's OK first. If something still uses it, the answer says what: tell the user, and pass `evenIfInUse: true` only when they still want it gone.

## Credits and history

- Each image or PDF page uses 1 render credit and each second of video 1 credit. Before a large render (many pages or a long video), say what it will cost.
- `get_workspace_status` gives the plan and `remaining` credits (`null` means no limit) and when the period ends.
- `list_renders` lists past renders with their files, newest first; filter by `status` or `templateId`.

## What these tools don't do

- They don't connect social accounts or change plans and billing. The user does those in the JamFrame app.
- They don't generate pictures, video or audio from a prompt. If the user asks for one, offer to design a template or fill one of theirs instead.
