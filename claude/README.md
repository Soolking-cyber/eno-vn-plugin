# eno.vn for Claude Code

![eno.vn](.claude-plugin/icon.png)

[eno.vn](https://eno.vn) is a marketplace in Vietnam: rentals, motorbikes, furniture, electronics, services and jobs. This plugin connects Claude Code to eno.vn's hosted MCP server (`https://eno.vn/api/mcp`), so it can search the marketplace and run your eno.vn shop for you.

## What you need

- A shop on eno.vn (a business account).
- A Partner API key for that shop. Create one on eno.vn under **Dashboard → Developers**. It starts with `eno_live_`.

The key stays on your machine. Claude Code keeps it in secure storage; it is sent only to `https://eno.vn/api/mcp` as a bearer token, and no tool takes it as an argument.

## Setup

Add the marketplace, install the plugin, then enter your API key when Claude Code asks for it:

```
/plugin marketplace add Soolking-cyber/eno-vn-plugin
/plugin install eno-vn@eno-vn
```

## Try it

- "Find a 2-bedroom apartment to rent in Thảo Điền under 25 million VND a month on eno.vn."
- "Show my eno.vn listings and which ones are on sale."
- "Mark my listing for the Honda Vision as sold."
- "How many views and leads did my eno.vn shop get last week?"

## Tools

| Tool | What it does |
| --- | --- |
| `search_listings`, `get_listing_details`, `list_categories` | Search what is for sale or rent in Vietnam and read one listing |
| `get_shop`, `update_shop` | Read or edit your shop's profile |
| `list_listings`, `get_listing` | Read your own listings, any status |
| `create_listing`, `update_listing` | Post or edit one listing; public image URLs are re-hosted on eno.vn |
| `set_listing_status`, `delete_listing` | Put a listing on sale, mark it sold, hide it, or delete it |
| `bulk_create_listings`, `sync_catalogue` | Create many listings at once, or keep eno.vn in step with your own catalogue by your own ids |
| `analytics_summary`, `analytics_listings` | Views and leads, for the shop and per listing per day |
| `list_ads`, `get_ad_stats` | Your shop's ads on eno.vn and their results |
| `list_webhooks`, `register_webhook`, `delete_webhook` | Signed events when your listings change |
| `search_docs`, `get_doc` | eno.vn's developer documentation |

Each tool says whether it only reads or also changes your shop, so Claude asks you before a change. Everything is limited to the one shop behind the key and to the scopes the key was given. Messaging buyers and sellers needs a person's own eno.vn sign-in and is not available with an API key.

## Skills

- `find-a-rental`: find a flat, house or room to rent and narrow the list down.
- `sell-on-eno`: post, update, sync and measure your shop's listings.

Full reference: [eno.vn/developers/mcp](https://eno.vn/developers/mcp).

## Privacy and terms

The plugin itself stores nothing and sends nothing anywhere except eno.vn. What eno.vn does with your shop's data is in its [privacy policy](https://eno.vn/privacy); use is under its [terms](https://eno.vn/terms).

## Support

Email [support@eno.vn](mailto:support@eno.vn) or see [eno.vn/help](https://eno.vn/help).
