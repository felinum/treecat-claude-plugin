# Treecat recipes

Each recipe follows the ground rules in SKILL.md: name the accounts, preview and wait for "yes", confirm with the token, then report with `get_job_status`.

The names below are script functions (`treecat.<name>(args)`), except the photo tools (SKILL.md rule 10). Do a recipe's reads in `run_query` and its changes in one `run_script`: where a step says a function "previews" or "confirms", that preview is its line in `run_script`'s one preview, and the seller's "yes" sends `run_script`'s token (the code need not be sent again).

## Change every item matching a search

1. `search_inventory` with the filters the user described (e.g. `listed_on: ['ebay']`, `listed_for_more_than_days: 90`, `platform: 'ebay'`). Its answer has `found` (every match, not only this page) and `selection`: the search itself.
2. Pass that `selection` (as it is; `except_item_ids` leaves items out) to the write instead of `item_ids`, e.g. `delist_item` with `selection` and `platforms`. Its preview is the app's own: how many items match now, the first ones, the per-store counts and the toolbar's checks.
3. After "yes", the change goes to every item matching when it runs; if the count changed since the preview, the confirmation answers with a fresh preview instead. `get_job_status` on the `request_id` counts the jobs by status and lists failed ones first.

## The app's other multi-item buttons

Matching, Fix duplicates, Scheduled Actions and Sales each have their page's own multi-item button, as a function. Each previews with the page's confirm (how many groups, schedules, sales or products it reaches) and is checked again when confirmed; a count that changed gives a fresh preview.

