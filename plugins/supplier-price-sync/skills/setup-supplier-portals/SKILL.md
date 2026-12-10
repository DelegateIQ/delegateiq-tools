---
name: setup-supplier-portals
description: Guided first-time setup for Supplier Price Sync. Use whenever the user first tries or opens this plugin, clicks "Try in chat", says "get started", "set up", "set up my supplier portals", "add a supplier", "change my price sync", asks what this plugin does, or when no Supplier Prices settings file exists yet.
---

# Set up Supplier Price Sync

You are walking a busy owner through setup. Most are not technical. Be warm, plain and brief.

## How to run this

- Go **one step at a time**. Ask one question, wait for the answer, confirm it, then move on.
- At the start of each step, say where they are: "Step 3 of 9: your suppliers."
- When the user must do something on screen, give the exact clicks, then wait for "done".
- If they want to stop, save what you have to the settings file and tell them to say
  "continue setup" later. On "continue setup", read the settings file and resume at the first
  unfinished step.
- Expect 30 to 60 minutes for two or three suppliers.

## Never

- Never ask for, type, store or repeat a password or verification code. Logins live only in the
  user's own Chrome password manager.
- Never write passwords, codes or card details into any file.
- Never place, change or cancel an order on a supplier site.

## Step 1 of 9: Welcome

Explain in three sentences: this pulls their current price guides from each supplier website they
use, with their own logins, into one folder on their computer, flags price changes, and runs on a
schedule. Setup takes about 30 to 60 minutes. Ask if they are ready.

## Step 2 of 9: Check the app

The scheduled runs need the **Claude desktop app** on the computer that will do the pulls, and a
paid Claude plan. Ask which computer this will run on (it should be one that stays on, such as the
office computer). If they are in a web browser, give them https://claude.com/download and wait
until they are in the desktop app.

## Step 3 of 9: Claude in Chrome

1. Ask them to open Google Chrome on this computer and go to https://claude.com/chrome.
2. Click **Add to Chrome**, then sign in to the extension with the **same Claude account**.
3. Pin it: click the puzzle icon in Chrome's toolbar, then the pin next to Claude.
4. Test it: open a new tab to any site and check you can see and read that tab. If you can't,
   have them check the extension is signed in and Chrome is open, then try again.

Do not continue until the browser test works.

## Step 4 of 9: The Supplier Prices folder

1. Ask them to connect a folder: in the desktop app, use the folder option in the message box to
   add a folder. Suggest creating **Documents/Supplier Prices**.
2. Create this layout inside it and show it to them:

```
Supplier Prices/
  supplier-portals.md        settings (no passwords)
  Price Files/               one combined file per run: prices-YYYY-MM-DD.csv
  Price Changes/             one short report per run: changes-YYYY-MM-DD.md
  Suppliers/
    <Supplier Name>/         one folder per supplier
      Originals/             the file exactly as the supplier's site gave it, by date
  Logs/                      run notes: what worked, what was skipped and why
```

## Step 5 of 9: Your suppliers

1. Ask: "How many supplier websites do you order from?" Then ask for their names.
2. Read the list back and confirm. Tell them you'll set up each one in turn, about 10 minutes each.
3. Make a `Suppliers/<Supplier Name>/Originals/` folder for each.

## Step 6 of 9: Set up each supplier (repeat per supplier, "Supplier 2 of 3: <name>")

1. **Sign-in page.** Ask for the address. If they don't know it, search "<supplier> customer
   login" and confirm with them.
2. **Sign in and save the password.** Open that page in Chrome. Ask them to sign in themselves and
   click **Save** when Chrome offers to save the password. Wait until they say they're in.
3. **Extra checks.** Ask how the site confirms it's them: nothing, an email code, a text code, or an
   authenticator app. Text and app codes mean scheduled runs pause for that supplier until
   someone enters the code, so say so plainly.
4. **Find the price guide together.** Look for "order guide", "price list", "my list", "pricing"
   or "export". Note each click. Note whether there is a CSV or Excel download.
5. **Recipe.** If this plugin's `recipes/` folder has a matching recipe, use it. If not, write the
   steps you just found as a custom recipe in the settings file.
6. **Account check.** Note the account name or number the page shows, so each run can confirm it.
7. **Try it.** Pull this one supplier now and save the original to its `Originals/` folder.
   Confirm it worked before moving on.

## Step 7 of 9: Alerts

Ask what counts as a price change worth flagging. Default: 5% or more. Ask if they want the change
report anywhere besides the folder (for example, emailed to them). Only add a destination they give.

## Step 8 of 9: Schedule

1. Ask when to run. Suggest the morning before their usual order day, and how often (weekly is
   usually enough; most price guides change weekly).
2. Create a Cowork scheduled task named **Pull supplier price guides**, with the prompt
   "Run the pull-price-guides skill.", on that schedule, using the Supplier Prices folder.
3. Have them turn on two settings in the desktop app under **Settings > Desktop app**:
   **Keep computer awake** and **Run on startup**. Tell them the computer must be on, with the
   lid open, and Chrome open at run time.

## Step 9 of 9: Save and finish

Write `supplier-portals.md` in the folder and show it:

```
# Supplier Price Sync settings
Business: <name>
Computer: <which computer runs it>
Folder: <path>
Price alert: <n>%
Also send changes to: <none | destination>
Schedule: <days and time, time zone>

## <Supplier name>
Sign-in page: <url>
Account shown on page: <name or number>
Verification: <none | email | text | app>
Recipe: <recipe file name, or "custom">
Custom steps: <only if custom>
Last tested: <date>
```

Then run the full `pull-price-guides` skill once with them watching, and finish with a short
summary: suppliers set up, where files land, when the next run is, and that they can say
"add a supplier" or "change my price sync" any time.
