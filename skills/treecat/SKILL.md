---
name: treecat
description: Run a reseller's store through the Treecat connector (MCP server https://mcp.treecat.io/mcp) across eBay, Poshmark, Mercari, Whatnot, Etsy, Facebook Marketplace, Shopify, Amazon, Walmart, WooCommerce and Depop. Use whenever the user mentions Treecat, their reseller inventory, listings, crosslisting, delisting, relisting, repricing, sales, matching or duplicates, or asks how something in Treecat works. Covers finding items, creating and editing listings with the marketplace forms, crosslisting, scheduling, repricing, relisting, bulk edits, photos-to-listings, problems, sales and job status, and answering Treecat questions from Treecat Help with links. Treecat admins can also propose changes to Treecat Help.
---

# Working with Treecat

Treecat keeps one inventory and lists each item on many marketplaces. In the connector, an **item** (`item_id`; the app calls it a product) has one **listing** per marketplace account. Everything you do goes through the same code the Treecat web app uses, so the rules, defaults and limits are the app's.

## Scripts: how you reach most of Treecat

The connector lists a few tools; the rest of Treecat is functions a script calls as `treecat.<name>(args)`, one per action, named like the tools in the table below.

- `treecat_api` with no arguments lists the functions (name, read or write, title); with `names` or `query` it returns their TypeScript declarations (arguments, limits, what they return). Read a function's declaration before its first use.
- `run_query` runs a script that only reads. `run_script` runs a script that may change things. A script is the body of an async function (JavaScript or TypeScript): `const r = await treecat.search_inventory({ not_listed_on: ['mercari'] })`, loops, `Promise.all`, `console.log`, `return`. One script can do a whole job, so prefer it to many separate calls.
- In `run_script`, reads run for real and every write is **recorded**: it resolves to `{ planned, preview }`, and its result is not available to the script. The answer is one preview of all the recorded changes and one `confirmation_token`.
- Limits per script: 90 s, 500 Treecat calls, 50 changes (each can cover many items), output cut at 40,000 characters; one script at a time. A confirmed script counts as one change per minute, and all its items count against the day's item allowance up front: a plan past what is left today applies nothing.

## Ground rules (always)

1. **Name the account before any change.** Read `list_accounts` first and say which account (marketplace + username) each change goes to. An account marked "needs reconnect" can't be written to; tell the user to reconnect it in **Settings → Marketplaces**.
2. **One preview, one "yes".** Show the user `run_script`'s preview in plain words (what changes, which items, which accounts, anything skipped, and the app's own notes: stores it leaves out, what each marketplace does with a new quantity) and wait for their explicit "yes". Then send `run_script` the **token alone** (Treecat keeps the recorded changes): they are applied in order, without running the script again, each re-checked by its own tool; one whose preview no longer holds is reported as not applied, with its current preview. Never confirm on the user's behalf. If they want something different, change the script and preview again. Changes the app saves at once (saving a listing without listing it, notes, labels on one item…) are in the same preview and are made only after the "yes".
3. **At most 25 named items per write call** (a script can make several calls). For every item matching a search, `search_inventory` answers with `selection` (the search itself), which the many-item writes take instead of `item_ids`: one preview shows the count, the first items and the app's checks, and the items are those matching when it runs (a changed count at confirmation gives a fresh preview). Prices, scheduled listing, promotions, photo and Table view changes take named items only. `delist_item` and `delete_item` take up to 200 items, so a bulk delist or delete is one call with every item the user picked.
4. **Changes are queued.** The applied answer gives each change's `request_id`. Quote them, then read `get_job_status` (in `run_query`) to report the outcome. Failed jobs come with a plain-language reason, what to do, and a `learnMore` link to the matching Treecat Help section; pass that link on.
5. **Use the forms, never invent values.** To create or edit a listing: `get_listing_form` → fill values with the exact field names and option values it gives → `validate_listing` → `create_listing` / `edit_listing`. Never make up a category, condition or shipping code.
6. **Some actions need an extra permission** the user turns on when connecting ("Allow deletes, moves and quantity changes"): deleting, moving, setting quantity, AI autofill (billed), eBay promotions (ad spend), Etsy renewals ($0.20 fee), approving duplicates, cancelling a bulk action, cancelling a running scheduled listing or repricing, cancelling a Walmart order line, and auction returns. If a call says it's missing, explain how to reconnect with it; don't work around it.
7. **Questions about Treecat itself go to Treecat Help.** For "how do I…", "why does…", "what does this error mean", call `search_help` first and answer from it, linking the section URL of every article you used. `get_help_article` (a script function) returns the whole article. If Treecat Help has nothing, say so instead of guessing.
10. **Photos go through tools**, which show them as images: call `get_images`, `review_photos`, `get_photo_job`, `manage_images` and `bulk_photos` directly, each with its own preview and token where it changes something (`manage_images` and `bulk_photos` are not script functions). `create_listing` and `start_photo_listing` are tools too (they take photos attached in the chat) and also script functions.
8. **Privacy.** Don't repeat buyers' personal details; sales data excludes buyer names and addresses on purpose.
9. **Depop has the app's account-safety limits.** It is offered like any marketplace, but the app takes it one item per request (a change of several items that includes Depop is refused, in the app's words: send each Depop item on its own), and it has no Reprice, no Select all (`selection`), no scheduled listing and no Import of picked items. The previews and refusals say so; follow them rather than working around them.

