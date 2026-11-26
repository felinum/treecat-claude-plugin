# Treecat tools and script functions

<!-- Generated from the Treecat MCP server by `npm run skill:reference`. Do not edit by hand. -->

The Treecat connector lists 11 tools. Most of Treecat is reached from scripts: `run_query` (reads only) and `run_script` (changes: one preview and one `confirmation_token` for all of them, see SKILL.md) call `treecat.<function>(args)`, and `treecat_api` returns any function's declaration. The listed tools are the ones a client feature needs (chat attachments, photos shown as images, the photo card, Treecat Help) and the three script tools. A function's name is also its tool name: an assistant whose tool list predates scripts can still call it by name.

## Listed tools

### `treecat_api` (read-only)

Documents the functions scripts call as treecat.<name>(args) in run_query and run_script: one for each Treecat action (search inventory, items, listings and their forms, crosslisting, prices, delisting, relisting, scheduling, photos, labels, sales, jobs, problems, duplicates, matching, closet sharing, account settings). With no arguments it returns the index: one line per function with its name, whether it reads or writes, and its title. With names or query it returns those functions as TypeScript declarations: arguments with their descriptions and limits, and what each returns.

Inputs:

  - `names` (optional): array — Exact function names, e.g. ["search_inventory", "update_price"]
  - `query` (optional): string — Keywords; the 8 best-matching functions are returned

### `run_query` (read-only)

Runs a script that reads the seller's Treecat data and changes nothing: only the functions that read exist on treecat here (treecat_api lists them). The code is the body of an async function, in JavaScript or TypeScript (types are removed, not checked): `await treecat.<function>(args)` calls a Treecat function with one object of arguments and resolves to its structured data; a call Treecat refuses throws a TreecatError (code, message, hint); `console.log` output and the value the code returns come back. Calls can run together with Promise.all. There is no network, file system, timer or module loading. Returns { result, logs, calls: [{ fn, ms, ok }] }. Limits per run: 90 s, 3 s of processing, 64 MB of memory, 500 Treecat calls; the return value and console output together are cut at 40,000 characters (marked --- TRUNCATED ---). One script runs at a time per seller.

Inputs:

  - `code`: string — The script: the body of an async function (JavaScript or TypeScript)

### `run_script`

Runs a script that may change the seller's store, with every function on treecat (treecat_api lists them). The code is the body of an async function, in JavaScript or TypeScript (types are removed, not checked): `await treecat.<function>(args)` calls a Treecat function with one object of arguments and resolves to its structured data; a call Treecat refuses throws a TreecatError (code, message, hint); `console.log` output and the value the code returns come back. Calls can run together with Promise.all. There is no network, file system, timer or module loading. Its reads run for real. Its writes are recorded, not made: each resolves to { planned, preview } with that tool's own preview, and the script cannot use a write's result. Without confirmation_token the answer is the script's result and one preview of every recorded change, in order, each with its items and accounts, plus one confirmation_token; nothing has changed. The token, sent alone, applies the recorded changes in order, without running the script again (Treecat keeps them): each goes through its own tool, which checks it again, so one whose items changed since the preview is not applied and its current preview is shown. The answer gives each change's outcome and the request_ids get_job_status follows. Code sent with the token that is not the code it previewed applies nothing and returns a preview of that code instead. A script without writes answers as run_query does. A script records at most 50 changes. Confirming counts as one change against the per-minute limit, and every item of every change counts against the day's item allowance before anything is applied: a plan past what is left today applies nothing. Limits per run: 90 s, 3 s of processing, 64 MB of memory, 500 Treecat calls; the return value and console output together are cut at 40,000 characters (marked --- TRUNCATED ---). One script runs at a time per seller.

Inputs:

  - `code` (optional): string — The script: the body of an async function (JavaScript or TypeScript). Needed without confirmation_token; with it, optional
  - `confirmation_token` (optional): string — Empty: runs the script and returns its preview; nothing changes. The token from that preview applies the changes the seller approved; the code need not be sent again.

### `search_help` (read-only)

Searches Treecat Help (wiki.treecat.io), the official help articles, for how Treecat works: setup, the Treecat agent, connecting marketplaces, importing, listing and crosslisting, automatic delisting, relisting, matching and duplicates, pricing and billing, and what error messages mean. For "how do I…", "why does…" and "what is…" questions about Treecat. Returns the best-matching article sections, each with a url to that exact section and an excerpt; get_help_article returns a whole article.

Inputs:

  - `question`: string — The seller's question or keywords, e.g. "agent keeps going offline"
  - `marketplace` (optional): `ebay` / `mercari` / `poshmark` / `whatnot` / `amazon` / `etsy` / `facebook` / `shopify` / `walmart` / `woocommerce` / `depop` — Only articles about this marketplace
  - `limit` (optional): integer — How many sections to return (default 6)

### `create_listing`

Creates a new Treecat item from values for one or more marketplaces (one form per platform, from get_listing_form), with optional photos, and can list it right away. Photos: public https links (photo_urls, or images as {url}) and photos attached in the conversation (photos), in that order; the first is the cover. Before anything is saved, each one passes the product page gallery’s checks (JPEG, PNG, WebP or GIF, at most 15 MB; HEIC and similar become JPEG) and is uploaded to Treecat; a photo that fails stops the whole create, with or without list_after or schedule, and the answer names it. The same photos sent again within 10 minutes reuse that upload instead of uploading them again; every create still makes its own item. Saving uses the product page Save: a platform whose form is valid saves Ready to list; an incomplete one saves as a Draft. Each listing goes on the account picked for it (account_id), else the platform’s default account, and the answer names the account each one is on. With list_after, only valid platforms are listed. With `schedule` (when on_date), the valid platforms are instead scheduled to be listed on that day at 9:00 AM in the seller’s time zone, as the product page’s List dialog does (one item cannot be spread over dates). Saving only runs at once, as the product page’s Save does. With list_after or schedule (the List dialog), without confirmation_token it returns a preview (per platform: the account, valid or the missing fields, what will be listed) and a token, and changes nothing.

Inputs:

  - `listings`: array — One entry per marketplace, each with that platform’s form values
  - `images` (optional): array — Public https photo links as {url}, in order, before any photo_urls; the first photo is the cover
  - `photo_urls` (optional): array — Public https photo links, in order, after any images
  - `photos` (optional): array — Photos attached in the conversation, in order, after any links
  - `list_after` (optional): boolean — List on every platform whose form is valid, after saving
  - `schedule` (optional): object — List on a date instead of now (implies list_after); the List dialog’s Scheduling section
  - `confirmation_token` (optional): string — Empty: returns a preview and changes nothing. The token from that preview, sent with the same arguments, applies the change the seller approved.

### `start_photo_listing`

Starts Image Autofill (Inventory → Image Autofill) from photos: public https links (photo_urls) or photos attached in the conversation (photos). Treecat downloads them: JPEG/PNG/WebP (HEIC, AVIF and TIFF are converted to JPEG), each at most 10 MB and at least 500×500, up to 100. The AI groups them into products and drafts each one. Nothing is created until the seller reviews the products (get_photo_job) and accepts them (accept_photo_listing). platforms: where the drafts go; accounts picks the account per platform (default: the default account). Without confirmation_token it checks every photo and returns a preview (with the photos converted and the ones under 500×500) and a token, and changes nothing.

Inputs:

  - `photo_urls` (optional): array — Public https photo links
  - `photos` (optional): array — Photos attached in the conversation, after any photo_urls
  - `platforms`: array
  - `accounts` (optional): object — platform → account_id (list_accounts)
  - `confirmation_token` (optional): string — Empty: returns a preview and changes nothing. The token from that preview, sent with the same arguments, applies the change the seller approved.

### `get_photo_job` (read-only)

Without job_id: the latest Image Autofill jobs and their status. With job_id: that job; once it is waiting for review, the products the AI grouped, each by its number and index, as product 2 (index 1), with title, price, category, confidence, details and its photos, numbered across the job, as photo 7 (index 6) (index = the number minus 1), to review with the seller before accept_photo_listing. Each product’s photos also come as small JPEG previews, returned as images, in product order, up to the app’s preview budget per answer; products past it are named, and product returns one product’s previews. The text is complete without the images.

Inputs:

  - `job_id` (optional): string
  - `product` (optional): integer — With job_id: only this product’s previews, by its index: index = the product number minus 1 (product 1 is index 0)
  - `preview_size` (optional): integer — With job_id: the previews’ longest side in px (default 256)

### `get_images` (read-only)

One item’s photos, as the product page’s image manager shows them: in order, each by the number the seller sees and its position for the tools, as photo 3 (position 2) (position = the photo number minus 1), the cover marked, with their alt text and which ones are edits, each photo’s size and type, and a JPEG preview of each returned as an image, up to the app’s preview budget per answer (photos past it are listed without one; image returns one photo at a time). It also says when the cover is not square or under 500 px on its short side, and which photos have no alt text. previews: false lists them without downloading; preview_size is the previews’ longest side (128–768 px, default 768). Changes nothing; manage_images changes the photos.

Inputs:

  - `item_id`: string
  - `image` (optional): integer — Just this photo, by its position: position = the photo number minus 1 (photo 1 is position 0)
  - `previews` (optional): boolean — false lists the photos without downloading them
  - `preview_size` (optional): integer — The previews’ longest side in px

### `manage_images`

