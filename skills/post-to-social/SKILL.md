---
name: post-to-social
description: Post JamFrame renders to the user's connected social accounts (LinkedIn, Bluesky, Instagram, Facebook Pages, Threads, YouTube, X and Pinterest directly, and TikTok and more through Buffer), now, at a set time or as a draft, check each account's result, list, change or cancel posts that haven't gone out, try a failed one again, and report how posts performed, together or one by one. Use when the user asks to publish, schedule or draft a social post with a JamFrame template, render or media URLs, to see, move, change or cancel scheduled posts, or asks how their posts did.
license: MIT
compatibility: Needs the JamFrame MCP server (https://app.jamframe.com/mcp) connected to the agent.
metadata:
  openclaw:
    homepage: https://jamframe.com
---

# Post to social accounts with JamFrame

JamFrame posts to social accounts the user connected in the JamFrame app. These tools can't connect new accounts.

## Before posting

1. `list_social_accounts` lists the connected accounts with their `id`, platform, name and `status`. An account with `needs_reconnect` can't post until the user reconnects it in the app. A `sandbox` account only simulates posting.
2. Pick the media:
   - a template rendered as part of the post: `templateId` and `modifications`, as for `render_template` (several pages post as a carousel where the platform has one; a `pdf` posts as a LinkedIn document);
   - an earlier render: `renderId` from `render_template` or `list_renders`;
   - public image, video or PDF URLs: `mediaUrls`.
3. Confirm with the user, in one message, the accounts, the caption (and any per-platform caption), the media, and when it goes out (now, `scheduledAt` with `timezone`, or a draft). A post can't be taken back once a platform has published it.

## Post

- Call `publish_post` with `accountIds`, `caption` and the media. Add `scheduledAt` (ISO 8601; without an offset it is read in `timezone`, such as `Europe/Paris`) to schedule it, or `draft: true` to save it in the app without posting.
- Platform options go in `options`, for example `{"linkedin": {"firstComment": "…"}}` or `{"youtube": {"title": "…", "privacy": "unlisted"}}`. `firstComment` works for LinkedIn and for Facebook Pages (`{"facebook": {"firstComment": "…"}}`) and is a good place for a link. If a Facebook post comes back with a warning that the first comment failed, the post is out: tell the user to connect the Page again in the app. A TikTok account connected directly gets the post in its TikTok inbox as a draft: tell the user to open the notification in the TikTok app to add a sound, choose who can see it and post it. Leave `privacyLevel` out.
- Every account is checked first. If any account can't take the post, nothing is posted and the answer lists every problem: relay them and suggest the fix (for example `format: "jpeg"` for Instagram, or a shorter caption for X).
- Each account a post goes to uses the organization's posting credits (shared by all its workspaces): 1, or 10 for X (50 when the text has a link; posting to X is on paid plans). Rendering a template as part of the post costs the usual render credits.

## After posting

Posting is asynchronous. `get_social_post` with the `postId` shows each account as `queued`, `rendering`, `publishing`, `published` (with its link) or `failed` (with the reason). One account failing doesn't stop the others.

`retry_social_post` sends a post again to the accounts it failed on (or to one, with `accountId`). Accounts that have it already are left alone. Fix the reason first: an account that needs reconnecting is reconnected in the JamFrame app, and a caption or picture that doesn't fit needs a new post. Get the user's OK, because this posts publicly. If the answer says the platform didn't confirm the last try, the post may be there already: ask the user to look at the account, and pass `evenIfUnconfirmed: true` only when they say it isn't.

## Scheduled posts and drafts

- `list_social_posts` lists the workspace's posts, newest first, with the start of each caption, its time and each account's status. Use `status`: `queue` for what is still to go out, `drafts`, `published`, `attention` for posts with a problem, or `canceled`.
- `update_social_post` changes a scheduled post or a draft: send the `postId` and only what should be different (`scheduledAt`, `caption`, `accountIds`, the `modifications` of its template). The rest stays. Read the post with `get_social_post` first. To schedule a draft, send `draft: false` with a `scheduledAt`. `publishNow: true` sends a post right away, which can't be taken back: get the user's OK.
- `cancel_social_post` with the `postId` stops a scheduled, queued or draft post. It can't be undone, so name the post (caption, time and accounts) and get the user's OK first. In a post that is going out now, only the accounts that haven't started are canceled. A published post can't be taken back.

## How posts did

`get_social_analytics` gives totals for a date range (28 days up to today by default): impressions or views, reach, likes, comments, shares, saves, clicks and engagement, each with the change against the previous period. `include: ["daily"]` adds one row per day; the default `insights` add the top posts (with links), the best weekday and hour to post, and a per-platform comparison. Filter with `platform` or `accountIds`. A `null` metric means the platform doesn't report it, not zero. The range is limited to the plan's history.

`get_social_post_analytics` gives the numbers of one post, by `postId` (from `list_social_posts`) or by its `permalink`: totals per account, what it gained each day, and `usualForThisAccount`, the averages of the account's other recent posts. Compare with those instead of guessing what is good. A `note` says why there are no numbers, for example because the post is new.
