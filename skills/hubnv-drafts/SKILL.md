---
name: hubnv-drafts
description: Make or change HubNV forms and their questions, set up a storefront, storefront listings, Ad Materials and NV Campaign drafts, connect the person's own domain to a website, or hand ad work and spending to NV. Use when the person asks to build a form, open a shop, add or edit a listing, write ad copy, plan a campaign, boost or change ads, or put their domain on their site.
---

# HubNV drafts

Find the business first: `companies__list`, then `company__tools`. Use only the tools in its `canUse`; for one in
`cannotUse`, tell the person its reason.

**Forms**
1. New form: `forms__create` with the title and its questions. Pass `siteId` to use that website's look.
2. Change one: `forms__read` first for question ids and `draftVersion`, then `forms__update_questions` with every
   change in one `ops` list, passing that `draftVersion`. If it says the form changed, read it again and redo the
   changes.
3. Choice questions take the full list of `options` each time.
4. A live form can be reworded here; it can't lose or retype questions. Changes show once the person publishes
   (`forms__publish`, `confirm: true`).

**Setting up a storefront** (when `storefront__create_listing` says there is none)
1. `storefront__set_up` with the shop's title and currency.
2. `storefront__create_product_type` for each kind of item sold, then `storefront__add_field` for its details and
   `storefront__create_category` for how it's browsed. Check `storefront__list_categories` before adding one.
3. Draft a few listings (below) and show them.
4. `storefront__finish_setup` puts the shop live on every published website and makes its inquiry form. Only with
   the person's yes (`confirm: true`); pass `navLinkSiteId` if they want a Shop link in a website's menu.

**Storefront listings**
1. `storefront__create_listing` makes a draft. The description is plain text.
   - Details, photos and variants on a draft: `storefront__catalog` for the field and option keys, then
     `storefront__set_listing_fields`, `storefront__add_photos` (library files from `library__search`) and
     `storefront__create_variant`.
   - Featuring: `storefront__feature_listings`, for listings made here. Changing a category
     (`storefront__update_category`) shows at once on a live shop, so only with `confirm: true`.
2. To edit a draft listing, use `storefront__update_draft_listing` and name only the fields that change.
3. A live listing changes at once. Use `storefront__update_published_listing` with `confirm: true`, only after the
   person agrees to the exact change.

**Ad Materials**
1. `marketing__create_material` saves a material pending; the person approves it in HubNV.
2. `marketing__create_pack`, then `marketing__attach_material` for approved materials. Packs made here can be renamed
   or changed; other packs are changed in HubNV.

**Handing work to NV**
Ad results and spending stay in HubNV. For a boost, an ad change, launching a campaign or anything else these tools
don't do, `nv__handoff` with the request in the person's words. Give the person the returned link: NV plans it there and
they approve it. `nv__handoff_status` says where it stands.

**NV Campaigns**
1. `campaigns__create_draft` with a name and dates (starting tomorrow or later). Add the goal, channels and budget if
   the person gave them.
2. It posts and spends nothing. The person launches it in HubNV.

**Domains**
1. Use `sites__connect_domain` only for a domain the person owns and a site with no domain yet, with `confirm: true`.
2. Give them the returned records to add at their registrar, exactly as returned. Running it again with the same
   domain re-checks it.

Say what was made or changed, with its id. Before asking for a yes, show it: `previews__show` with its kind (`form`,
`listing`, `nvCampaign`) and id. Never publish or make a live change the person didn't ask for.
