---
name: setup-supplier-portals
description: One-time setup for supplier price syncing. Use when the user says "set up my supplier portals", "add a supplier", "change my price sync", or when pull-price-guides finds no settings file.
---

# Set up supplier portals

Walk the user through setup in plain language, one question at a time. Most users are restaurant
or shop owners, not technical people. Expect 30 to 60 minutes for two or three portals.

## Before you start

- Work in Cowork with a folder connected. If no folder is connected, ask the user to add one
  (suggest a new folder named "Supplier Prices") and wait.
- Make sure the Claude in Chrome extension is installed and connected. If it is not, tell the user
  how to add it and wait.
- If `supplier-portals.md` already exists in the folder, read it and ask what they want to change
  instead of starting over.

## Never

- Never ask for, type, store or repeat a password or a verification code. Logins live only in the
  user's own Chrome password manager.
- Never write account passwords, codes or card details into any file.
- Never place, change or cancel an order on a portal.

## Questions (one at a time)

1. **Business name** as it appears on supplier accounts.
2. **Suppliers.** "Which supplier websites do you order from?" List them back and confirm.
3. **For each supplier, in turn:**
   1. The sign-in page address. If they don't know it, search for "<supplier> customer login" and
      confirm the result with them.
   2. Open that page in Chrome. Ask the user to sign in themselves and let Chrome save the password.
      Wait until they say they're in.
   3. Ask how the site checks it's them: nothing extra, an email code, a text-message code, or an
      authenticator app. Text and app codes mean the scheduled run will pause for them, so say so.
   4. Find the price guide with them: look for "order guide", "price list", "my list", "pricing"
      or "export". Note the clicks it takes and whether there is a CSV or Excel export.
   5. Pick the matching recipe from this plugin's `recipes/` folder. If none matches, record the
      steps you just found as a custom recipe in the settings file.
   6. Note the account name or number shown on the page so each run can confirm it's the right one.
4. **Where the file goes.** Options: keep it in this folder, email it to an import address the user
   gives, or upload it to a web page they name. Ask which.
5. **Price alert.** Default: flag any item that moved 5% or more. Ask if they want a different number.
6. **Schedule.** "When should this run?" Suggest the morning before their usual order day. Tell
   them their computer needs to be on and Chrome open at that time.

## Save the settings

Write `supplier-portals.md` in the connected folder with this shape, and show it to the user:

```
# Supplier portals
Business: <name>
Deliver to: <folder | email address | upload page>
Price alert: <n>%
Schedule: <day(s) and time, time zone>

## <Supplier name>
Sign-in page: <url>
Account shown on page: <name or number>
Verification: <none | email | text | app>
Recipe: <recipe file name, or "custom">
Custom steps: <only if custom>
```

## Test and schedule

1. Run the `pull-price-guides` skill once, now, with the user watching.
2. Fix anything that failed and update the settings file.
3. Create the Cowork scheduled task "Pull supplier price guides" at the agreed time, with the
   instruction "Run the pull-price-guides skill."
4. Finish with a short summary: suppliers set up, where files go, next scheduled run.