Changes one item’s photos, as the product page’s image manager and photo editor do (get_images shows them). Answers name each photo by the number the seller sees and its position, as photo 3 (position 2); image and to take the position, which is the photo number minus 1. add: photos from public https links (photo_urls) or attached in the conversation (photos), JPEG, PNG, WebP or GIF (HEIC, AVIF and TIFF are converted to JPEG), at most 15 MB each, added after the current ones; photos the picker would not take are skipped, and so is a photo already in the item’s photos (the same file), named as already there. move: drag image to position to. delete: remove one photo. set_primary: make it the cover photo, which also moves it first. remove_background: the editor’s Remove background, then its Save, which crops the cut-out at the ratio the editor opens with (1:1 on a photo never edited). edit: the photo editor on one photo, then its Save, into the same slot with the original kept: crop, rotation (absolute, degrees clockwise), brightness (percent) and alt_text ("" removes it); at least one of them. Controls left out keep what the editor opens with: a photo never edited opens at 1:1 and zoom 1.3, an edited one at zoom 1. Every Save crops, so even an alt-text-only edit cuts part of a never-edited photo off (1:1 at zoom 1.3); crop.area {x: 0, y: 0, width, height} with the size from get_images (width and height swapped at 90° or 270°) keeps the whole photo. crop is either area (pixels of the photo after rotation, inside it) or the editor’s controls: aspect (1:1, 4:3, or free, which crops at 4:3), zoom and position (the crop’s centre as fractions of width and height). replace: one new photo (one photo_urls link or one attached photo) into the slot, with add’s checks; it keeps the alt text unless alt_text is given, and records the original. restore_original: puts back the photo the slot held before its first edit, replacement or background removal (the original get_images names), keeping the alt text; a photo never edited is refused and nothing changes. Positions shift after a delete or move; with current_url (the photo’s url from get_images or get_item) a change is refused, and nothing changes, when that position now holds another photo. No photo changes while a listing of the item is pending. Each change saves in Treecat at once, as in the page’s image manager and editor, with two exceptions that are previewed first: every remove_background, and an edit whose Save would cut part of the photo off (its crop smaller than the photo after rotation, as the app reports them; an edit that keeps the whole photo saves at once). A preview returns the photo as the Save would store it (as an image) and a confirmation_token, and changes nothing; the token saves that result, unless the photos changed since (a background removal’s token saves the very cut-out previewed, without removing the background again). preview_first asks for that preview on any edit, replace or restore_original. Live marketplace listings keep their old photos until push_updates sends the saved change. Marketplaces expect photos of the real item: light, crop, rotation and background edits are fine, while altering the item itself (hiding flaws, changing logos) can get listings removed.

Inputs:

  - `item_id`: string
  - `action`: `add` / `move` / `delete` / `set_primary` / `remove_background` / `edit` / `replace` / `restore_original`
  - `image` (optional): integer — The photo acted on, by its position: position = the photo number minus 1 (photo 1 is position 0)
  - `to` (optional): integer — move: the position it goes to: position = the photo number minus 1 (to 1 makes it photo 2)
  - `photo_urls` (optional): array — add: public https photo links, in order; replace: the one new photo
  - `photos` (optional): array — add: photos attached in the conversation, in order, after any photo_urls; replace: the one new photo
  - `crop` (optional): object — edit: either area, or aspect / zoom / position
  - `rotation` (optional): integer — edit: degrees clockwise, absolute (-180 to 359)
  - `brightness` (optional): integer — edit: percent (50 to 150; 100 = unchanged)
  - `alt_text` (optional): string — edit and replace: the photo’s alt text; "" removes it
  - `current_url` (optional): string — The url get_images or get_item listed for the photo at `image`; the change is refused if that position now holds another photo
  - `preview_size` (optional): integer — edit, replace, remove_background or restore_original, when previewed: the preview’s longest side in px
  - `preview_first` (optional): boolean — edit, replace and restore_original: the result without saving, with a confirmation_token (remove_background, and an edit that cuts part of the photo off, always answer this way)
  - `confirmation_token` (optional): string — The token from a preview (preview_first, remove_background, or an edit that cuts part of the photo off): sent with the same arguments, it saves the result that preview showed. Other changes need none.

### `review_photos` (read-only)

One item’s photos checked for listing quality by the Treecat app (the photo coach): each photo by the number the seller sees and its position, as photo 3 (position 2), with a JPEG preview returned as an image and measured facts: size, aspect, brightness (0–255), sharpness, how plain the background is, its alt text, plus near-duplicate pairs and how the photos fit each marketplace (Treecat’s photo limit per marketplace, Poshmark’s square cover). Each photo names the hard rules it breaks (under 500 px on its short side; a non-square cover for Poshmark; past a marketplace’s limit) and its soft signals (dark, blurry, busy background), against the app’s thresholds, which are provisional; the answer ends with a short rubric for reading them. Long galleries come a page at a time (about 25 photos, fewer when the preview budget or the time limit is reached): cursor takes the answer’s next for the following page. Changes nothing: manage_images changes photos and edit_listing the description.

Inputs:

  - `item_id`: string
  - `cursor` (optional): string — The next value of the previous answer: the following page of photos
  - `preview_size` (optional): integer — The previews’ longest side in px (default 512)

### `bulk_photos`

Changes the photos of up to 25 items in one previewed, confirmed call, with the product page’s own gallery gestures: reorder (every photo the item keeps, in the new order), set_primary (the cover, which also moves first), alt_text (only the alt text changes; the photo is not re-saved), remove_background (the editor’s Remove background and Save, at most 5 photos per call across all items) and delete. Photos are named by their url as get_images or get_item list them; a url that is not one of the item’s photos now (moved, replaced, deleted) refuses that item, and nothing changes on it. Each item is saved on its own, whole or not at all; the answer gives each item’s outcome (done, or not changed with the reason). Without confirmation_token it returns the app’s dry run and a token, and changes nothing: each item’s changes in words (photos as photo 3 (position 2)), the photos after, and each background removal’s result as an image (the removals run for the preview, and their results are kept 10 minutes). The token, sent with the same arguments, saves exactly that: the background removals previewed are saved without being run again; an item whose photos changed since the preview, or whose previewed removal has expired, is not changed. Changes save in Treecat only: live marketplace listings keep their old photos until push_updates sends the change (the answer names them per item). One item’s single change also works with manage_images.

Inputs:

  - `items`: array — 1 to 25 items, each once, with its changes
  - `preview_size` (optional): integer — The background-removal previews’ longest side in px (128–768, default 768)
  - `confirmation_token` (optional): string — Empty: returns a preview and changes nothing. The token from that preview, sent with the same arguments, applies the change the seller approved.

## Script functions (69)

As `treecat_api` returns them. A read runs in `run_query` and `run_script`; a write is recorded by `run_script` and resolves to `{ planned, preview }`.