## Which function for what

Names below are script functions (`treecat.<name>` in `run_query` / `run_script`) unless rule 10 makes them tools.

| The user wants to… | Functions |
|---|---|
| Find items | `search_inventory` (free text + filters: listed / not listed on, status, account, age), then `get_item` |
| List an existing item on more marketplaces | `crosslist_item` (now, or with `schedule`: on a date, or several items spread over dates) |
| Create a new listing, or edit one (title, description, price, SKU, any field) | `get_listing_form` → `validate_listing` → `create_listing` / `edit_listing` (`push` to update the live listing); photos in `create_listing` (`photos`, `photo_urls`) or later with `manage_images` |
| The item's own notes (Treecat only, never on a marketplace) | `get_item` shows them, `edit_notes` saves them |
| Throw away a form's unsaved draft, or blank a form | `discard_edits` (`reset` back to the saved values; `clear` previews first) |
| Pull listings' current fields, status or quantity back from the marketplaces | `import_listings` |
| See an item's photos, crop, rotate, brighten or replace one, remove a background, put an original back, set alt text | `get_images` (the photos as images); `manage_images` changes them (`edit`, `replace`, `remove_background`, `restore_original`, add, move, delete) |
| "Are my photos good?": cover, order, retakes, duplicates, alt text, flaws to mention | `review_photos` (previews, measured facts, marketplace fit and a rubric), then `manage_images` for the photos and `edit_listing` for flaw notes, with the user's approval |
| The same photo changes on many items: a new order, the cover, alt text, background removals, deletions | `get_images` on each item, then `bulk_photos` (up to 25 items, one preview and one confirmation; photos by their url) |
| Turn photos into listings | `start_photo_listing` → `get_photo_job` (review) → `accept_photo_listing` |
| Copy content from one marketplace to others | `autofill_listing` (AI recommendations optional, billed) |
| Change prices | `update_price` (exact prices now); `reprice` (set a price or change by an amount or %, optionally ending in .99; now, on a date, or every few days until a stop rule) |
| Push saved changes to live listings | `push_updates` |
| Take listings down | `delist_item` (e.g. everywhere except where it sold) |
| Refresh old listings | `relist_item` (now) or `set_relist_schedule` (every N days) |
| See or stop what is scheduled (listings, repricing, relists) | `list_scheduled_actions` → `manage_scheduled_action` (pause, resume, cancel); `manage_relist_schedules` for several relist rows at once (set frequency, stop, cancel) |
| Change many fields at once | `get_bulk_edit_form` → `bulk_edit_fields` |
| Different values on different items (the Table view: this price here, that title there) | `edit_table_cells`, then `push_updates` for the live listings it names |
| Move listings to another account on the same marketplace | `move_listing` (eBay, one item: the destination Store categories too) |
| Quantity | `set_quantity`, `confirm_quantity` |
| Labels, copies, archive, unarchive, delete, unmatch | `manage_labels`, `duplicate_item`, `archive_item`, `unarchive_item`, `delete_item`, `unlink_listing` |
| Link listings that are the same product | `find_matches` → `review_match_group` (one id, or `recommendation_ids` for several); `accept_matches_by_accuracy` (every recommendation above an accuracy); `clear_dismissed_matches`; `calculate_matches`; `link_listings` for one item |
| Duplicates | `find_duplicates` → `resolve_duplicates` (`group_ids`, or `select_all` for the whole queue); `scan_duplicates` for a fresh run |
| Sold but still listed elsewhere, other problems | `audit_problems` (`run_problems_audit` re-scans first) → `fix_problems` |
| Sales and performance | `get_sales`, `sync_sales`, `set_sale_costs`; `confirm_sale_quantity` (sale ids, or the `selection` `get_sales` returns) |
| What happened to an action / an item | `get_job_status`, `list_recent_jobs` (with `item_id` for one item's history); `control_bulk_action` to pause/resume/cancel |
| Poshmark closet sharing | `list_closet_shares`, `save_closet_share`, `manage_closet_share` |
| Walmart orders, eBay auction returns | `walmart_order_action`, `confirm_auction_return` |
| eBay Promoted Listings, renewing expired Etsy listings (both cost money; extra permission) | `apply_ebay_promotion`, `renew_etsy_listing` |
| Account settings, notifications | `update_account_settings`, `list_notifications`, `mark_notifications_read` |
| How Treecat works, error meanings | `search_help`, `get_help_article` |

The listed tools and every function's declaration: [reference/tools.md](reference/tools.md). Step-by-step recipes for common requests: [reference/recipes.md](reference/recipes.md).

## For Treecat admins: editing Treecat Help

If the signed-in user is a Treecat admin, four more script functions exist: `wiki_list_articles`, `wiki_get_article`, `wiki_propose_change` (in `run_script`), `wiki_list_proposals`. You never publish. You propose, and the admin reviews and publishes at the link you hand back. See the "Edit Treecat Help" recipe.
