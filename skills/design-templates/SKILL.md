---
name: design-templates
description: Design a new JamFrame template from a description with JamFrame's AI design agent, using the workspace's brand colours, fonts and logo, place the layers of a new one yourself without AI credits, or change an existing one, with small changes (a text, colour, font, picture, size, position or its pages) made directly and a restyle made by the design agent. Use when the user wants a new template (a social post, carousel, story, thumbnail, document or animated video) or wants a saved one edited, restyled, resized, rewritten, extended with slides or animated, wants a Canva design turned into a template, wants to go back to an earlier version of one, or wants templates copied, renamed, put in folders or deleted.
license: MIT
compatibility: Needs the JamFrame MCP server (https://app.jamframe.com/mcp) connected to the agent.
metadata:
  openclaw:
    homepage: https://jamframe.com
---

# Design templates with JamFrame

JamFrame's design agent lays out text, shapes and the user's own images (brand logo, brand images, a reference image) into a template, and saves it in the workspace. Where a photo fits it uses a free stock photo from Unsplash, or a stand-in image, for example for the user's own product or for a person who is quoted. It doesn't generate pictures, video or audio. Rendering can fill every photo slot with the user's own picture.

## Design a new template

1. Call `generate_template` with a `prompt` that says what it's for, the content and the style, for example "Instagram post announcing our summer sale, 30% off, bold and playful".
   - `size`: a preset id such as `instagram-post`, `instagram-story`, `linkedin-post`, `youtube-thumbnail` or `a4-portrait`, or `WIDTHxHEIGHT`. The default is 1080x1350.
   - `pages` for a carousel, `video: true` for an animated template (render it as `mp4`).
   - `brand`: the workspace's brand library is used by default (empty? `import_brand_from_website` fills it from the user's own website); pass `false` for none, or explicit `colors`, `fonts` and `logo`.
   - `referenceImageUrl`: a public image to recreate or take inspiration from, only when the user gives one.
2. It takes 15–30 AI credits and up to about 100 seconds. If the answer has a `jobId` instead of a template, call `generate_template` again with only that `jobId`.
3. If the user wants no stock photos, say so in the `prompt`. When the design has some, `message` ends with the photographers' names: pass them on to the user.
4. Tell the user the template's name, its parameters (the values they can change when rendering), the AI credits used, and the editor link. To get files, render it with `render_template`.

## Make a template yourself, without AI credits

`create_template` makes a template from the layers you give it. Use it when the user wants to save AI credits, or wants a simple or exactly described layout. For a design worked out for them, use `generate_template`.

1. Plan the page first: its `size`, a margin (about 7% of the width), one clear heading, two or three colours and one or two fonts. Take the user's own from `list_brand_assets`.
2. Send `name`, `size` and `pages`. Each page has a `set` (its `backgroundColor` or `backgroundImage`) and `layers`, bottom to top: `{"type": "text", "set": {"content": "Summer sale", "x": 80, "y": 120, "width": 920, "fontSize": 96, "fontWeight": 700, "color": "#1f2937", "paramKey": "title"}}`. `set` takes the same properties as in `update_template_layers`.
   - A text needs `content`, `x`, `y`, `width` and `fontSize`; its height follows from the text. Other layers need `x`, `y`, `width` and `height`.
   - Give every layer that should change per render a `paramKey`. An image with `src: "placeholder"` is an empty photo slot.
3. If one layer can't be made, nothing is saved and the error names it: fix it and send everything again.
4. Read `notes`, then look at the result with `render_template` (render credits) and fix what is off with `update_template_layers`.

## Use a stock photo

For a photo the user doesn't have: a place, food, nature, things, people at work. No credits.

1. First ask for, or look in `list_brand_assets` for, the user's own picture when it is about their product, shop, work or team. A stock photo must not pass for those, and a stranger must not seem to be a customer who recommends them.
2. `search_photos` with a few plain words, best in English, and the `shape` of the slot. Choose by what each photo shows; when a numbered picture of them all follows, look at it. Leave room for the text. `page` has more.
3. `add_photo` with the chosen `id` puts it in the brand library and returns its `url` and `credit`. Only add a photo you will use.
4. Use the `url` as `src` or `backgroundImage` in `create_template` or `update_template_layers`, or for one render in `render_template`. Put a half-transparent shape between a photo and text on it.
5. Tell the user the `credit`, and suggest naming the photographer when they publish.

`remove_background` and other AI changes don't work on stock photos.

## Turn a Canva design into a template

1. Ask for the design's public view link: in Canva, **Share**, "Anyone with the link", "Can view", **Copy link**. Only import a design the user made or may use.
2. `import_canva_design` with that `url` takes about a minute. If the answer still says `queued` or `running`, call `get_canva_import` with its `importId`.
3. Tell the user which values they can change, and what `warnings` says: which fonts were replaced, and what couldn't be read. The plan limits how many imports there are a month; a failed one doesn't count.

## Change a template

First pick the tool:

