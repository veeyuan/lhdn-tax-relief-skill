# First-time setup guide

Go through this one step at a time with the person, in their language. Many people using it have never used Claude, connectors or Google Sheets formulas. Confirm that each step is done before starting the next.

## 1. Explain what will happen (keep it short)

Explain it roughly like this:

> I'll help you keep all your tax receipts in one Google Drive folder, sorted by year and category, and a Google Sheet that shows how much of each tax relief you've used and how much tax you'll probably pay. You can send me photos of receipts at any time and I'll check them and file them.

Also mention:
- It is **not** professional tax advice. They file on MyTax / e-Filing themselves.
- Their documents stay in **their own** Google Drive.

## 2. Connectors: only if they are missing

First check silently whether Google Drive tools are already available (look at the available tools, or do a connectors or tool search).

- **Drive is already connected:** don't explain how to connect it, and don't ask the person to confirm. Go straight to step 3. Mention Gmail only once, in one line, as optional ("If you also connect Gmail, I can find e-bills for you").
- **Drive is not connected:** guide them. The labels in the Claude app change over time, so describe the idea rather than exact button names:
  1. In the Claude app or claude.ai, open **Settings → Connectors** (or the "+" / tools menu in the chat box).
  2. Find **Google Drive** and click **Connect**. Sign in with the Google account where they want the receipts kept, and allow access.
  3. Optional: connect **Gmail** as well, for e-bills, gym invoices and insurer statements. Claude only searches when asked, and says what it will search for first.
  4. If the **Google Sheets** connector is listed separately and not yet connected, connect it too, because it is needed for formulas.
  5. Come back to the chat and say "done".

If a connector can't be found, the person may be on a plan or organisation where it is turned off. In that case, offer the **manual mode**: they create the folders themselves following the layout below, and Claude gives them file names and sheet values to paste.

## 3. The main folder: the person creates it

Ask the person to create the main folder themselves. Don't create it for them: it is their folder, in a place they choose, shared only as they decide.

Say something like:

> In your Google Drive, create a new folder (for example **LHDN**) where you want your tax records kept. Then send me the folder's link (in Drive: right-click → Share → Copy link) or its exact name.

Then:
1. **They send a link:** take the folder ID from the link (the part after `/folders/`) and read the folder's details to confirm it is a folder that you can add files to.
   **They send a name:** search Drive for folders with that name. If more than one matches, show them (name, where it is, last modified) and ask which one.
2. If the person had already made the folder earlier, or has older years in it, reuse it. Don't change what is already there.
3. **Inside the main folder, Claude creates the rest**: `YA<year>`, and the category folders as receipts come in. The Drive connector can usually only rename or move files it created itself, so this keeps everything below the main folder manageable. Claude can't rename or move the main folder itself, and doesn't need to.
4. Create category folders only when the first receipt for that category arrives. Number them so they sort well, for example `01 Lifestyle`, `02 Sports`, `03 Insurance`, `04 Medical`, `05 Education`, `06 Parents`, `07 Childcare`, `08 PRS`, `09 SSPN`, `10 Donations`, `99 Not Claimable or To Check`.
5. Optionally create a `00 Inbox` folder. The person drops files there, Claude reads them and files a renamed copy. Claude may not be able to move the person's own uploads: say so, and suggest they delete the originals once the copies have been checked.
6. Set the year folder's description to something like: "Year of Assessment <YA>: receipts for income year <YA> (Jan–Dec), filed via e-Filing in <YA+1>. Keep for 7 years."
7. Remember the main folder's link or ID in the conversation, and write it at the top of the summary sheet so it is easy to find next year.

## 4. Create the summary sheet

Create a Google Sheet named `YA<year> Tax Summary` inside the year folder, following `sheet-template.md`. Fill the relief caps from Step 0 (the current rules), not from memory. Share the link.

## 5. How to send receipts

Tell them the options:
- **Photos or PDFs in the chat** (easiest). Claude reads them, checks them, names them and uploads them. If Claude is running somewhere that cannot upload chat attachments to Drive, it gives the file name, and the person uploads the file to the folder Claude names.
- **Gmail**: "Find my 2026 bills from <provider>". Claude finds and saves the PDF attachments.
- **The Drive inbox folder**: they upload, then tell Claude.

Tips to share:
- Take photos flat, in good light, with the whole receipt in the frame. Thermal receipts fade within months.
- Ask the shop for an **e-invoice** or a receipt in your own name for big items. Since 2025 most merchants can issue an e-invoice with the buyer's name and tax ID number.
- Keep everything for **7 years** after the year of assessment.

## 6. Every new year

Say: "Next year, just give me the link to your main folder and say 'set up YA<next year>'". Claude will re-check the latest LHDN rules, create the new folder and sheet, and copy across any recurring items such as monthly bills, insurance and gym, as **pending** rows.

## Troubleshooting

- **"Can't edit / can't move file"**: the file was created by the person, not by Claude. Ask them to move it, or let Claude save a renamed copy.
- **Upload fails for a chat attachment**: some environments can't pass attachments to Drive. Give the person the exact file name and target folder and let them upload it.
- **Formulas show as text**: use the Sheets formulas tool or USER_ENTERED input, not raw values.
- **hasil.gov.my can't be reached**: use reputable secondary sources and mark the figures "to verify".
