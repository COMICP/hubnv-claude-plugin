---
name: hubnv-edit-site
description: Edit a HubNV website - text, buttons, sections, page titles and search text, theme - as a draft the person reviews, then publish only when they say so. Use when the person asks to change their website.
---

# Editing a HubNV website

1. Find the site: `companies__list`, `company__tools` (use only the tools in its `canUse`), `sites__list`.
2. Read before writing: `sites__read` for the pages, then `sites__page` for the page you will change. Use the ids it
   returns.
3. Make the smallest edit that does the job:
   - one field: `sites__set_field` (dotted path, e.g. `items.1.answer`)
   - a whole block: `sites__update_block`
   - a new block or section: `sites__insert_block`, `sites__insert_section`
   - a form on a page: a block with `blockType: nvform` and `content: {formId}`, the form's id from `forms__list`
   - a page's title, address or search text: `sites__update_page_meta`
   - the header or footer: read it with `sites__header_footer` (with the draftId once there is one), then
     `sites__update_chrome_element`, `sites__insert_chrome_element` or `sites__update_band`
4. Edits land in a draft of their own; the edit's reply gives its name. Nothing is live. After editing, read the page again with the draftId
   the edit returned, and tell the person what changed. Show it with `previews__show` (`kind: site`, the site id,
   `draftId`, and `page` for a page other than home).
5. Publish only when the person says to: `sites__publish` with `confirm: true`. If it returns warnings, show them and
   ask; pass `acceptWarnings: true` only if they agree.

If an edit is refused as hard to read, it lists colors that read on that background: use one. Only if the person
wants the color anyway, ask them, then repeat the edit with `acceptHardToRead: true`.

If an edit says the site changed since it was read, read it again and redo the change. Never guess ids.