| The user wants | Tool | AI credits |
| --- | --- | --- |
| New values in one file, with the template left as it is | `render_template` with `modifications` (the render-templates skill) | none |
| A change you can name yourself: a text, colour, font, picture, size or position, a table's rows, a layer added, hidden or deleted | `get_template_layers`, then `update_template_layers` | none |
| Pages: add, copy, move or delete one, or another size for all of them | `update_template_pages` | none |
| A design decision: a restyle, new slides with new content, an animation | `edit_template` | 10–30 |

### Small changes: update_template_layers

1. `get_template_layers` with the `templateId` lists each page's layers, bottom to top, with their `id` and settings. Find the layer by its text, name or type. If several could match, ask.
2. Send everything the user asked for in one `update_template_layers` call. `changes` is a list, made in order: `{"action": "update", "layerId": "…", "set": {"content": "Winter sale", "color": "#e11d48"}}`. The other actions are `add`, `delete`, `reorder` and `page` (a page's background, name and video settings).
   - Change only what was asked. Colours are hex. A picture's `src` is the `url` of a file in the brand library (`list_brand_assets`; upload it first, or add a stock photo with `add_photo`).
   - A table's `rows` and `columns` replace all of them, so send every one that should stay.
   - To style some of the words in a text (one word red, a bigger price, a line through the old one), set `styledWords`: `[{"text": "50%", "color": "#e11d48", "fontWeight": 700}]`. Each entry adds to the style its words have; `null` takes one off. Keep the text in one layer, without HTML tags in `content`. For words that change with every render, put a variable in the text and style that, by its name with the double braces.
   - Leave `paramKey` alone, and don't delete a layer that has one, unless the user asks: renders that fill it by that key would stop working.
3. It is all or nothing: if one change can't be made, nothing is saved and the error says why. Fix that change and send all of them again.
4. It saves over the workspace template (the design from before is kept as a version: see below). Pass `saveAsCopy: true` to keep the original as it is. A library template is always saved as a copy: use the new `id` in the answer from then on.
5. Read `notes`: they say what is worth a look, such as a text that probably no longer fits. Fix it or tell the user. `check_template` looks the whole template over, without credits. To show the result, render it (render credits).

### Pages: update_template_pages

- `changes` is a list, made in order: `{"action": "copy", "page": 2, "position": 5}`. The actions are `add` (an empty page), `copy`, `move`, `delete` and `resize` (`{"action": "resize", "size": "instagram-story"}`, every page unless `page` names one). Page numbers count as the changes before left them.
- To add a slide in the same style, copy one, then change its texts with `update_template_layers`: the answer lists the copy's new layer ids.
- `resize` lays the layers out again for the new shape. For one render in another size, leave the template alone and pass `size` to `render_template`.
- Render requests and workflows name pages by number (`page2@title`). If the template is in use, tell the user that adding, moving or deleting pages changes which page they fill. Name the page and get the user's OK before you delete one.

### Bigger changes: edit_template

- Call `edit_template` with the `templateId` and an `instruction` ("restyle it in our brand colours", "turn it into a 5-slide carousel", "animate it as a video"). `page` says which page the instruction is about.
- It saves over the workspace template. Unless the user clearly wants the original replaced, confirm first or pass `saveAsCopy: true`. Library templates are always saved as a copy.
- It takes 10–30 AI credits. Parameter keys stay the same unless the instruction is about them.

## Remove a picture's background

If `remove_background` is among your tools (not every app has it), it cuts the subject out of a photo, by its `assetId` or a public `imageUrl`, and adds the result to the brand library as a transparent PNG. It takes 1 AI credit; the original stays. Put the new picture's `url` in the template with `update_template_layers`, or in one render with `render_template`.

## Go back to an earlier version

Every change to a template keeps the design from before as a version.

- `list_template_versions` lists them, newest first, with the time, who saved it and its name if it has one.
- `restore_template_version` makes one the design again. Say which one it is (its time or name) and get the user's OK first: later renders, workflows and forms use it. The design it replaces is kept too, so this can be undone the same way.
- `save_template_version` keeps the design as it is now under a name, for example before a big change.
- Library templates have no versions.

## Copy, rename, file and delete

- `duplicate_template` copies a template, the user's own or a library one.
- `update_template_details` renames one of the workspace's templates or moves it to a `folder` by name (`null` takes it out; `createFolder: true` makes a new folder).
- `list_template_folders` lists the folders, and `rename_template_folder` renames one. `delete_template_folder` deletes a folder and keeps its templates: get the user's OK first.
- `delete_template` deletes one for good, with its versions and public links. Name the template and get the user's OK first. If something still uses it, the answer says what: tell the user, and pass `evenIfInUse: true` only when they still want it gone.

## What these tools don't do

- They don't change plans and billing; the user does that in the JamFrame app.
- They don't make photos or illustrations from a prompt. When the user only wants a picture, don't call them. If they want a post or banner around a picture, offer a design with a photo slot they can fill, with their own picture or a stock photo (`search_photos`, then `add_photo`).