- Several recommendations: `review_match_group` with `action` and `recommendation_ids` (up to 25). Everything at or above an accuracy: `accept_matches_by_accuracy` (its `request_id` goes to `get_job_status`). `clear_dismissed_matches` lets dismissed groups be recommended again.
- The whole Fix duplicates queue: `resolve_duplicates` with `select_all` (`except_group_ids` leaves groups out).
- Existing relist schedules (Scheduled Actions): `manage_relist_schedules` with `rows` (item and marketplace) and `set_frequency`, `pause` or `cancel`. Setting a schedule on inventory items is `set_relist_schedule`.
- Sales: `get_sales` returns a `selection` (the same sales as the Sales page's search, whole days); `confirm_sale_quantity` takes it, or `sale_ids`.

## Do a bulk job in one script

1. `run_query` to find the items, e.g. `return (await treecat.search_inventory({ listed_on: ['ebay'], not_listed_on: ['mercari'], per_page: 50 })).items.map((i) => i.item_id)`; page with `page` while `found` says there are more.
2. `run_script` with the changes, at most 25 items per call (200 for `delist_item` and `delete_item`):

   ```ts
   const accounts = (await treecat.list_accounts({ platform: 'mercari' })).accounts;
   const ids = ['…'];
   for (let i = 0; i < ids.length; i += 25) {
     await treecat.crosslist_item({ item_ids: ids.slice(i, i + 25), targets: [{ platform: 'mercari', account_id: accounts[0].account_id }] });
   }
   ```

3. Show the preview, wait for "yes", then send the token to `run_script`. Report each change's outcome and quote the `request_ids`; follow them with `get_job_status` in `run_query`.

## Crosslist items to more marketplaces

1. `search_inventory` to find the items (e.g. listed on eBay, not listed on Mercari: `listed_on: ["ebay"]`, `not_listed_on: ["mercari"]`).
2. `list_accounts` to see which accounts can take them.
3. `crosslist_item` with `item_ids` and `targets`. The preview lists every listing that would be created, the exact account, and anything skipped (already listed, a job in progress, missing required fields on that marketplace, an account that needs reconnecting).
4. If items are skipped for missing fields: `get_listing_form` for that marketplace, fill the missing values, `validate_listing`, `edit_listing`, then crosslist again.
5. After "yes", confirm and report with `get_job_status`.

## Create a listing from scratch

1. `get_listing_form` for each target marketplace. Use the field names and option values exactly as returned. Categories, conditions and shipping options come from the form, never from memory. When the user has several accounts on a marketplace, pass the `account_id` the listing goes on: per-account fields (eBay business policies, Whatnot shipping profiles) follow it. Read what the form says around a field too: a suggested value (an empty field takes it), why a field has no options (often a signed-out account), a notice, and the `format` of variations or variants.
2. Pick the category one level at a time: while its `category` entry says `complete: false`, choose from `next_options` (or narrow them with `option_search` on the category field), send `choose.values` with your pick, and call `get_listing_form` again. A finished category can add required fields (eBay Author, Poshmark Size, shipping details): fill those too before saving.
3. Fill the values from what the user gave you and ask for anything required that's missing. Fields marked `rich_text` take HTML: `<p>` per paragraph, `<br>`, `<strong>`, lists. A field with its own `format` follows it instead: eBay's description keeps any HTML exactly as sent, so a full template with tables, inline styles and images works (no scripts, forms or iframes). Some dropdowns load their options from earlier answers (Facebook's package weight needs the price and category; its carrier needs the weight): pass those in `values` and call `get_listing_form` again to see the options.
4. Amazon and Walmart start from their catalog panel (the form's `catalog` entry). Amazon's form is locked until a catalog product is matched: put `amazon_catalog_lookup` (the ASIN, EAN, UPC or ISBN) in `values`. Walmart: `walmart_catalog` `"check"` looks the Product ID up on walmart.com, then `{"action": "use", "item_id": …}` lists on the page found; the entry lists what the panel offers now.
5. `validate_listing`, and fix what it reports.
6. `create_listing`, each listing with its `account_id` when one was picked (the answer names the account each listing is on). Saving alone runs at once; with `list_after` or `schedule` it previews first, then confirm. Photos go in the same call: the ones the user attached in the chat in `photos`, public links in `photo_urls`, the first being the cover. Each must be a JPEG, PNG, WebP or GIF of at most 15 MB (HEIC and similar are converted); one that fails stops the whole create, nothing is saved or listed, and the answer names it. If the answer says the photos are still uploading, the same request again a minute later creates the item without uploading them twice.
7. Changing an existing listing: put every field change for that platform into one `edit_listing` call, so the user confirms once instead of once per field. A listing that is not on an account yet takes the `account_id` given to `edit_listing`; one already on another account is moved with `move_listing`.

## Change a title, description or other field of a listing

1. `search_inventory` for the item, then `get_listing_form` with its `item_id` and the marketplace: the title is the form's title field, with its current value and length limit.
2. `edit_listing` with only the changed fields, e.g. `{"title": "<new title>"}`. Without `push` it saves in Treecat at once, as the product page's Save does.
3. To change the live listing too, add `push: true`: it previews the update (old → new) and runs once the user confirms. Several items: `push_updates` after saving each.
4. The item's Treecat notes are not a listing field: `get_item` shows them and `edit_notes` saves the whole text (pass the current notes plus any addition).

## Look at and edit an item's photos

1. `get_images`: every photo with its size, alt text and whether it is an edit, and a preview of each as an image (up to the app's budget per answer; the ones past it come one at a time with `image`). `previews: false` only lists them. Each photo is named as the user counts it and by its position, `photo 3 (position 2)`: `image` and `to` take the position (the photo number minus 1), and `current_url` (that photo's url) makes a change refuse rather than touch another photo.
2. `manage_images` changes them. Its `edit` is the photo editor's Save on one photo (same slot, the original kept): `crop`, `rotation` (absolute, clockwise), `brightness` (50–150) and `alt_text`. Every Save crops: a photo never edited opens at 1:1 and zoom 1.3, so even an alt-text-only edit crops it. To keep the whole photo, pass `crop` `area` `{x: 0, y: 0, width, height}` with the size from `get_images` (width and height swapped after a 90° or 270° rotation).
3. An edit that keeps the whole photo saves at once, as the editor does. One whose Save would cut part of the photo off, and every `remove_background`, come back first as the photo as it would be saved, how much of it the Save keeps, and a token; nothing is saved until the token is sent back after the user's "yes". `preview_first` asks for that look on any `edit`, `replace` or `restore_original`.
4. `replace` puts one new photo (one link in `photo_urls`, or one attached photo in `photos`) into a slot, keeping its alt text unless `alt_text` is given. `restore_original` puts back the photo a slot held before its first edit, replacement or background removal (the original `get_images` names), keeping the alt text; on a photo never edited it is refused.
5. Photos must show the real item. Light, crop, rotation and background edits are fine; altering the item itself (hiding flaws, changing logos) can get listings removed, so say so if the user asks for that.

## Are my photos good? (the photo coach)

1. `review_photos` with the `item_id`: each photo as a preview image, named `photo 3 (position 2)`, with what the Treecat app measured (size, square or not, brightness, sharpness, background, alt text), near-duplicate pairs, and how the photos fit each marketplace (how many photos each one takes, Poshmark's square cover). Long galleries come a page at a time: pass the answer's `next` as `cursor` for the rest.
2. Read it with the rubric at the end of the answer. Hard rules come from measurements (under 500 px on the short side, a non-square cover for Poshmark, photos past a marketplace's limit) and are facts to fix. Soft signals (dark, blurry, busy background, near-duplicates) are hints: look at the preview before calling a photo bad. The thresholds are provisional.
3. Propose a short plan in plain words: which photo makes the best cover, a better order, which photos to retake and why, duplicates to drop, light edits (brightness, crop, rotation), alt text, and flaws worth mentioning in the description. Name only photos the review listed. Never invent or generate photos: a weak photo gets a retake suggestion.
4. Once the user approves, apply the photo changes with `manage_images` (`set_primary`, `move`, `delete`, `edit` with brightness, crop, rotation or alt text), or `bulk_photos`, for several changes in one approved step. Flaw notes go into the description only through `edit_listing`, with the user's approval of the exact wording.

## Change photos on many items at once

1. `get_images` on each item (or `get_item`) for its photos and their urls. `bulk_photos` names photos by url, never by position, so a photo moved or replaced since then refuses its item instead of changing another photo.
2. `bulk_photos` with up to 25 items, each once, each with its changes: `reorder` (every photo the item keeps, by url, in the new order; it does not change the cover), `set_primary` (the cover, which also moves first), `alt_text` (`[{url, alt_text}]`; only the alt text changes, the photo is not re-saved or cropped), `remove_background` (at most 5 photos per call across all items) and `delete`.
3. The first call is a preview: each item's changes in words (`photo 3 (position 2)`), the photos after, each background removal's result as an image, the items that would not change and why, and a token. Background removals run for the preview, and their results are kept 10 minutes; nothing is saved yet. Show it to the user and wait for their "yes".
4. The same arguments with the token save it: each item on its own, whole or not at all, with no second background removal. The answer gives each item's outcome: done, or not changed with the reason (its photos changed since the preview, a previewed background removal expired, a url that is not its photo). Preview the items that were not changed again if the user still wants them. If the answer is "still working", the same call a minute later returns the result; nothing is done twice.
5. The changes are saved in Treecat only: the answer names each item's live listings that still show the old photos, and the `push_updates` calls that send them.

## Turn photos into listings

1. `start_photo_listing` with the photos the user attached in the chat (`photos`) or public https photo links (`photo_urls`): JPEG/PNG/WebP, at least 500×500, at most 10 MB each, up to 100.
2. Poll `get_photo_job` until it is waiting for review, then show the user the products the AI grouped (title, price, category, which photos). Products and photos are numbered from 1 with the index `accept_photo_listing` takes: `product 2 (index 1)`, `photo 7 (index 6)`.
3. Make the edits they ask for, then `accept_photo_listing` only after they approve the final list.

## Prices

- Exact prices now: `update_price` on ONE marketplace, with each item's new price.
- "10% off", "end in .99", "on Friday", "drop $2 every week until $15": `reprice`, as the app's Reprice dialog. Give `set_price` or `change_by` (`lower`/`raise`, `amount`, `percent`/`dollars`, optional `end_cents`), and `when`: `now` (add `update_live_listings` to send it to the live listings), `on_date`, or `repeat` with `every_days` and a `stop` (lowering: `min_price` or `percent_below_original`; raising: `max_price`). Dated changes need the user's IANA `time_zone`; they run at 9:00 AM there. The preview shows each listing's prices; only live listings change.
- Marketplace limits apply as in the app (for example Mercari $1–2,000, Poshmark whole dollars of at least $3).

## Different values on many items (the Table view)

1. `search_inventory` for the items. `get_listing_form` for the marketplace gives the field names (the table's columns) and the option values.
2. `edit_table_cells` with one entry per cell: `item_id`, `platform`, `field`, `value`. The value is what the user would enter in the cell: text or a number, true/false for a checkbox, the option value for a select, a category's leaf value or its full path, a date as YYYY-MM-DD; null or "" empties the cell. Up to 200 cells on 25 items, each cell once.
3. Cells on one item save at once, as the table's Save does. On several items the preview is the app's dry run: each cell old → new, and the cells the table refuses with the reason (a pending listing, a read-only column, a value the field does not take, a field the category leaves out, unapplied product page edits). Show it and wait for "yes"; the token saves only the cells the preview would save, and an item changed in the meantime fails as a conflict, so preview again.
4. It saves in Treecat only. The live listings the answer names change on the marketplace with `push_updates`, one marketplace per call (it previews first).
5. The same value on many items is `bulk_edit_fields`.

## Schedule listings

1. `crosslist_item` (or `create_listing` for a new item) with `schedule`: `when: on_date` and a `date`, or for several items `when: spread` with `start_date`, `end_date` and `every_days`. Pass the user's IANA `time_zone`; every day runs at 9:00 AM there.
2. Nothing lists now and the agent doesn't need to be running yet; items already listed or on a disconnected store are skipped on their day.
3. `list_scheduled_actions` shows what is waiting (and relist schedules); `manage_scheduled_action` pauses, resumes or cancels one.

## Quantity, archive and moving accounts

- `set_quantity`: the preview is the quantity dialog's review, what each marketplace does with the new stock (0 delists on some and leaves others live at 0; raising from 0 can publish listings). Pass that on before the user says yes. The same number as now is refused, as in the dialog.
- `archive_item` delists first by default; `unarchive_item` puts one archived item back in the active inventory (its listings stay delisted; `crosslist_item` lists them again).
- `move_listing`: the preview names the account each listing leaves and the one it goes to. On eBay, one item at a time, `store_category_id` / `store_category_2_id` pick the destination Store categories (an id, `""` for None, `null` for Automatic); left out, the preview shows the dialog's own pick.
- When the app refuses because something is still running (`in_progress`: an action on a selected item, a matching or Fix duplicates run), say so and try again once it has finished.

## Refresh stale listings

- Once, now: `relist_item` (only live listings; keeps each listing's relist schedule).
- Repeatedly: `set_relist_schedule` for ONE marketplace, every N days (floors: Poshmark 61, Facebook 14; maximum 365), or `every_days: 0` to stop.

## "It sold but it's still listed somewhere"

1. `audit_problems`, or `run_problems_audit` to re-scan recent sales first (it runs at once, like the page's Run audit, and returns the fresh list).
2. Show the suggested fixes and `fix_problems` the ones the user approves.
3. If an item keeps failing, `list_recent_jobs` with its `item_id` shows its history; `get_job_status` explains each failure and links to Treecat Help.

## Duplicates and matching

- Same product listed separately on different marketplaces: `find_matches` → show the group and its score → `review_match_group` (accept links them into one item; dismiss if they aren't the same). `calculate_matches` starts a fresh calculation.
- Two Treecat items for one product: `find_duplicates` (`scan_duplicates` first for a fresh run, which replaces the current groups) → `resolve_duplicates` (keep the right one; approving deletes the others permanently and needs the extra permission).

## Sales

- "What sold overnight / this month": `get_sales` for the range, with per-platform totals. Each sale has an `item_id` for `get_item`.
- Missing sales: `sync_sales` (quick by default; full re-fetches history).
- Profit: `get_sales` gives each paid sale's costs and profit (USD) and a `profitability` total with how many sales have costs entered; a cost not entered counts as $0. `set_sale_costs` enters or clears a sale's cost of goods, marketplace fees, shipping cost and promotion fees (saves at once; a cost the seller sets is never replaced by an import).

## Answer a question about Treecat

1. `search_help` with the user's question (add `marketplace` when it's about one).
2. Answer from the excerpts and link each section you used, e.g. https://wiki.treecat.io/agent-offline.
3. `get_help_article` for the whole article when needed. If nothing matches, say so and point to https://wiki.treecat.io/get-help.

## Edit Treecat Help (admins only)

1. Find the article: `search_help` or `wiki_list_articles`.
2. `wiki_get_article` for its exact source (front matter + Markdown) and `saved_at`.
3. Edit only what was asked. Keep the front matter and the slug; write for sellers, use the exact labels from the app in bold with arrows (**Settings → Marketplaces**), put the direct answer first, and keep `<!-- screenshot: … -->` placeholders (you can't add images). For a new article, write the full front matter (copy the shape of an existing one).
4. Never copy customer names, emails, store names or ticket quotes into an article, even when the admin pastes a support email as the source.
5. `wiki_propose_change` with the full source, a one-line summary, and `base_saved_at`. It returns a review link; nothing is live yet.
6. Give the admin the link and a short list of what you changed. They publish, edit first, or discard on that page.
