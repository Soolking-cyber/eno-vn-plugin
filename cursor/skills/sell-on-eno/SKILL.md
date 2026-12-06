---
name: sell-on-eno
description: "List and manage a shop's items, rentals, services or jobs on eno.vn: create listings that go live, fix refusals, mark sold, import or sync a catalogue, and read views and leads. Use when a seller wants to post, update, sync or measure their listings."
---

# Sell on eno.vn

Start with get_shop to confirm which shop this connection acts for.

## Post one listing

1. Take `category_slug` from list_categories; rooms and flats to let go under "rentals".
2. create_listing with a title that names the item and what sets it apart, the price in VND (a job's pay as `salary_m`, millions a month), the `district`, and photos as public image URLs: 3 from different angles for most categories, 1 for a service, none for a job. Write the description in the seller's words. No phone number in the title and no contact details in the text: eno shares the shop's phone with a buyer in chat.
3. Read the answer: `verified` true means it is public now; `held` true means it waits for eno's licence check; otherwise eno checks it first. Give the seller its `url`.
4. A refusal names its reason and creates nothing: `photos_min` or `photo_required` (add photos), `location_required` (add the district), `duplicate_listing` (update that listing instead), contact details in the text (take them out).

## Keep listings current

- get_listing before update_listing, then send only the fields to change. Leave `images` out to keep the photos; sent, it replaces the whole set, so to add a photo send the current ones plus it.
- When it sells, set_listing_status `sold`; out of stock, `hidden`; back on sale, `active`.
- delete_listing is for good: ask the seller first, and prefer `hidden`.

## Many listings

- bulk_create_listings for new rows without ids of your own; a bad row fails alone, with its reason.
- sync_catalogue matches your own `external_id`. Mode "partial" is the default; "full" hides every active listing missing from the payload, so confirm with the seller before using it.
- register_webhook to be told when listings change, once the shop owner has confirmed the address and the events: a delivery cannot be recalled. The signing secret is never given to you: send the owner to its `secret_page` to copy it.

## Measure

analytics_summary gives the totals and analytics_listings the views and leads by day. Views without leads: look at the price and the first photo. Few views: a clearer title and better photos.
