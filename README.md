# Treecat

Run your Treecat resale store from Claude: find items, create and edit listings, crosslist, delist, relist and reprice them, edit photos, turn photos into draft listings, review sales and profit, and get answers from Treecat Help.

Treecat is a crosslisting and inventory service for resellers. It keeps one inventory and lists each item on eBay, Poshmark, Mercari, Whatnot, Etsy, Facebook Marketplace, Shopify, Amazon, Walmart, WooCommerce and Depop, from the seller's own accounts.

## What the plugin adds

- **The Treecat connector**: Treecat's own remote MCP server at `https://mcp.treecat.io/mcp`. You connect it once and sign in with your Treecat account.
- **The Treecat skill**: instructions that teach Claude how Treecat works, such as how to find items, fill in each marketplace's listing form, preview changes and follow each change to its result.

The plugin has no hooks, commands, agents or local programs. Nothing from it runs on your computer.

## Before you start

You need a Treecat account (sign up at [treecat.io](https://treecat.io)) with at least one marketplace connected. Changes on Poshmark, Mercari, Whatnot, Facebook Marketplace, Etsy and Depop run through the Treecat agent, as in the Treecat web app, so the agent must be running for those.

## Use it

1. Install the plugin, then connect Treecat on the plugin's **Connectors** tab. In Claude Code the connector loads with the plugin; run `/mcp` to sign in.
2. Sign in on Treecat's page. **Allow changes** lets Claude make changes; turn it off for read-only access. **Allow deletes, moves and quantity changes** is off unless you turn it on.
3. Ask in plain words, for example:
   - "Which of my items are on eBay but not on Poshmark?"
   - "Crosslist my 10 newest items to Mercari."
   - "Lower the price of everything listed for more than 60 days by 10%."
   - "How much profit did I make last month?"

What the Treecat app asks you to confirm (listing, delisting, live price changes, deletes, bulk changes), Claude previews first and makes only after you say yes. What the app saves at once, such as notes or a listing saved in Treecat, is saved at once. Changes are queued, and Claude tells you how each one ended.

## Data and privacy

- Claude sends your requests to Treecat's server at mcp.treecat.io: searches, item details, listing fields, prices, and the photos you add or ask it to edit. Treecat answers with your own inventory, listings, sales and Treecat Help.
- Treecat works with each marketplace only through the accounts you connected in Treecat, and never asks for marketplace passwords.
- Treecat doesn't collect your chats. For each change it keeps a record of the tool, the items, the outcome and the app that asked.
- Actions that cost money (AI autofill, eBay promoted listings, Etsy renewals) need the extra permission and are always in the preview before you say yes.
- Privacy policy: [treecat.io/privacy](https://treecat.io/privacy). Terms: [treecat.io/terms](https://treecat.io/terms).

## Help

- Using Treecat with AI assistants: [wiki.treecat.io/ai-assistants](https://wiki.treecat.io/ai-assistants)
- Support: support@treecat.io
