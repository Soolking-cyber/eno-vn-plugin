# eno.vn for Claude Code

![eno.vn](.claude-plugin/icon.png)

[eno.vn](https://eno.vn) is a marketplace in Vietnam: rentals, motorbikes, furniture, electronics, services and jobs. This plugin connects Claude Code to eno.vn's hosted MCP server (`https://eno.vn/api/mcp`), so it can search the marketplace, answer your chats and offers, and run your eno.vn shop for you.

## What you need

An eno.vn account. Searching needs none; chats and offers need any eno.vn account; running a shop needs a business account with a shop.

## Setup

Add the marketplace and install the plugin:

```
/plugin marketplace add Soolking-cyber/eno-vn-plugin
/plugin install eno-vn@eno-vn
```

Searching works straight away. To answer chats or run your shop, sign in: run `/mcp`, choose `plugin:eno-vn:eno-vn` and **Authenticate** (or run `claude mcp login plugin:eno-vn:eno-vn` in a terminal). eno.vn's sign-in opens in your browser: check that it names Claude Code, choose what to allow, and you are connected. Claude Code keeps the sign-in in secure storage; you can disconnect it at any time in Settings › Privacy on eno.vn.

## Try it

- "Find a 2-bedroom apartment to rent in Thảo Điền under 25 million VND a month on eno.vn."
- "Do I have unread messages on eno.vn?"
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
| `list_conversations`, `get_conversation`, `contact_seller`, `send_message` | Read and answer your chats; messages show starting "🤖 AI:" |
| `make_offer`, `decline_offer` | Make or counter a price offer you confirm, or decline one; accepting stays your own step in the eno.vn app |
| `search_docs`, `get_doc` | eno.vn's developer documentation |

Each tool is marked as read-only or as one that makes changes. It acts only for the account you signed in with and the permissions you allowed. eno.vn handles no payment: no tool buys, pays or takes money.

## Skills

- `find-a-rental`: find a flat, house or room to rent and narrow the list down.
- `sell-on-eno`: post, update, sync and measure your shop's listings.
- `chat-and-offers`: read and answer your chats, and make, counter or decline offers.

Full reference: [eno.vn/developers/mcp](https://eno.vn/developers/mcp).

## Privacy and terms

The plugin itself stores nothing and sends nothing anywhere except eno.vn. What eno.vn does with your shop's data is in its [privacy policy](https://eno.vn/privacy); use is under its [terms](https://eno.vn/terms).

## Support

Email [support@eno.vn](mailto:support@eno.vn) or see [eno.vn/help](https://eno.vn/help).
