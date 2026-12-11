# Clover Inventory Sync (Excel + Make.com)

A Make.com automation that keeps a small business's Excel inventory sheet and its Clover point-of-sale system in sync. The owner updates a product in Excel, clicks Send, and the change goes straight into Clover, with a log of what changed written back to the sheet.

## The problem

The business tracks 2,000+ products in an Excel workbook, and the owner is comfortable working in Excel but not in Clover. When a price changed, the old process was to highlight the cell. Someone else then had to scan the sheet for highlighted rows and re-enter each change in Clover by hand.

Supplier costs change often, so prices change often. Every day a new price sat in the spreadsheet before reaching Clover, products sold at the old price, and the business lost money on its margins. Manual re-entry also left room for typos and missed rows.

## Why I built it this way

- **Meet people where they are.** The owner already knew Excel, so I kept Excel as the place to make changes. No new tool to learn, just a Send button.
- **One controlled path into Clover.** All product updates go through the automation instead of people editing Clover directly. That keeps the data clean and avoids accidental changes in the POS.
- **Small steps, not a big overhaul.** The register still runs on a mix of Clover and paper tickets, and online sales are coming next. I focused on the change with the biggest payoff, removing the delay that was costing money, without changing everything at once.
- **Ready for what's next.** Online sales will pull from Clover, so keeping Clover accurate now sets that up to work from day one.

## What it does

**Updating an existing product**
1. A click in the Excel sheet sends the product's details to a Make webhook.
2. The scenario pulls the current item from Clover and updates its name, price, cost, price type, tax setting, and hidden status.
3. It compares old and new values and builds a plain-English change log (for example, "Price change from $18.99 -> $19.49").
4. If the category changed, it adds the item to the new category in Clover and removes it from the old one.
5. It writes a timestamp and the change log back to that product's row in Excel, replacing the old highlight-and-hope system with a clear record.

**Creating a new product**
1. The same Send button, with no Clover ID yet, creates the item in Clover.
2. It assigns the category, then adds a new row to the inventory table with the new Clover ID.
3. It clears the entry form so it's ready for the next item.

**Clear feedback for non-technical users**
After each run, a small browser page confirms success (and closes itself after 6 seconds) or explains what went wrong in plain words. Error pages tell the user exactly what happened and what to do next, including a "do not click Send again" warning when a retry would create a duplicate item.

## How it's built

| Piece | Used for |
|---|---|
| Make.com custom webhook | Receives product details from the Excel sheet |
| Router with filters | Sends existing products down the update path and new products down the create path |
| Clover POS API (Make "API call" modules) | Get, create, and update items; add and remove categories |
| Set Variables + Make functions | Compares old and new values and builds the change log |
| Microsoft Excel modules + Graph API call | Updates rows, adds new rows, clears the entry form |
| Webhook responses (HTML) | Success and error pages for the person clicking Send |
| Error handlers | Stop safely and show a specific message for each failure point |

## Using this blueprint

1. In Make, create a new scenario and import `Clover Inventory Sync.blueprint.json`.
2. Connect your own Clover POS and Microsoft 365 accounts when prompted.
3. Replace these placeholders:
   - `YOUR_MERCHANT_ID` in the Clover API call URLs
   - `YOUR_WORKBOOK_ITEM_ID` and `YOUR_FORM_WORKSHEET_ID` in the "Clear Form" module
4. Point the Excel modules at your own workbook, worksheet, and table.
5. Set up your sheet to send these fields to the webhook: `id` (Clover ID, blank for new items), `n` (name), `p` (price), `c` (cost), `pt` (price type), `tx` (tax on = 1), `h` (hidden = 1), `cat` (category ID), `cn` (category name), `r` (row number).

No passwords, API keys, or business data are included. Make leaves connection credentials out of exported blueprints, and personal account details have been replaced with placeholders.

## What I learned

- How to work with a REST API (Clover) inside Make when a built-in module doesn't cover what you need
- How to design for the person using the tool, not just the data: clear messages, safe failure, no duplicate records
- How to introduce change in steps, so a team actually adopts the new process instead of working around it