```ts
/** A call Treecat refuses or that fails throws this (catch it to go on). */
interface TreecatError extends Error {
  name: 'TreecatError';
  code: string;
  hint?: string;
}

/** What a write returns inside run_script: the change is recorded, not made. */
interface Planned {
  /** true: recorded, and applied if the seller confirms the script's preview. false: the tool found nothing to change. */
  planned: boolean;
  /** The tool's own preview of the change (null for a change the app saves at once, which has none). */
  preview: Record<string, unknown> | null;
}

/** An item's listing on one marketplace. */
interface PlatformState {
  status: string;
  /** Live on the marketplace. */
  listed: boolean;
  price: number | null;
  listing_id: string | null;
  account_id: string | null;
  posted_on: string | null;
  /** eBay's SKU field. */
  sku?: string;
  account_disconnected?: boolean;
}

interface ItemSummary {
  item_id: string;
  title: string | null;
  created_at: string | null;
  quantity_available: number | null;
  labels: string[];
  /** By marketplace, lowercase (ebay, poshmark, mercari…). */
  platforms: Record<string, PlatformState>;
  /** Marketplaces it is live on. */
  listed_on: string[];
}

interface GetItemResult {
  item: ItemSummary & {
    /** The first 600 characters, as text. */
    description: string | null;
    /** The seller's Treecat notes (first 2,000 characters; notes_length when longer). */
    notes: string;
    notes_length?: number;
    warnings: unknown[];
    /** Gallery order; image is the position (photo number minus 1). */
    photos: Array<{ image: number; url: string; primary: boolean; alt_text?: string; edited?: true }>;
  };
}

/** One marketplace job. */
interface Job {
  job_id: string | null;
  platform: string | null;
  account_id: string | null;
  action: string | null;
  /** queued, leased, blocked, cancelling, succeeded, failed, cancelled… */
  status: string;
  enqueued_at: string | null;
  completed_at: string | null;
  attempts: number;
  items: { ok?: number; unavailable?: number; failed?: number } | null;
  error: string | null;
  blocked_reason: string | null;
  /** For a failed or blocked job: what happened and what to do, in plain words. */
  explanation?: { category: string; explanation: string; whatToDo: string; retryable: boolean; learnMore: string };
}

interface JobStatusResult {
  id: string;
  overall: 'not_started' | 'resolving' | 'in_progress' | 'needs_attention' | 'completed' | 'completed_with_failures' | 'cancelled';
  groups: Array<Record<string, unknown>>;
  /** At most 25; past that, failed and blocked first. */
  jobs: Job[];
  jobs_total: number;
  /** With more jobs than are listed: all of them, counted by status. */
  jobs_by_status?: Record<string, number>;
  event?: Record<string, unknown>;
}

interface Sale {
  sale_id: string;
  item_id: string | null;
  title: string | null;
  platform: string | null;
  account_id: string | null;
  sold_at: string | null;
  ebay_sku: string | null;
  /** In sale_currency. */
  price: number;
  refunded: number;
  payment_status: string | null;
  shipment_status: string | null;
  /** USD; null when nobody entered it. */
  cost_of_goods: number | null;
  marketplace_fees: number | null;
  shipping_cost: number | null;
  promotion_fees: number | null;
  sale_currency: string;
  /** Paid sales only, USD. */
  profit: number | null;
}

interface GetSalesResult {
  range: { from: string; to: string };
  found: number;
  totals_by_platform: Record<string, { count: number; gross: number; refunded: number }>;
  profitability: { paid_sales: number; sales_with_costs: number; cost_of_goods: number; marketplace_fees: number; shipping_cost: number; promotion_fees: number; profit: number };
  /** false: more sales than were read; the totals cover the latest ones. */
  totals_complete: boolean;
  /** At most `limit`. */
  sales: Sale[];
  /** The same sales as the Sales page's search (whole days): confirm_sale_quantity takes it. */
  selection?: { text: string; filters: Record<string, unknown> };
  notes: string[];
}

interface Account {
  account_id: string;
  platform: string;
  username: string | null;
  is_default: boolean;
  signed_in: boolean;
  status: string | null;
  needs_reconnect: boolean;
  signed_out_because?: string;
  disconnected_at: string | null;
}

interface ListAccountsResult {
  accounts: Account[];
  /** account_ids that need reconnecting. */
  needs_reconnect: string[];
}

interface RecentJobsResult {
  jobs: Job[];
  /** With item_id: the item's history (its jobs at most 25, failed and blocked first; jobs_total, jobs_by_status). */
  item_id?: string;
  jobs_total?: number;
  jobs_by_status?: Record<string, number>;
  events?: Array<{ id: string | null; event_type: string; status: string; message: string | null; platform: string | null; date: string | null }>;
}

/** An item as the inventory grid's card shows it. */
interface InventoryCard {
  item_id: string;
  title: string;
  sku: string | null;
  labels: string[];
  quantity: number;
  created_at: string | null;
  /** By marketplace, lowercase (ebay, poshmark, mercari…). */
  platforms: Record<string, { status: string | null; price: number | null; listing_id: string | null; account_id: string | null; listing_url: string | null; relist_every_days: number | null; warnings: number }>;
  /** Marketplaces it is live on. */
  listed_on: string[];
}

/** A search as a write's "every item it matches" (pass it as `selection`, optionally with except_item_ids). */
interface Selection {
  text: string;
  filters: Record<string, unknown>;
  account_ids?: string[];
  except_item_ids?: string[];
}

interface SearchInventoryResult {
  /** Every item the search matches (not only this page). */
  found: number;
  page: number;
  per_page: number;
  items: InventoryCard[];
  /** This search: a write over many items takes it instead of item_ids. */
  selection: Selection;
  notes: string[];
}

declare namespace treecat {
  /**
   * Accept every match above an accuracy. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Matching page's Accept High (+90%) and Accept custom accuracy level: accepts every pending recommendation at or above `accuracy` (1–100, one decimal at most) in one background run, linking each group's listings into one item. image is the accept dialog's photo choice for all of them: merge (default) keeps every photo, destination the primary listing's, source those of one marketplace (source_platform). Groups with a listing still to check below the threshold are skipped unless keep_to_check; include_ai also accepts the AI-found matches. The preview is the dialog's review: how many groups it accepts, how many are eligible, how many are held back. The confirmation counts them again and returns a fresh preview if the count changed. While a matching run is in progress Treecat refuses it (in_progress). The answer has a request_id get_job_status follows.
   */
  function accept_matches_by_accuracy(args: {
    /** The lowest accuracy accepted, in percent (e.g. 90) [1..100] */
    accuracy: number;
    image?: {
      mode: "merge" | "destination" | "source";
      /** source: the marketplace whose photos are kept */
      source_platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    };
    /** Also accept groups with a listing to check below the threshold */
    keep_to_check?: boolean;
    /** Also accept matches found by AI */
    include_ai?: boolean;
  }): Promise<Planned>;

  /**
   * Accept an Image Autofill review. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Accepts a job waiting for review (get_photo_job): Treecat creates one draft listing per product on the job’s marketplaces and fills each one. Before accepting you can make the review screen’s edits: change a product’s title, price or details; move a photo to another product; split photos into a new product; remove a product (its photos are not listed).
   */
  function accept_photo_listing(args: {
    job_id: string;
    edits?: {
      /** The product, by its index from get_photo_job: index = the product number minus 1 (product 1 is index 0) [integer] */
      product: number;
      title?: string;
      price?: number;
      /** One detail per line, e.g. "Brand: Nike Size: 10" */
      details?: string;
    }[];
    move_photos?: {
      /** The photo, by its index in the job from get_photo_job: index = the photo number minus 1 (photo 1 is index 0) [integer] */
      photo: number;
      /** The product, by its index from get_photo_job: index = the product number minus 1 (product 1 is index 0) [integer] */
      to_product: number;
    }[];
    new_products?: {
      /** [≥1 items] */
      photos: number[];
      title?: string;
      price?: number;
      /** One detail per line, e.g. "Brand: Nike Size: 10" */
      details?: string;
    }[];
    /** Products to drop, by index: index = the product number minus 1 (product 1 is index 0) */
    remove?: number[];
  }): Promise<Planned>;

  /**
   * Apply eBay promotions. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Applies (or removes) each item’s saved eBay Promoted Listings setting on eBay, as the toolbar’s "Apply eBay promotions" does. This spends the seller’s ad budget, so it needs the "deletes, moves and quantity" permission.
   */
  function apply_ebay_promotion(args: {
    /** [1..25 items] */
    item_ids: string[];
  }): Promise<Planned>;

  /**
   * Archive items. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Archives items (hidden from the active inventory, kept in Treecat). By default every live listing is delisted first and the item is archived once the delists are confirmed, as the app’s dialog does; delist_first: false leaves the marketplace listings live.
   */
  function archive_item(args?: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** Default true */
    delist_first?: boolean;
  }): Promise<Planned>;

  /**
   * Inventory problems. Read: resolves to the tool’s structured data.
   * Lists the inventory problems Treecat found (the Problems page: items sold on one platform but still live elsewhere, listings missing where they should be, …) with the fixes it suggests. Changes nothing; run_problems_audit re-scans recent sales first.
   */
  function audit_problems(args?: {}): Promise<Record<string, unknown>>;

  /**
   * Autofill listings. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Copies items’ listing contents from one source marketplace to target marketplaces, as the Autofill dialog does, with its defaults: photos are not copied (exclude_images defaults to true), existing titles and descriptions are kept (overwrite defaults to false), and Treecat’s AI recommendations are off (ai_selected defaults to false). With ai_selected the AI also fills fields; that is billed per item and needs the "deletes, moves and quantity" permission. get_listing_form shows each result afterwards.
   */
  function autofill_listing(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    source: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** [1..11 items] */
    targets: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** The dialog’s "Overwrite existing titles and descriptions" (default false) */
    overwrite?: boolean;
    /** The dialog’s "Use AI recommendations" (default false); billed per item */
    ai_selected?: boolean;
    /** The dialog’s "Exclude images" (default true: photos are not copied) */
    exclude_images?: boolean;
  }): Promise<Planned>;

  /**
   * Bulk edit listing fields. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The inventory toolbar’s Bulk Edit: sets the same listing field values on many items for ONE marketplace, with the app’s own form and rules (get_bulk_edit_form lists the fields). `set` holds field name → value (option fields take the option value); `clear` lists fields to empty on every item ("Leave blank"); every other field keeps each item’s own value. It acts as one account (account_id, default: the default one) and changes only that account’s listings plus drafts on no account; items on another account are left out, as the app does. It saves the values in Treecat, like the app; live marketplace listings change when they are updated (push_updates).
   */
  function bulk_edit_fields(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    account_id?: string;
    set?: Record<string, unknown>;
    /** [≤200 items] */
    clear?: string[];
  }): Promise<Planned>;

  /**
   * Find new matches. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Starts a new matching calculation (the Matching page's Calculate), across all accounts or one account_id. include_dismissed clears the dismissed groups first so they can be suggested again. Results appear a little later in find_matches. A new one cannot start while a matching run is in progress (in_progress). The page starts it at once for a seller with one account and nothing dismissed (otherwise its Run dialog asks); here it is always previewed first, on purpose.
   */
  function calculate_matches(args?: {
    account_id?: string;
    include_dismissed?: boolean;
  }): Promise<Planned>;

  /**
   * Clear all dismissed matches. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Matching page's Dismissed tab: Clear all dismissed. Every dismissal is deleted, so those groups can be recommended again by the next calculation. Treecat refuses it when nothing is dismissed. The preview is the app's confirm with the count.
   */
  function clear_dismissed_matches(args?: {}): Promise<Planned>;

  /**
   * Put a returned eBay auction unit back in stock. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * For an eBay auction sale whose unit came back (sale_id from get_sales): adds one unit back to available stock and updates the crosslistings, as the sale dialog’s "Auction inventory" review does. Only when Treecat offers it for that sale. The seller must confirm they have the unit, it is ready to sell, and they have not already added it back. Changes quantity, so it needs the "deletes, moves and quantity" permission.
   */
  function confirm_auction_return(args: {
    sale_id: string;
  }): Promise<Planned>;

  /**
   * Confirm quantity from sales. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Re-checks items’ sales on every marketplace and corrects their quantity (the Confirm Quantity action); as its dialog says, the confirmed quantity is pushed to every live listing of the item.
   */
  function confirm_quantity(args?: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
  }): Promise<Planned>;

  /**
   * Confirm quantity from sales. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Sales page's bulk Confirm quantity: re-checks the products behind the sales on every marketplace and pushes the confirmed quantity to each of their live listings. It takes the sales picked one by one (sale_ids from get_sales, at most 50) or every sale a Sales search matches (selection: the one get_sales returns; the page has no "all but these"). Sales with no product behind them are left out, as the page says. The preview is the page's explainer with how many products (or, for a selection, sales) it reaches and the agent check; the confirmation checks again and returns a fresh preview if the count changed. The answer has a request_id get_job_status follows.
   */
  function confirm_sale_quantity(args?: {
    /** [1..50 items] */
    sale_ids?: string[];
    /** Every sale a Sales search matches: the selection get_sales returns, as it is */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      filters: Record<string, unknown>;
    };
  }): Promise<Planned>;

  /**
   * Pause, start or cancel a bulk action. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Pauses, starts (resumes) or cancels one running bulk action, as the Execution page’s bulk action panel does; only the controls the panel offers in its current state are accepted (Pause while running, Start while paused, Cancel until it finishes). Pass the group_id from get_job_status, or the request_id a bulk write returned. Cancel cannot be undone: work already done stays, anything still waiting never runs; it needs the "deletes, moves and quantity" permission. The panel pauses and starts at once (only Cancel asks first); here all three are previewed first, on purpose.
   */
  function control_bulk_action(args: {
    /** group_id (get_job_status) or the mcp_… request_id of a bulk write */
    id: string;
    action: "pause" | "resume" | "cancel";
  }): Promise<Planned>;

  /**
   * Create a listing. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Creates a new Treecat item from values for one or more marketplaces (one form per platform, from get_listing_form), with optional photos, and can list it right away. Photos: public https links (photo_urls, or images as {url}) and photos attached in the conversation (photos), in that order; the first is the cover. Before anything is saved, each one passes the product page gallery’s checks (JPEG, PNG, WebP or GIF, at most 15 MB; HEIC and similar become JPEG) and is uploaded to Treecat; a photo that fails stops the whole create, with or without list_after or schedule, and the answer names it. The same photos sent again within 10 minutes reuse that upload instead of uploading them again; every create still makes its own item. Saving uses the product page Save: a platform whose form is valid saves Ready to list; an incomplete one saves as a Draft. Each listing goes on the account picked for it (account_id), else the platform’s default account, and the answer names the account each one is on. With list_after, only valid platforms are listed. With `schedule` (when on_date), the valid platforms are instead scheduled to be listed on that day at 9:00 AM in the seller’s time zone, as the product page’s List dialog does (one item cannot be spread over dates). Saving only runs at once, as the product page’s Save does.
   */
  function create_listing(args: {
    /** One entry per marketplace, each with that platform’s form values [1..11 items] */
    listings: {
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      /** Form values keyed by field `name` from get_listing_form (option fields take the option `value`; rich_text fields take HTML, e.g. <p>…</p>; a field with a `format` takes that shape). Two keys are the catalog panels above a form, not fields. Amazon: amazon_catalog_lookup, an ASIN, EAN, UPC or ISBN, matches a catalog product as the product page’s lookup box does (it fills the category, item type, product ID and its type). Walmart: walmart_catalog runs one of the catalog panel’s actions: "check" (looks the Product ID up on walmart.com), {"action":"use","item_id":"<a hit’s item_id>"} (lists as an offer on that page and fills title, description, brand, condition and category from it), "full_setup", "use_catalog_content" or {"action":"send_own_content","on":true|false}. get_listing_form’s catalog entry says where a panel stands and which actions it offers now. */
      values: Record<string, unknown>;
      /** The marketplace account (account_id from list_accounts) this listing goes on; left out: the platform’s default account, else its first, as the product page’s account selector */
      account_id?: string;
    }[];
    /** Public https photo links as {url}, in order, before any photo_urls; the first photo is the cover [≤24 items] */
    images?: {
      /** [uri] */
      url: string;
    }[];
    /** Public https photo links, in order, after any images [1..24 items] */
    photo_urls?: string[];
    /** Photos attached in the conversation, in order, after any links [1..24 items] */
    photos?: {
      /** [uri] */
      download_url: string;
      file_id: string;
      mime_type?: string;
      file_name?: string;
    }[];
    /** List on every platform whose form is valid, after saving */
    list_after?: boolean;
    /** List on a date instead of now (implies list_after); the List dialog’s Scheduling section */
    schedule?: {
      /** now = list right away (unchanged); on_date = list on one day; spread = spread the items over a range of days (several items only) */
      when: "now" | "on_date" | "spread";
      /** on_date: YYYY-MM-DD (default: tomorrow) */
      date?: string;
      /** spread: first day, YYYY-MM-DD (default: tomorrow) */
      start_date?: string;
      /** spread: last day, YYYY-MM-DD (default: a month after the start) */
      end_date?: string;
      /** spread: a listing day every N days, 1–365 (default 7); the items are shared out in equal chunks, earliest days first */
      every_days?: number;
      /** The seller's IANA time zone, e.g. America/New_York. Every scheduled day runs at 9:00 AM in it (the app uses the seller's device zone). Required for anything dated. */
      time_zone?: string;
    };
  }): Promise<Planned>;

  /**
   * Crosslist items. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Queues new listings for existing Treecat items on one or more marketplaces. Items already listed on a target, or with a job running there, are skipped. On purpose this tool is stricter than the app’s List: it also skips an item with no title for that marketplace, or no price there (eBay excepted), instead of sending it for the app to refuse. The app then checks the rest of the form (category, required fields) when the listing is submitted. With `schedule` (when on_date or spread), nothing is listed now: the List dialog’s Scheduling section saves the listing for a day at 9:00 AM in the seller’s time zone (one item: the product page’s rules; several: the toolbar’s, which can also spread them over a range of days), and the preview is the app’s. Depop lists now only (the app's account-safety limit: no scheduled listing).
   */
  function crosslist_item(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** Where to list [1..11 items] */
    targets: {
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      /** Omitted: the account the app picks — the platform’s default account, else its first connected one */
      account_id?: string;
    }[];
    /** The seller agreed that eBay listings switching auction ↔ fixed price are ended and relisted (asked for when it applies) */
    ebay_format_change_ok?: boolean;
    /** List on a date instead of now, as the List dialog’s Scheduling section does. Nothing is listed now; the agent and the marketplace session are needed on the day, not now. At most 2 years ahead. */
    schedule?: {
      /** now = list right away (unchanged); on_date = list on one day; spread = spread the items over a range of days (several items only) */
      when: "now" | "on_date" | "spread";
      /** on_date: YYYY-MM-DD (default: tomorrow) */
      date?: string;
      /** spread: first day, YYYY-MM-DD (default: tomorrow) */
      start_date?: string;
      /** spread: last day, YYYY-MM-DD (default: a month after the start) */
      end_date?: string;
      /** spread: a listing day every N days, 1–365 (default 7); the items are shared out in equal chunks, earliest days first */
      every_days?: number;
      /** The seller's IANA time zone, e.g. America/New_York. Every scheduled day runs at 9:00 AM in it (the app uses the seller's device zone). Required for anything dated. */
      time_zone?: string;
    };
  }): Promise<Planned>;

  /**
   * Delete items. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Deletes items from Treecat permanently. Needs the "deletes, moves and quantity" permission. By default every live listing is delisted first and the item is deleted once the delists are confirmed, as the app’s dialog does; delist_first: false leaves the marketplace listings live. One call takes up to 200 items: one preview (the app’s checks of every item, its notes merged) and one confirmation cover all of them, and the confirmed deletes are sent as the inventory toolbar sends them, 25 items per request.
   */
  function delete_item(args?: {
    /** Item ids from search_inventory (at most 200 per call) [1..200 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** Default true */
    delist_first?: boolean;
  }): Promise<Planned>;

  /**
   * Delist items. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Queues delists for items wherever they are live (or only on `platforms`, or everywhere except `except_platforms` — e.g. after a sale on eBay, delist everywhere except eBay). One call takes a whole selection of up to 200 items: one preview and one confirmation cover all of them, and the confirmed delists are sent as the inventory toolbar sends them, 25 items per request.
   */
  function delist_item(args?: {
    /** Item ids from search_inventory (at most 200 per call) [1..200 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** Only delist on these [1..11 items] */
    platforms?: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** Delist everywhere except these [1..11 items] */
    except_platforms?: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
  }): Promise<Planned>;

  /**
   * Discard unsaved form edits. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The product page autosaves a platform form’s unsaved edits as a draft. reset: the draft banner’s "Reset to live values" (on an unlisted item, "Discard"): the draft is deleted and the form shows the saved values again. clear: the toolbar’s Clear: every field of that platform’s form is blanked, as the draft; the saved listing and the photos are not touched until the seller saves. reset runs at once, as the banner’s button does. clear asks first, as the page does.
   */
  function discard_edits(args: {
    item_id: string;
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    mode: "reset" | "clear";
  }): Promise<Planned>;

  /**
   * Duplicate items. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Creates a copy of each item as a new Treecat item (the Copy action; nothing is listed). Named items run at once, as Copy does in the app. Every item a search matches (selection) is previewed first with the app’s count.
   */
  function duplicate_item(args?: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
  }): Promise<Planned>;

  /**
   * Edit a listing. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Changes any field of an item's listing on ONE marketplace (title, description, price, SKU, condition, brand, item specifics, shipping and every other field of that marketplace's form) with the product page Save (same validation; a live listing only saves when every required field is valid). Put every change for that platform in one call. account_id puts a listing that is not on an account yet on that one, as the product page’s account selector does; a listing already on another account keeps it (move_listing moves it), and the answer names the account the listing is on. Without push it saves at once, as Save does, and answers with each field old → new; a live listing changes on the marketplace only with its next Update. With push, the listing is then updated on the marketplace with the product page’s Update (which also republishes a Walmart listing archived past its end date).
   */
  function edit_listing(args: {
    item_id: string;
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** Only the fields to change, keyed by field `name` from get_listing_form */
    values: Record<string, unknown>;
    /** The marketplace account (account_id from list_accounts) the listing is on; left out: its own account, else the default one, as the product page’s account selector */
    account_id?: string;
    /** After saving, update the live listing on the marketplace */
    push?: boolean;
    /** The seller agreed that an eBay listing switching auction ↔ fixed price is ended and relisted */
    ebay_format_change_ok?: boolean;
  }): Promise<Planned>;

  /**
   * Edit item notes. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * One item’s Treecat notes: the Notes box in the product page sidebar, for the seller’s own reminders (bin location, flaws, sourcing). Notes stay in Treecat and never go to a marketplace. Saves the whole Notes text at once, as the box does, and answers with the notes before and after; "" empties it. get_item shows the current notes.
   */
  function edit_notes(args: {
    item_id: string;
    /** The complete Notes text after the change. Adding to existing notes means passing the current text plus the addition. [≤10000 chars] */
    notes: string;
  }): Promise<Planned>;

  /**
   * Edit cells in the Table view. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The inventory Table view: different values for different items in one go. Each edit is one cell (item_id, platform, field, value), entered with the table’s own editor and rules, then saved with the table’s Save. 1 to 200 cells on at most 25 items, each cell once; for the same values on many items there is bulk_edit_fields. A cell the table does not edit is refused with its reason (a pending listing, a read-only column, a value the field does not take, a field the item’s category leaves out, a new category without that field); the other cells still save. An item with unapplied product page edits is not saved, where the table asks first (discard_edits resets them). It saves in Treecat only, as the table’s Save does; the answer names the live listings that change on the marketplace with their next Update (push_updates). Cells on one item save at once, as the table’s Save does, and the answer gives each cell old → new. Cells on several items are previewed first, on purpose, as other many-item changes are (the table’s Save itself asks nothing).
   */
  function edit_table_cells(args: {
    /** The cells, each { item_id, platform, field, value }, entered in this order (a category before the fields it brings) [1..200 items] */
    edits: {
      item_id: string;
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      /** The field `name` from get_listing_form (a column of that marketplace’s table) [≤200 chars] */
      field: string;
      /** What the cell takes, as the seller would enter it: text or a number for a text cell, true/false for a checkbox, an option’s value for a select, a category’s leaf value or its full path of values, a date as YYYY-MM-DD; null or "" empties the cell */
      value: string | number | boolean | null | (string | number)[];
    }[];
  }): Promise<Planned>;

  /**
   * Duplicate listings. Read: resolves to the tool’s structured data.
   * Lists the duplicate groups Treecat found (Inventory → Fix duplicates): items that look like the same product, which one would be kept and which deleted. Changes nothing; a fresh scan is scan_duplicates.
   */
  function find_duplicates(args?: {}): Promise<Record<string, unknown>>;

  /**
   * Matching recommendations. Read: resolves to the tool’s structured data.
   * Lists the matching recommendations (Inventory → Matching): groups of listings on different marketplaces that look like the same product, best score first, with the photo choices accepting each one offers. Pass dismissed to see the Dismissed tab instead.
   */
  function find_matches(args?: {
    dismissed?: boolean;
    /** [integer, 1..50] */
    limit?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Apply suggested problem fixes. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Runs suggested fixes from audit_problems (delist or list an item on a platform), exactly as the Problems page’s buttons do; only fixes it currently suggests are accepted. The page’s Fix button on one problem acts at once (only "Fix selected" asks first); here every fix, even a single one, is previewed first, on purpose.
   */
  function fix_problems(args: {
    /** [1..25 items] */
    fixes: {
      item_id: string;
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      action: "delist" | "list";
    }[];
  }): Promise<Planned>;

  /**
   * Get the Bulk Edit form. Read: resolves to the tool’s structured data.
   * Returns the inventory Bulk Edit form for ONE marketplace as the app shows it: the fields you can set on many items at once (name, label, type, limits, options), the accounts the selection can be edited as, and which account it acts as. Pass the item_ids you will edit (the accounts offered come from them) and optionally account_id. Pass `values` to see the fields that appear for them (a category shows its fields). Long option lists show the first 50; use option_search. Amazon bulk edits start from a catalog match and are only offered in the app.
   */
  function get_bulk_edit_form(args: {
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** [≤25 items] */
    item_ids?: string[];
    account_id?: string;
    values?: Record<string, unknown>;
    option_search?: {
      field: string;
      query: string;
    };
  }): Promise<Record<string, unknown>>;

  /**
   * Read a Treecat Help article. Read: resolves to the tool’s structured data.
   * Reads a whole Treecat Help article as Markdown. Pass an id from search_help (e.g. "install-the-treecat-agent" or "install-the-treecat-agent#on-windows") or a wiki.treecat.io link.
   */
  function get_help_article(args: {
    /** Article id, id#section, or wiki.treecat.io URL [≤300 chars] */
    id: string;
  }): Promise<Record<string, unknown>>;

  /**
   * Get item photos. Read: resolves to the tool’s structured data.
   * One item’s photos, as the product page’s image manager shows them: in order, each by the number the seller sees and its position for the tools, as photo 3 (position 2) (position = the photo number minus 1), the cover marked, with their alt text and which ones are edits, each photo’s size and type, and a JPEG preview of each returned as an image, up to the app’s preview budget per answer (photos past it are listed without one; image returns one photo at a time). It also says when the cover is not square or under 500 px on its short side, and which photos have no alt text. previews: false lists them without downloading; preview_size is the previews’ longest side (128–768 px, default 768). Changes nothing; manage_images changes the photos.
   */
  function get_images(args: {
    item_id: string;
    /** Just this photo, by its position: position = the photo number minus 1 (photo 1 is position 0) [integer] */
    image?: number;
    /** false lists the photos without downloading them */
    previews?: boolean;
    /** The previews’ longest side in px [integer, 128..768] */
    preview_size?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Get one item. Read.
   * Full detail for one item: title, description excerpt, quantity, labels, the seller’s Treecat notes, its photos (links in gallery order, each as photo 3 (position 2): position = the photo number minus 1, with the cover marked), and for every platform its status, price, listing id, SKU (eBay) and owning account_id, plus any warnings Treecat recorded. get_images returns the photos themselves; manage_images changes them.
   */
  function get_item(args: {
    /** item_id from search_inventory */
    item_id: string;
  }): Promise<GetItemResult>;

  /**
   * Get job status. Read.
   * What happened to a queued action. Accepts the request_id a write tool returned (mcp_…), a Treecat job id, or a bulk group id. Returns the overall state, every marketplace job with its status, and for failed or blocked jobs a plain-language explanation and what to do.
   */
  function get_job_status(args: {
    /** request_id from crosslist_item / delist_item / update_price, or a Treecat job id */
    job_id: string;
  }): Promise<JobStatusResult>;

  /**
   * Get a listing form. Read: resolves to the tool’s structured data.
   * Returns a marketplace's listing form exactly as the Treecat product page shows it: every field (name, label, type, required, limits, options, current value) and whether the listing is valid now. Pass item_id for an existing item, or leave it out for a new one. Pass `values` to see the form with your proposed changes applied (the category decides which extra fields appear). Long option lists (brands, sizes) show the first 50; use option_search to find the right option. Fill a form with this before create_listing or edit_listing. Categories are picked one level at a time, as on the product page. Each category entry says whether it is complete (the most specific level the marketplace needs) and, until it is, a hint, the next level's choices (next_options) and the value that picks one (choose.values, with <value> replaced by the choice). option_search with the category field filters that level by name; there is no search across the whole category tree. A category pick can add required fields (eBay Author, Poshmark Size, shipping details), so the form returned after each pick lists what is still missing. Around a field the page also shows what it suggests (suggestion: an empty field takes it), why it has no options to pick (options_error, e.g. a signed-out account), a notice about its value, and for variations, variants and inventory the shape its value takes (format). Amazon and Walmart forms come with their catalog panel (catalog): whether a catalog product is matched, the walmart.com items found, and the actions the panel offers. account_id fills the form for that account (eBay business policies, Whatnot shipping profiles follow it); an account the listing cannot take shows as an error.
   */
  function get_listing_form(args: {
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    item_id?: string;
    /** Form values keyed by field `name` from get_listing_form (option fields take the option `value`; rich_text fields take HTML, e.g. <p>…</p>; a field with a `format` takes that shape). Two keys are the catalog panels above a form, not fields. Amazon: amazon_catalog_lookup, an ASIN, EAN, UPC or ISBN, matches a catalog product as the product page’s lookup box does (it fills the category, item type, product ID and its type). Walmart: walmart_catalog runs one of the catalog panel’s actions: "check" (looks the Product ID up on walmart.com), {"action":"use","item_id":"<a hit’s item_id>"} (lists as an offer on that page and fills title, description, brand, condition and category from it), "full_setup", "use_catalog_content" or {"action":"send_own_content","on":true|false}. get_listing_form’s catalog entry says where a panel stands and which actions it offers now. */
    values?: Record<string, unknown>;
    /** Search one field’s options by label */
    option_search?: {
      field: string;
      query: string;
    };
    /** The marketplace account (account_id from list_accounts) the form is filled for; left out: the listing’s own account, else the default one, as the product page’s account selector */
    account_id?: string;
  }): Promise<Record<string, unknown>>;

  /**
   * Image Autofill jobs. Read: resolves to the tool’s structured data.
   * Without job_id: the latest Image Autofill jobs and their status. With job_id: that job; once it is waiting for review, the products the AI grouped, each by its number and index, as product 2 (index 1), with title, price, category, confidence, details and its photos, numbered across the job, as photo 7 (index 6) (index = the number minus 1), to review with the seller before accept_photo_listing. Each product’s photos also come as small JPEG previews, returned as images, in product order, up to the app’s preview budget per answer; products past it are named, and product returns one product’s previews. The text is complete without the images.
   */
  function get_photo_job(args?: {
    job_id?: string;
    /** With job_id: only this product’s previews, by its index: index = the product number minus 1 (product 1 is index 0) [integer] */
    product?: number;
    /** With job_id: the previews’ longest side in px (default 256) [integer, 128..768] */
    preview_size?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Get sales. Read.
   * Sales for a date range, optionally for one platform or account, with per-platform totals (count, gross, refunds) and profitability (cost of goods, marketplace fees, shipping cost, promotion fees and profit of the paid sales, USD). Each sale carries its costs, its profit and the item's eBay SKU (ebay_sku) when it has one. Each sale has its item_id so you can look the item up. Use it for "what sold overnight", monthly performance, or which items sold on which platform. The answer also carries `selection`: the same sales as the Sales page's search (whole days from `from` to `to`), which confirm_sale_quantity takes to act on every one of them.
   */
  function get_sales(args: {
    /** Start of the range, ISO date or date-time (e.g. 2026-09-01) */
    from: string;
    /** End of the range (inclusive), ISO date or date-time. Default: now */
    to?: string;
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** Only sales on this account (from list_accounts) */
    account_id?: string;
    /** Keywords matched against the sale title / SKU [≤200 chars] */
    query?: string;
    /** Max sales returned (totals always cover the whole range) [integer, 1..250] default 50 */
    limit?: number;
  }): Promise<GetSalesResult>;

  /**
   * Re-import listings from marketplaces. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Re-imports items’ listings from marketplaces into Treecat (the Import action): fields, status and (unless quantity_only) everything else the marketplace holds. As in the Import dialog, photos are not imported unless exclude_images is false, and never with quantity_only. Depop listings are not imported per item (the app's account-safety limit: its Import runs in the web app).
   */
  function import_listings(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** [1..11 items] */
    platforms: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** Only the quantity (one platform per call) */
    quantity_only?: boolean;
    /** Default true: the Import dialog’s "Include images" starts off; false imports the photos too. A quantity-only import never imports photos */
    exclude_images?: boolean;
  }): Promise<Planned>;

  /**
   * Match listings into one item. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Pulls marketplace listings from other items into this item (item_id), as the product page’s Match wizard does. The item keeps its primary listing (primary_platform; default: the one the wizard opens on); each source is one listing on another marketplace, a listed or ready-to-list listing on another item — one per marketplace. A source item with nothing left on it is removed. images: merge (default), destination (keep only this item’s photos), or source (keep only the photos of image_source_item_ids; default the first source with photos).
   */
  function link_listings(args: {
    item_id: string;
    primary_platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** [1..11 items] */
    sources: {
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      item_id: string;
    }[];
    images?: "merge" | "destination" | "source";
    /** [≤11 items] */
    image_source_item_ids?: string[];
  }): Promise<Planned>;

  /**
   * List connected marketplace accounts. Read.
   * Lists the seller's connected marketplace accounts (eBay, Poshmark, Mercari, Whatnot, Etsy, Facebook, Shopify, Amazon, Walmart, WooCommerce, Depop) with their account_id, username, whether each is the default for its platform, and whether Treecat is still signed in, as the app judges it before a change: an account is signed out when the marketplace reports it signed out, or when a Treecat request on that marketplace was refused as signed out in the last 24 hours (signed_out_because says which). Use it before a write to know the exact account each change goes to; it also shows which accounts need reconnecting.
   */
  function list_accounts(args?: {
    /** Only accounts on this marketplace */
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
  }): Promise<ListAccountsResult>;

  /**
   * Poshmark closet sharing schedules. Read: resolves to the tool’s structured data.
   * Lists the seller’s Poshmark closet-sharing schedules (Tools → Closet sharing): when they run, audience and status.
   */
  function list_closet_shares(args?: {}): Promise<Record<string, unknown>>;

  /**
   * Notifications. Read: resolves to the tool’s structured data.
   * The seller’s Treecat notifications, as the notification center shows them: the 50 latest, newest first, with read/unread. unread_only limits it to the unread ones.
   */
  function list_notifications(args?: {
    unread_only?: boolean;
  }): Promise<Record<string, unknown>>;

  /**
   * List recent jobs. Read.
   * The seller's most recent marketplace jobs (list, delist, update, sync, share…) with status and, for failures, a plain-language explanation. Filter by platform or status, or pass item_id to see everything that happened to one item ("why didn't my Whatnot listing go up?").
   */
  function list_recent_jobs(args?: {
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** active = queued or running */
    status?: "active" | "blocked" | "failed" | "succeeded" | "cancelled";
    /** Only events and jobs for this item */
    item_id?: string;
    /** [integer, 1..50] default 15 */
    limit?: number;
  }): Promise<RecentJobsResult>;

  /**
   * Scheduled actions. Read: resolves to the tool’s structured data.
   * The Scheduled Actions page (Inventory → Scheduled Actions): scheduled listings (items set to be listed on a date or spread over dates), scheduled pricing (repricing now, on a date or repeating) and relist schedules (automatic delist & relist every N days, per item and store). Each row has its id, status, what it does and when it runs next, its progress, and the controls manage_scheduled_action accepts for it. Leave type out for all three sections. Pass group_id to see one scheduled listing/pricing group’s items and why any was skipped or failed.
   */
  function list_scheduled_actions(args?: {
    type?: "listing" | "pricing" | "relist";
    /** Scheduled listings/pricing only [≤4 items] */
    status?: ("active" | "stopped" | "completed" | "cancelled")[];
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** Relist schedules only: these items [≤25 items] */
    item_ids?: string[];
    /** Relist schedules only: true = running, false = stopped */
    active?: boolean;
    /** One scheduled listing/pricing group, with its items [integer, >0] */
    group_id?: number;
    /** With group_id: only items in this state */
    item_status?: "pending" | "running" | "done" | "failed" | "skipped" | "cancelled";
    /** [integer, ≥1] */
    page?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Pause, resume, reorder or delete a closet share. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Pauses, resumes or deletes one Poshmark closet-sharing schedule (id from list_closet_shares), or moves it one place earlier (move_up) or later (move_down) in the run queue, as the schedule list’s arrows do. The app pauses, resumes and moves at once (only delete asks first); here every action is previewed first, on purpose.
   */
  function manage_closet_share(args: {
    schedule_id: string;
    action: "pause" | "resume" | "delete" | "move_up" | "move_down";
  }): Promise<Planned>;

  /**
   * Add or remove labels. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Adds or removes the seller’s Treecat labels (by name, as they exist in Treecat) on items. On one item it applies at once, as the item’s label editor does.
   */
  function manage_labels(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    mode: "add" | "remove";
    /** [1..20 items] */
    labels: string[];
  }): Promise<Planned>;

  /**
   * Change several relist schedules. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Scheduled Actions page's relist schedules, several rows at once (its selection bar): set_frequency (every_days; 0 stops them), pause (Stop: only the running ones change) or cancel (the schedules are deleted). Rows are named by item and marketplace, as list_scheduled_actions shows the relist schedules; one frequency every marketplace in the selection accepts is required (Treecat's floors: Poshmark 61 days, Facebook 14, at most 365). This changes schedules that exist; set_relist_schedule is the inventory toolbar's Delist & relist, which sets a schedule on items (and can relist them now). The preview is the page's confirm (each schedule, the dialog's warnings); the confirmation checks again and returns a fresh preview if a schedule changed.
   */
  function manage_relist_schedules(args: {
    /** The schedules, each by item and marketplace (at most 100) [1..100 items] */
    rows: {
      item_id: string;
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    }[];
    action: "set_frequency" | "pause" | "cancel";
    /** set_frequency: days between relists (0 stops them) [integer, 0..365] */
    every_days?: number;
  }): Promise<Planned>;

  /**
   * Stop, start or cancel a scheduled action. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Scheduled Actions page’s row controls, for one row of list_scheduled_actions: pause (the page’s Stop: nothing runs, the dates are kept), resume (Start: a date already past runs right away) or cancel (what has not run never will; what ran stays; a finished one is removed from the list). Only the controls the row offers now are accepted. A scheduled listing or pricing group is named by group_id; a relist schedule by item_id + platform, and resuming it needs every_days (Poshmark at least 61, Facebook at least 14, at most 365). Cancelling a scheduled listing or repricing that is still running cannot be undone, so it needs the "deletes, moves and quantity" permission. The page starts a scheduled listing or pricing group at once (its other controls ask first); here every control, that Start included, is previewed first, on purpose.
   */
  function manage_scheduled_action(args: {
    /** A scheduled listing or pricing group [integer, >0] */
    group_id?: number;
    /** A relist schedule: the item */
    item_id?: string;
    /** A relist schedule: its store */
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    action: "pause" | "resume" | "cancel";
    /** Resuming a relist schedule: days between relists */
    every_days?: number;
  }): Promise<Planned>;

  /**
   * Mark notifications read. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Marks notifications read (ids from list_notifications), or all unread ones, as the notification center’s "Mark read" and "Mark all read" do, at once.
   */
  function mark_notifications_read(args?: {
    /** [1..50 items] */
    notification_ids?: string[];
    all?: boolean;
  }): Promise<Planned>;

  /**
   * Move listings to another account. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Moves items’ listings on ONE marketplace to another of the seller’s accounts there (account_id from list_accounts), with the Move dialog’s rules: the listing must be on an account, and the destination must be another signed-in account. By default a live listing is delisted from the old account and relisted on the new one; mode delistOnly only delists it. One item is the product page’s Move (eBay: with the destination Store categories, store_category_id and store_category_2_id); several are the toolbar’s Move, where items already on the destination stay where they are. Needs the "deletes, moves and quantity" permission.
   */
  function move_listing(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    destination_account_id: string;
    mode?: "relist" | "delistOnly";
    /** With selection: the account to move from (the dialog's one source); left out, the one the selection's Accounts filter names when it names exactly one */
    source_account_id?: string;
    /** eBay, one item: the first Store category on the destination account, as the Move dialog's picker: a category id from that Store, "" for None, null for Automatic. Left out: the dialog's own pre-selection, which the preview shows. */
    store_category_id?: string | null;
    /** eBay, one item: the second Store category on the destination account, as the Move dialog's picker: a category id from that Store, "" for None, null for Automatic. Left out: the dialog's own pre-selection, which the preview shows. */
    store_category_2_id?: string | null;
  }): Promise<Planned>;

  /**
   * Push saved changes to marketplaces. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Sends the changes saved in Treecat to the live listings on ONE marketplace (one item: the product page’s Update; several: the bulk Update). Only live listings are updated, except that one Walmart item archived past its end date is republished by the product page’s Update (the bulk Update never republishes).
   */
  function push_updates(args: {
    /** At most 25 items per call [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** The seller agreed that eBay listings switching auction ↔ fixed price are ended and relisted */
    ebay_format_change_ok?: boolean;
  }): Promise<Planned>;

  /**
   * Relist items now. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Delists and relists live listings now (the Delist & relist action), keeping each listing’s relist schedule. Only live listings are relisted. ebay_promotion_raise is the product page’s option for ONE item relisted on eBay; the bulk Delist & relist has no such option, so with several items (or without eBay) it is not applied, and the preview says so.
   */
  function relist_item(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** [1..11 items] */
    platforms: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** One item relisted on eBay only (the product page’s option): raise its Promoted Listings rate by 1 or 2 points. Not applied to several items, which run as the bulk Delist & relist. */
    ebay_promotion_raise?: 1 | 2;
  }): Promise<Planned>;

  /**
   * Renew an expired Etsy listing. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Renews an expired Etsy listing (the product page’s Renew). Etsy charges its listing fee ($0.20) for every renewal, so it needs the "deletes, moves and quantity" permission.
   */
  function renew_etsy_listing(args: {
    item_id: string;
  }): Promise<Planned>;

  /**
   * Reprice items (now, on a date, or repeating). Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The app’s Reprice (inventory More menu, or the product page for one item): set a new price, or lower/raise it by an amount or a percentage (optionally ending every price in fixed cents, e.g. .99), on the stores the items are live on. When: now (saved in Treecat; pass update_live_listings to also send it to the live listings), on a date, or repeat every few days until a stop rule (a minimum price or a percentage below the original when lowering, a maximum when raising; the step that would cross it is skipped). Each listing changes from its own price on the day, on the account it is listed on; only live listings are repriced. Dated changes run at 9:00 AM in the seller’s time zone. Depop listings are not repriced (the app's account-safety limit; it says so).
   */
  function reprice(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids: string[];
    /** The stores to reprice on (the items must be live there) [1..11 items] */
    platforms: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** "Set a price": the new price in dollars (now or on a date; not repeating) */
    set_price?: number;
    /** "Change by": give this or set_price */
    change_by?: {
      direction: "lower" | "raise";
      /** How much, in `unit` */
      amount: number;
      unit: "percent" | "dollars";
      /** "End every price in": the cents every new price ends in, 0–99 (99 = .99). Leave out to keep the cents the maths gives. */
      end_cents?: number;
    };
    /** Default now */
    when?: "now" | "on_date" | "repeat";
    /** now only: also send the new price to the live listings (default false: saved in Treecat only; live listings change with their next update) */
    update_live_listings?: boolean;
    /** on_date: YYYY-MM-DD (default tomorrow) */
    date?: string;
    /** repeat: first change, YYYY-MM-DD (default tomorrow) */
    start_date?: string;
    /** repeat: days between changes, 1–365 (default 7) */
    every_days?: number;
    /** repeat: where it stops. Lowering: percent_below_original (default 50) or min_price; raising: max_price (required) */
    stop?: {
      type: "percent_below_original" | "min_price" | "max_price";
      value: number;
    };
    /** The seller's IANA time zone, e.g. America/New_York. Every scheduled day runs at 9:00 AM in it (the app uses the seller's device zone). Required for anything dated. */
    time_zone?: string;
  }): Promise<Planned>;

  /**
   * Resolve duplicate groups. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Resolves duplicate groups from find_duplicates: keep (choose which item survives in one group), dismiss (not duplicates), or approve (delist, then PERMANENTLY delete the duplicates — needs the "deletes, moves and quantity" permission). approve and dismiss take the groups named (group_ids) or the page's Select all (select_all: every group in the queue, minus except_group_ids); with select_all the preview is the page's confirm with the count (and, approving, what it deletes, keeps or skips), the confirmation counts again and returns a fresh preview if it changed. While a Fix duplicates run is in progress, or a chosen group is still being processed, Treecat refuses it, as the page holds still (in_progress).
   */
  function resolve_duplicates(args: {
    action: "keep" | "approve" | "dismiss";
    /** [1..25 items] */
    group_ids?: string[];
    /** approve or dismiss: every group in the queue instead of group_ids */
    select_all?: {
      /** Groups left out [≤1000 items] */
      except_group_ids?: string[];
    };
    /** For keep: the item to keep (one group) */
    keep_item_id?: string;
  }): Promise<Planned>;

  /**
   * Accept, dismiss or restore a match. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Acts on one recommendation from find_matches, as the Matching page does. accept links its listings into one item. The image setting is the accept dialog's: merge (default) keeps every photo; destination keeps only the primary listing's; source keeps only those of the item_ids picked from image_choices. dismiss hides it from future recommendations (recoverable). restore puts a dismissed one back (id from find_matches with dismissed). Several at once (recommendation_ids, up to 25): the review list's Accept selected or Dismiss selected, one group after another, each accepted with every listing's photos kept; the preview is the app's, with each group's outcome (a group already linked is just finished, a single listing can only be dismissed). While a matching run (a calculation or a bulk accept) is in progress, the page holds still and Treecat refuses these (in_progress). The page dismisses and restores at once (accept opens its dialog); here all three are previewed first, on purpose.
   */
  function review_match_group(args: {
    action: "accept" | "dismiss" | "restore";
    /** One recommendation id (or the dismissed id for restore) */
    id?: string;
    /** accept or dismiss: several recommendation ids from find_matches instead of id (at most 25) [1..25 items] */
    recommendation_ids?: string[];
    /** accept only */
    image?: {
      mode: "merge" | "destination" | "source";
      /** [≤20 items] */
      item_ids?: string[];
    };
  }): Promise<Planned>;

  /**
   * Review item photos. Read: resolves to the tool’s structured data.
   * One item’s photos checked for listing quality by the Treecat app (the photo coach): each photo by the number the seller sees and its position, as photo 3 (position 2), with a JPEG preview returned as an image and measured facts: size, aspect, brightness (0–255), sharpness, how plain the background is, its alt text, plus near-duplicate pairs and how the photos fit each marketplace (Treecat’s photo limit per marketplace, Poshmark’s square cover). Each photo names the hard rules it breaks (under 500 px on its short side; a non-square cover for Poshmark; past a marketplace’s limit) and its soft signals (dark, blurry, busy background), against the app’s thresholds, which are provisional; the answer ends with a short rubric for reading them. Long galleries come a page at a time (about 25 photos, fewer when the preview budget or the time limit is reached): cursor takes the answer’s next for the following page. Changes nothing: manage_images changes photos and edit_listing the description.
   */
  function review_photos(args: {
    item_id: string;
    /** The next value of the previous answer: the following page of photos [≤64 chars] */
    cursor?: string;
    /** The previews’ longest side in px (default 512) [integer, 128..768] */
    preview_size?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Re-scan for inventory problems. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * The Problems page’s Run audit: re-scans recent sales against the inventory and updates the Problems list to what it finds (new problems added, ones that cleared resolved), then returns that list with the suggested fixes, as audit_problems does. Nothing changes on the marketplaces. It runs at once, as the page’s button does.
   */
  function run_problems_audit(args?: {}): Promise<Planned>;

  /**
   * Create or edit a closet-sharing schedule. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Creates a Poshmark closet-sharing schedule, or edits one (schedule_id from list_closet_shares), with the closet-sharing editor’s own rules. A new schedule shares to followers every day, 9 AM–5 PM PT; choosing the party audience moves that window to 7–9 PM unless start/end times are given; presets are the editor’s two quick starts. All times are Pacific. Editing keeps the schedule’s closet, run order and paused/active state.
   */
  function save_closet_share(args?: {
    /** Edit this schedule; omit to create one */
    schedule_id?: string;
    /** The Poshmark closet to share from (list_accounts); default: the default closet */
    account_id?: string;
    /** New schedules only */
    preset?: "nightly-party" | "all-day-followers";
    repeat?: "recurring" | "once";
    audience?: "followers" | "party";
    /** [≤7 items] */
    days?: ("mon" | "tue" | "wed" | "thu" | "fri" | "sat" | "sun")[];
    /** Recurring: window start, HH:mm (24-hour, Pacific) */
    start_time?: string;
    /** Recurring: window end, HH:mm; empty string = until end of day */
    end_time?: string;
    /** Once: YYYY-MM-DDTHH:mm, Pacific wall-clock time */
    run_at?: string;
    label?: string;
  }): Promise<Planned>;

  /**
   * Scan for duplicates. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Starts a Fix duplicates run, as the page’s Run Fix Duplicates dialog does: Treecat compares lowercase titles within each marketplace account, across all accounts or one (account_id), skipping archived items unless include_archived. Each run replaces the current duplicate recommendations, and the item kept in each group follows the keep rule saved on the Fix duplicates page. The run keeps going in the background; find_duplicates lists its groups once it is done. While a Fix duplicates run (a scan, an approval or a dismissal) is in progress, the page holds still and a new one is refused (in_progress).
   */
  function scan_duplicates(args?: {
    /** Only this marketplace account (from list_accounts); default: all accounts */
    account_id?: string;
    /** Also compare archived items (default false, as in the dialog) */
    include_archived?: boolean;
  }): Promise<Planned>;

  /**
   * Search Treecat Help. Read: resolves to the tool’s structured data.
   * Searches Treecat Help (wiki.treecat.io), the official help articles, for how Treecat works: setup, the Treecat agent, connecting marketplaces, importing, listing and crosslisting, automatic delisting, relisting, matching and duplicates, pricing and billing, and what error messages mean. For "how do I…", "why does…" and "what is…" questions about Treecat. Returns the best-matching article sections, each with a url to that exact section and an excerpt; get_help_article returns a whole article.
   */
  function search_help(args: {
    /** The seller's question or keywords, e.g. "agent keeps going offline" [≤300 chars] */
    question: string;
    /** Only articles about this marketplace */
    marketplace?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** How many sections to return (default 6) [integer, 1..10] */
    limit?: number;
  }): Promise<Record<string, unknown>>;

  /**
   * Search inventory. Read.
   * Finds the seller's items (Treecat calls them products/matches) with the Inventory page's own search, run by the Treecat app: free text over titles, descriptions, notes, SKU and listing ids (put brand names, colours or keywords in `query`), and the page's filters built the way its controls build them: where an item is or is not listed, its status on one platform, an account (the Accounts filter), labels, how recently it was added, and how long it has been listed (stale inventory). As on the page, items labelled Archived are left out unless include_archived is set. Results come in the page's sort order: import date newest first by default, or oldest, price on `platform`, or listing date; there is no relevance order. Each result is the item as the inventory grid's card shows it: per-platform status, price, listing id and link, account, warnings, plus SKU, labels and quantity. The answer also carries `selection`: this same search, which the write tools that act on many items take instead of item_ids to change every item it matches (the preview counts them). `selection` given back here (with page) pages through that search again.
   */
  function search_inventory(args?: {
    /** Keywords: brand, title words, SKU or listing id. Omit to match everything. [≤200 chars] */
    query?: string;
    /** Only items currently listed on ALL of these [≤11 items] */
    listed_on?: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** Only items NOT listed on any of these (gaps in coverage) [≤11 items] */
    not_listed_on?: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** Platform for `status`, `listed_for_more_than_days` and the price and listing-date sorts */
    platform?: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** Status on `platform` (listed = listed_synced or listed_unsynced) */
    status?: "draft" | "ready_to_list" | "pending" | "listed" | "listed_unsynced" | "listed_synced" | "not_listed" | "archived";
    /** Only items on this account (from list_accounts): the page's Accounts filter */
    account_id?: string;
    /** Only items carrying any of these Treecat labels [≤20 items] */
    labels?: string[];
    /** Only items imported into Treecat in the last N days [integer, 1..3650] */
    added_within_days?: number;
    /** Only items listed on `platform` with a listing date more than N days ago (stale) [integer, 1..3650] */
    listed_for_more_than_days?: number;
    /** Also return items labelled Archived (the page leaves them out by default) */
    include_archived?: boolean;
    /** newest / oldest import date (default newest), price_high / price_low on `platform`, listed_newest / listed_oldest listing date on `platform` */
    sort?: "newest" | "oldest" | "price_high" | "price_low" | "listed_newest" | "listed_oldest";
    /** A `selection` a previous search_inventory returned: runs that search again (with page and per_page); the other filters are not used with it */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** [integer, 1..1000] default 1 */
    page?: number;
    /** [integer, 1..250] default 20 */
    per_page?: number;
  }): Promise<SearchInventoryResult>;

  /**
   * Set item quantity. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Sets how many units an item has. The new quantity is pushed to EVERY marketplace the item is live on (0 can end listings, and raising it from 0 can publish them). Needs the "deletes, moves and quantity" permission. As in the quantity dialogs, it needs a different number than the current one, and waits while a listing of the item is pending or eBay auction stock is moving. the product page’s; several: the toolbar’s).
   */
  function set_quantity(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** [integer] */
    quantity: number;
  }): Promise<Planned>;

  /**
   * Set a relist schedule. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Sets how often listings on ONE marketplace are automatically delisted and relisted (every N days), optionally relisting now too, or turns the schedule off (every_days: 0). Treecat’s floors apply (Poshmark at least 61 days, Facebook at least 14, at most 365). As in the Delist & relist dialog, items that already have a schedule are left as they are unless replace_existing is set. This is the inventory toolbar’s Delist & relist on items; manage_relist_schedules changes, stops or cancels existing schedules from the Scheduled Actions page.
   */
  function set_relist_schedule(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** 0 turns the schedule off [integer, 0..365] */
    every_days: number;
    /** Also relist now */
    relist_now?: boolean;
    /** Items that already have a relist schedule there: false (default, the dialog’s "Leave them as they are") leaves them out of this run and their schedules keep going; true ("Replace their schedule") replaces it with this one */
    replace_existing?: boolean;
  }): Promise<Planned>;

  /**
   * Enter a sale’s costs. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Sets one sale’s cost of goods, marketplace fees, shipping cost and promotion fees (sale_id from get_sales), as the sale details dialog’s "Save costs" does. Amounts are USD, the total for that sale. A number sets the cost, null clears it, a cost left out stays as it is; at least one is needed. A cost set here is the seller’s own, so a later import never replaces it. It saves at once, as the dialog’s Save does, and answers with the costs before and after, each with where it came from (the seller or a marketplace import). Profit = price minus the four costs, on paid sales only; a cost not entered counts as $0. get_sales shows each sale’s current costs and profit.
   */
  function set_sale_costs(args: {
    sale_id: string;
    cost_of_goods?: number | null;
    marketplace_fees?: number | null;
    shipping_cost?: number | null;
    promotion_fees?: number | null;
  }): Promise<Planned>;

  /**
   * Photos → draft listings (Image Autofill). Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Starts Image Autofill (Inventory → Image Autofill) from photos: public https links (photo_urls) or photos attached in the conversation (photos). Treecat downloads them: JPEG/PNG/WebP (HEIC, AVIF and TIFF are converted to JPEG), each at most 10 MB and at least 500×500, up to 100. The AI groups them into products and drafts each one. Nothing is created until the seller reviews the products (get_photo_job) and accepts them (accept_photo_listing). platforms: where the drafts go; accounts picks the account per platform (default: the default account).
   */
  function start_photo_listing(args: {
    /** Public https photo links [1..100 items] */
    photo_urls?: string[];
    /** Photos attached in the conversation, after any photo_urls [1..100 items] */
    photos?: {
      /** [uri] */
      download_url: string;
      file_id: string;
      mime_type?: string;
      file_name?: string;
    }[];
    /** [≥1 items] */
    platforms: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
    /** platform → account_id (list_accounts) */
    accounts?: Record<string, string>;
  }): Promise<Planned>;

  /**
   * Sync sales. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Imports sales from the marketplaces, as the Sales page’s "Sync sales" does: per account, in its modes — quick (new sales only, the default), full (re-fetch all historical sales) or refresh (status of recent sales). Name a platform for every account connected there, or add account_id for one (list_accounts). Accounts already syncing or signed out are skipped, as the app skips them.
   */
  function sync_sales(args: {
    /** [1..30 items] */
    accounts: {
      platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
      account_id?: string;
    }[];
    mode?: "quick" | "full" | "refresh";
  }): Promise<Planned>;

  /**
   * Unarchive an item. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Unarchives one archived item, as the product page’s Unarchive button does: the Archived label is dropped and the item is back in the active inventory. Nothing changes on the marketplaces (listings delisted when it was archived stay delisted; crosslist_item lists them again). It runs at once, as the button does.
   */
  function unarchive_item(args: {
    /** An archived item (search_inventory, get_item) */
    item_id: string;
  }): Promise<Planned>;

  /**
   * Unlink marketplace listings. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Splits items’ listings on the given marketplaces off into their own Treecat items (the Unmatch action). Nothing changes on the marketplaces.
   */
  function unlink_listing(args: {
    /** Item ids from search_inventory (at most 25 per call) [1..25 items] */
    item_ids?: string[];
    /** Every item a search matches, instead of item_ids: the `selection` search_inventory returned, as it is, optionally with except_item_ids (items to leave out). The items are those matching when the change runs; the preview counts them, and the confirmation counts them again. Depop takes items picked one by one only: the app refuses a selection that reaches it. */
    selection?: {
      /** [≤200 chars] */
      text?: string;
      /** The filters as search_inventory returned them */
      filters: Record<string, unknown>;
      /** [≤50 items] */
      account_ids?: string[];
      /** Items to leave out [≤1000 items] */
      except_item_ids?: string[];
    };
    /** [1..11 items] */
    platforms: ("ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop")[];
  }): Promise<Planned>;

  /**
   * Change a marketplace account’s settings. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Changes one connected account (account_id from list_accounts) as Settings → Marketplaces does: make it the default for its marketplace (signed-in accounts only), pause or resume its syncing, set its display name (empty = the marketplace name; at most 60 characters), the eBay default Promoted Listings campaign (campaign_id; null = no default; the preview lists the campaigns), the Amazon Multi-Channel Fulfillment packaging (branded-if-available, amazon-branded, no-packaging), or refetch the Whatnot account’s custom shipping profiles. WooCommerce stores have none of these (their own Settings section has no default, Sync switch or profile name), so a change to one is refused. It applies at once, as Settings does; a change Settings would not make is refused with the reason (for ebay_promotion_default, with the campaigns that can take new listings).
   */
  function update_account_settings(args: {
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    account_id: string;
    change: "default" | "pause" | "resume" | "name" | "ebay_promotion_default" | "amazon_packaging" | "whatnot_shipping_profiles";
    name?: string;
    campaign_id?: string | null;
    packaging?: "branded-if-available" | "amazon-branded" | "no-packaging";
  }): Promise<Planned>;

  /**
   * Update prices. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Changes the price of items on ONE platform the way the product page does: each new price is checked by the page's validation (field limits, Poshmark Smart Sell minimum, eBay Best Offer), saved with its Save and, for items live there, sent to the marketplace with its Update; the reply says what the marketplace answered. On purpose it is stricter than the page in two ways: Mercari prices must be $1–$2,000 and Poshmark prices whole dollars of at least $3 (the marketplaces' own rules, checked before anything is saved), and eBay auctions are skipped (an auction's prices are changed in the Treecat app). Give each item its new absolute price. For the app’s Reprice (a change by an amount or a percentage, prices ending in .99, on a date, or repeating with a stop rule) use reprice.
   */
  function update_price(args: {
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    /** At most 25 items per call [1..25 items] */
    changes: {
      item_id: string;
      /** [>0] */
      new_price: number;
    }[];
  }): Promise<Planned>;

  /**
   * Validate listing values. Read: resolves to the tool’s structured data.
   * Checks proposed values against a marketplace's form with the Treecat product page's own rules (required fields, limits, category, platform rules) without saving anything. Returns valid or the field errors, worded as the app words them.
   */
  function validate_listing(args: {
    platform: "ebay" | "mercari" | "poshmark" | "whatnot" | "amazon" | "etsy" | "facebook" | "shopify" | "walmart" | "woocommerce" | "depop";
    item_id?: string;
    /** Form values keyed by field `name` from get_listing_form (option fields take the option `value`; rich_text fields take HTML, e.g. <p>…</p>; a field with a `format` takes that shape). Two keys are the catalog panels above a form, not fields. Amazon: amazon_catalog_lookup, an ASIN, EAN, UPC or ISBN, matches a catalog product as the product page’s lookup box does (it fills the category, item type, product ID and its type). Walmart: walmart_catalog runs one of the catalog panel’s actions: "check" (looks the Product ID up on walmart.com), {"action":"use","item_id":"<a hit’s item_id>"} (lists as an offer on that page and fills title, description, brand, condition and category from it), "full_setup", "use_catalog_content" or {"action":"send_own_content","on":true|false}. get_listing_form’s catalog entry says where a panel stands and which actions it offers now. */
    values: Record<string, unknown>;
    /** The marketplace account (account_id from list_accounts) the listing is for; left out: the listing’s own account, else the default one, as the product page’s account selector */
    account_id?: string;
  }): Promise<Record<string, unknown>>;

  /**
   * Walmart order: acknowledge, ship or cancel a line. Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Acknowledges a Walmart order, marks one order line shipped with tracking, or cancels the line, exactly as the sale dialog’s Walmart order actions do (sale_id from get_sales). Only what the dialog offers now: nothing more once a line is cancelled, no cancel once it shipped, nothing already done or still being sent. Mark shipped takes the dialog’s fields: carrier (UPS, USPS, FedEx, DHL, OnTrac, LaserShip, Airborne, UDS, Estes, SEKO, ARCB, GLS, UPSMI; or "Other" with other_carrier; default UPS), tracking_number, optional tracking_url, ship_method (Standard, Express, OneDay, Freight, WhiteGlove, Value; default Standard) and quantity (default the whole line). Cancelling cannot be undone, so it needs the "deletes, moves and quantity" permission.
   */
  function walmart_order_action(args: {
    sale_id: string;
    action: "acknowledge" | "ship" | "cancel";
    carrier?: string;
    /** The carrier’s name when carrier is "Other" */
    other_carrier?: string;
    tracking_number?: string;
    tracking_url?: string;
    ship_method?: string;
    /** Ship: units on this shipment (the dialog’s rule: 1 to the line’s quantity; the default is the whole line) [integer] */
    quantity?: number;
  }): Promise<Planned>;
}
```

