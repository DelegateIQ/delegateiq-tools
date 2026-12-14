---
name: pull-vendor-files
description: Log in to each vendor portal in the user's Vendor Portal Sync settings and save their order guides or invoices, unchanged, into the Vendor Files folder. Use when the user says "get my order guides now", "pull my vendor files", "pull my order guides", "get my invoices", or when the scheduled task runs.
---

# Pull vendor files

You act for one business, in its own browser, with its own saved logins. You only read what that
business can already see.

## Start

1. Read `vendor-portals.md` in the connected Vendor Files folder. If it's missing or setup isn't
   finished, run the `setup-vendor-portals` skill instead.
2. If the user named one supplier ("get my US Foods guide"), pull only that one.

## For each supplier

1. Open the sign-in page in Chrome. If already signed in, continue.
2. If a sign-in form appears, fill the saved login with the password manager in the settings:
   - **1Password:** request the login through 1Password. Tell the user "<Supplier> needs your
     approval in 1Password" and wait for them to approve.
   - **Chrome:** let Chrome fill the saved login.
   Then click sign in. Never type a password, and never ask for one in chat. If the login doesn't
   fill, ask the user to sign in in the Chrome window and say "done".
3. **Security code.** If the site asks for a text, email or app code:
   - Tell the user plainly: "<Supplier> is asking for a sign-in code. Enter it in the Chrome window
     and say done, or send me the code here if you're away from the computer." Then wait.
   - If they send the code in chat, enter it in the site's code box and continue.
   - Never try to get around the check, and never suggest turning it off.
4. Follow the settings (and recipe) to each file the supplier is set to collect. Confirm the
   account shown matches the settings.
5. Click the site's own download button. Save the file **exactly as downloaded** to
   `<Supplier Name>/Order Guides/` or `<Supplier Name>/Invoices/`, named
   `YYYY-MM-DD <original file name>`. Do not open, edit, convert or combine it.
6. Never click anything that places, changes or cancels an order.

## When something goes wrong

If a page doesn't match the steps after two tries, or the site shows an error:
- Skip that supplier, keep going with the rest.
- Tell the user what you saw, the likely cause (site redesign, expired login, new security step),
  and the fix you suggest.
- If the user tells you how it works now, update that supplier's custom steps in the settings.

## Finish

1. Append to `Logs/<YYYY-MM>.md`: date and time, each supplier and file saved, anything skipped
   and why.
2. Report in a few short lines: what was saved and where, and anything that needs the user.
   Don't add suggestions or analysis.
