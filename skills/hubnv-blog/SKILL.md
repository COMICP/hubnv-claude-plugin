---
name: hubnv-blog
description: Write, preview and publish full posts on a HubNV business's website blog. Use when the person asks for a blog post or article, to edit one, or to put one live.
---

# HubNV blog posts

1. Find the business: `companies__list`, then `company__tools`; use only the tools in its `canUse`. `blog__list_posts`
   shows the blog, its categories and its posts. If it says the business has no blog, tell the person it is set up in
   HubNV and stop.
2. Write from what you know about the business: `company__profile`, and `sites__page` for how its pages are built.
   Never invent prices, dates, quotes or results; leave out what you can't check.
3. For photos, search the library: `library__search` with `type: image`. Use the returned ids as
   `featuredImageFileId`, or as an image block's `fileId`.
4. `blog__create_draft_post` with the title, an excerpt, a category if one fits, and `sections`: each section a
   `name` and `blocks`, each block a `blockType` and `content` as `sites__page` shows a block's. Start with a few
   sections of headings, text and images.
5. Show it before asking. The draft comes back with its review link and its photos; give the person both.
   `previews__show` with `kind: blogPost` shows it again later.
6. To change it, `blog__read_post` first, then `blog__update_draft_post` with only the fields that change and the
   `version` it read. `sections` replaces the whole body, so send every section. If it says the post changed, read it
   again and redo the change. If the read says the body is too long to edit here, change only the other fields.
7. Publish only after the person agrees to that post: call `blog__publish_post` without `confirm` first, with the
   `version` from the create, edit or read whose result you showed them. If it names facts to check, ask the person to
   check them, then call it again with `confirm: true` and the same `version`. If it says the post changed, read it,
   show the person again and ask again. For someone who can't publish, it is sent for approval instead; say so.

A short post for the blog's feed, beside Facebook and Instagram, is a social post (see hubnv-posts). On a scheduled
task, draft and preview only. Never publish a post the person hasn't seen.
