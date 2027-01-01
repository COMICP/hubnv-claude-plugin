# HubNV for Claude

Run your HubNV businesses from Claude. Ask for a status check across your websites, forms, storefront, requests and
NV Campaigns; read your latest leads, how your posts performed and a performance summary from HubNV's own figures; edit
a website, header and footer included (changes land in a draft of their own for you to review); draft Facebook,
Instagram and Google Business Profile posts, full blog posts, forms, a storefront and its listings, Ad Materials and NV Campaigns; see a preview of
each before you decide; connect your own domain; and schedule or publish when you say so. Anything that needs ad results or spending
goes to NV, HubNV's assistant, as a request you review and approve in HubNV.

## Connect

1. Add the plugin, then open its Connectors tab and connect **HubNV**. Or, in Claude, add a custom connector with the
   address `https://mcp.hubnv.com/mcp`.
2. Sign in with your HubNV login and select **Allow**.

Claude sees only the businesses you can open in HubNV, with your role's permissions. It asks before it publishes
anything, and it cannot delete your websites, forms, listings, posts or campaigns, boost a post, change billing, spend
on ads or change your team. Disconnect any time in
HubNV under Settings → Connected apps.

## What the HubNV server's tools can do

The plugin uses one server, HubNV's own (`https://mcp.hubnv.com/mcp`). Most of its tools read or save drafts. The
forms tools return each form's id and public id, and a form goes on a website page by its form id. A website edit
that would make text hard to read on its background is refused with colors that read, unless you say to keep it. These
ones change something live, and each runs only when called with confirmation, after you agree:

- **Publish:** publish a website, a form, a storefront listing or a blog post; schedule a Facebook, Instagram or
  Google Business Profile post, which then goes out at its time; edit a listing that is already live; finish storefront setup.
- **Take down:** take a website offline, or unpublish a storefront listing.
- **Change live settings:** update the business's saved details (contact, address, hours, links), change a form's
  settings, change a storefront category, and connect a domain to a website.
- **Send:** set a form's webhooks, which sends each new form response to the web addresses you give. Two tools send a
  message inside HubNV without confirmation: handing a request to NV, HubNV's assistant, and reporting a problem to
  HubNV support.

What the tools cannot do:

- **Pay:** no tool spends money or buys anything. Ad spend and paid work go to NV as a request, and nothing is charged
  until you approve NV's quote in HubNV.
- **Delete:** no tool deletes a website, page, form, listing, post, campaign or file. Draft edits can remove a block or
  field from a draft, and nothing changes live until it is published.
- **Change access:** no tool changes your team, roles, plan or billing.

Which tools you can use depends on your role and the business's plan.

## Skills

- **hubnv-site-status**: a status check for one business.
- **hubnv-leads**: recent form responses.
- **hubnv-edit-site**: draft website edits, then publish on request.
- **hubnv-posts**: draft Facebook, Instagram and Google Business Profile posts, preview them, and schedule them
  when you agree.
- **hubnv-blog**: write full blog posts for the website, preview them, and publish them when you agree (or send them
  for approval).
- **hubnv-drafts**: new forms and questions, setting up a storefront and its listings, Ad Materials, NV Campaign drafts,
  connecting a domain, and handing ad work or spending to NV.
- **hubnv-daily-check**: a short check-in for a scheduled task.

Help: https://hubnv.com/documentation/account/connected-apps

## License

MIT. See [LICENSE](LICENSE).
