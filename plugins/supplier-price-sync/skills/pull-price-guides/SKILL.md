---
name: pull-price-guides
description: Pull current price guides from every supplier portal in the user's settings, build one combined price file and flag price changes. Use when asked to "pull my price guides", "get this week's prices", or when the scheduled task runs.
---

# Pull price guides

You act for one business, in its own browser, with its own saved logins. You only read what
that business can already see.

## Start

1. Read `supplier-portals.md` in the connected folder. If it is missing, stop and run the
   `setup-supplier-portals` skill instead.
2. Read the recipe named for each supplier from this plugin's `recipes/` folder.

## For each supplier

1. Open the sign-in page in Chrome. If the browser is already signed in, continue.
2. If a sign-in form appears, let Chrome fill the saved login and submit it. Never type a password
   yourself, and never ask for one in chat.
3. If a verification code, CAPTCHA or "unusual activity" page appears: on a scheduled run, skip
   this supplier and note it; when the user is present, ask them to complete it, then continue.
   Never try to get around it.
4. Follow the recipe to the price guide. Confirm the account shown matches the settings file.
5. Use the site's own export (CSV or Excel). If there is none, read the table on screen, every page.
6. Do not click anything that places, changes or cancels an order.

If a recipe step no longer matches the site after two tries, skip that supplier and note
"site changed" with what you saw.

## Build the price file

One row per item per supplier, with these columns:

`supplier, account, item_number, description, pack_size, brand, case_price, unit_price, previous_price, change_pct, effective_date, pulled_at`

- Copy prices exactly. Never estimate or fill in a missing price: leave it blank.
- `previous_price` comes from the most recent earlier file in the folder, matched on supplier and
  item number.
- Save it as `prices-<YYYY-MM-DD>.csv` in the connected folder, plus the original export from each
  supplier in a `raw/<YYYY-MM-DD>/` subfolder.

## Deliver and report

1. Deliver the file as the settings file says. If delivery fails, keep the file and say so.
2. Report in a few lines:
   - Suppliers pulled and item counts; any skipped, and why.
   - How many items went up and down.
   - The top five increases at or above the price alert, with dollar and percent change.
3. If any supplier was skipped for "site changed", end with: "This supplier's site changed. Check
   for a plugin update, or contact your setup partner."