## Treecat admins only: editing Treecat Help

```ts
/** A call Treecat refuses or that fails throws this (catch it to go on). */
interface TreecatError extends Error {
  name: 'TreecatError';
  code: string;
  hint?: string;
}

/** What a write returns inside run_script: the change is recorded, not made. */
interface Planned {
  /** true: recorded, and applied if the seller confirms the script's preview. false: the tool found nothing to change. */
  planned: boolean;
  /** The tool's own preview of the change (null for a change the app saves at once, which has none). */
  preview: Record<string, unknown> | null;
}

declare namespace treecat {
  /**
   * Read a Treecat Help article for editing (admin). Read: resolves to the tool’s structured data.
   * Admins only. Returns an article exactly as it is stored: Markdown with its front matter (slug, title, description, section, order, platforms, redirectFrom, sources, updated, status), drafts included, plus saved_at to pass back to wiki_propose_change. Read it before proposing a change.
   */
  function wiki_get_article(args: {
    /** The article slug, e.g. "agent-offline" (from wiki_list_articles or search_help ids) [≤120 chars] */
    slug: string;
  }): Promise<Record<string, unknown>>;

  /**
   * List Treecat Help articles (admin). Read: resolves to the tool’s structured data.
   * Admins only. Lists every Treecat Help article, drafts included, with its slug, section, status, last update and how many screenshots it still needs. Use search_help to find articles by topic.
   */
  function wiki_list_articles(args?: {}): Promise<Record<string, unknown>>;

  /**
   * List proposed Treecat Help changes (admin). Read: resolves to the tool’s structured data.
   * Admins only. Lists proposed article changes with their review links: open ones by default, or published / discarded.
   */
  function wiki_list_proposals(args?: {
    status?: "open" | "published" | "discarded";
  }): Promise<Record<string, unknown>>;

  /**
   * Propose a change to Treecat Help (admin). Write: run_script records it and applies it only when the seller confirms the script’s preview.
   * Admins only. Saves an edited or new article as a PROPOSAL and returns a review link; nothing on the site changes until the admin opens the link and publishes it. Pass the whole article (front matter + body) as source: start from wiki_get_article and change what was asked, keeping the slug; for a new article write the full front matter (status: published if it should go live when approved, or draft). Errors name the front-matter field that is wrong; fix it and try again.
   */
  function wiki_propose_change(args: {
    /** The full article: YAML front matter between --- lines, then the Markdown body [≤60000 chars] */
    source: string;
    /** One or two sentences for the reviewer: what changed and why [≤500 chars] */
    summary: string;
    /** saved_at from wiki_get_article, so the review can warn if the article changed since */
    base_saved_at?: number | null;
  }): Promise<Planned>;
}
```
