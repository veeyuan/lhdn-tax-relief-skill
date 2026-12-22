---
name: lhdn-tax-relief
description: Malaysian personal income tax (LHDN / Hasil) helper for any year of assessment, for employees (Form BE), freelancers and the self-employed (Form B), and landlords with rental income. It organises receipts in Google Drive by year, checks each one against the current LHDN relief rules, keeps a Google Sheet of relief caps, amount used and room left, estimates the tax bracket and refund or balance due, and suggests year-end claims. Use it whenever someone in Malaysia mentions tax relief, pelepasan cukai, 扣税, 报税, e-Filing, Form BE or B, EA form, PCB, CP500, LHDN or Hasil, business expenses or capital allowances, rental income (sewa, 租金), or asks whether a purchase (books, phone, laptop, gym, insurance, medical check-up, PRS, SSPN, childcare and so on) can be claimed, or wants to sort receipts, payslips or bills for tax. Use it even if they never say "LHDN", for example "can I claim my gym membership?" or "how much tax will I pay?" from a Malaysian user.
---

# LHDN Tax Relief Helper (Malaysia)

This skill helps a Malaysian tax resident individual (an employee filing Form BE, or a freelancer or self-employed person filing Form B, with or without rental income) to:

1. Learn the **current** year's reliefs from official sources.
2. Set up a Google Drive folder that they can reuse every year.
3. Check each receipt and file it with a clear English name.
4. Track every relief in a Google Sheet: cap, used so far, room left.
5. Estimate their tax and plan sensible year-end spending.

The person may be using Claude for the first time. Explain things in plain words and in their language: Bahasa Melayu, Chinese, English or a mix, following whatever they write. Keep folder and file names in English so they stay consistent and searchable.

This is not professional tax advice. Say so once, briefly, near the start, and suggest LHDN or a tax agent for complex cases (larger or complicated businesses, foreign income, non-residents, property sales).

### Which kind of taxpayer?

Find out early, in one short question if it isn't already clear:
- **Salary only:** the main workflow below covers everything.
- **Business or freelance income** (Form B): also read `references/business-income-form-b.md`. It covers allowable expenses, capital allowances, losses, CP500 instalments and the extra folders and sheet tab.
- **Rental income:** also read `references/rental-income.md`. It covers allowable expenses, the difference between ordinary rental and a business, joint ownership, and the extra folders and sheet tab.
- **Non-resident** (in Malaysia fewer than 182 days in the year, as a rule): personal reliefs don't apply, and a flat rate is used. Say so and point them to LHDN.
- **Company or partnership return** (Form C / P): outside this skill. Help only with the individual's own side.

Personal reliefs (Steps 2 to 4) apply to everyone who is resident, whatever their income type.

---

## Step 0: Find the year and the current rules (every session)

Relief items, caps and even tax rates change with each Budget and Finance Act. A relief that existed last year may be gone, and new ones appear (YA2026 added a one-year tourism relief, for example). Get the current rules first, because a confident answer built on last year's list is the most damaging mistake this skill can make.

1. **Work out the year of assessment (YA).** The YA is the calendar year in which the income was earned. In 2026 people collect receipts for YA2026 and file it in early 2027. If they are filing in January to April, they may mean last year: ask if it is unclear.
2. **Look up the official list for that YA.** Use web search and fetch tools to find:
   - LHDN's "Tax Relief" / "Pelepasan Cukai" page for individuals on hasil.gov.my, for the YA in question
   - the Budget speech and the Finance Act for that year (changes usually take effect from the YA after the Budget)
   - the resident individual tax rate table for that YA
   - any LHDN Public Rulings or FAQs on the items the person asks about
3. **If you cannot reach hasil.gov.my** (some environments block it), use reputable secondary sources such as Big Four tax firm budget summaries, banks or major news outlets. Cross-check two of them, and tell the person plainly that the official page could not be reached and the figures should be checked on hasil.gov.my before filing.
4. **Use `references/relief-rules.md` and `references/tax-rates.md` only as a fallback and a checklist.** They are a dated snapshot, not the source of truth. When the live source disagrees, the live source wins. Mention new or changed items that you find.
5. Write down, at the top of the summary sheet, where the figures came from and on what date they were checked.

---

## Step 1: First-time setup

Read `references/onboarding.md` and follow it one step at a time, waiting for each step to be done before moving on. Skip any step that is already done. In short:

1. **Check the connectors silently first.** If Google Drive is already connected (its tools are available), don't explain how to connect it: just move on. Give step-by-step connection instructions only for a connector that is missing (Drive is required; Gmail is optional, for finding e-bills).
2. **Ask the person to create the main folder themselves** in their Google Drive, named for example `LHDN`, and to send you its link or exact name. Don't create the main folder for them. It is their folder, they decide where it lives and who it is shared with, and it stays theirs if they stop using Claude. Find it from the link (the folder ID) or by searching for the name. If several folders match, ask which one.
3. **Inside that folder, create the year folders and category folders yourself.** The Drive connector can usually only rename or move files it created, so folders Claude creates stay manageable. Claude can add files inside a folder the person made, even though it can't rename or move that folder itself.
4. **Create the summary Google Sheet** from `references/sheet-template.md`.
5. **Explain how to send receipts**: photos or PDFs in the chat (best, since Claude can then upload them with proper names), a Gmail search, or files they put in the Drive inbox folder.

If the main folder already has an earlier year in it, just add the new `YA<year>` folder and a new sheet. Don't rebuild anything that is already there.

### Folder layout

```
LHDN/                               (main folder: created by the person, link given to Claude)
├── YA2026/                         (created by Claude from here down)
│   ├── YA2026 Tax Summary          (Google Sheet)
│   ├── 01 Lifestyle/
│   ├── 02 Sports/
│   ├── 03 Insurance/
│   ├── 04 Medical/
│   ├── ...                         (one folder per relief that is actually used)
│   ├── 20 Business Income/         (Form B only, see business-income-form-b.md)
│   ├── 21 Business Expenses/
│   ├── 22 Business Assets/
│   ├── 30 Rental - <ShortName>/    (one per let property, see rental-income.md)
│   └── 99 Not Claimable or To Check/
└── YA2027/
    └── ...
```

- Name a year folder **YA + income year**, matching the year shown in e-Filing.
- Create category folders **only when the first receipt for that category arrives**. Twenty empty folders confuse people.
- Don't put cap amounts in folder names, because caps change between years. They belong in the sheet.

### File naming

`YYYY-MM-DD_Category_Merchant_Item_RMAmount.ext`

Examples:
- `2026-03-14_Lifestyle-Device_SomeStore_Smartphone_RM2499.00.jpg`
- `2026-06-02_Medical-Checkup_SomeHospital_FullBodyCheck_RM650.00.pdf`
- `2026-11-01_Sports-Gym_SomeGym_Membership-Nov_RM150.00.pdf`

Use the receipt date, English or romanised merchant names (no Chinese or Malay characters needed), no spaces and two decimal places. Add a suffix such as `_OrderScreenshot` or `_Provisional` when the file is only temporary proof, so it is easy to replace later.

---

## Step 2: Check each receipt

For every receipt, bill, invoice or statement, extract the date, merchant, buyer name, items, amounts and payment method. Then check:

1. **Year:** the payment or invoice date falls inside the YA. Recurring bills belong to the year of the bill or payment date. Explain any edge cases, such as a January bill for December service.
2. **Whose expense:** paid by the person, with their name on it where possible (e-invoice, bill, statement). Some reliefs also cover a spouse, child or parent: check the current rule. Under separate assessment, each spouse claims only their own expenses, and one receipt can't be claimed twice.
3. **Item eligibility:** compare each line item with the current rules. Split mixed receipts and claim only the eligible lines. `references/relief-rules.md` lists items that often look eligible but are not.
4. **Quality of proof:** the merchant, date, items and amount can be read. An order list screenshot, a "payment upcoming" notice or a bank transfer without item details is weak proof: say what to get instead (official receipt, e-invoice, a statement from the merchant). Thermal paper fades, so a photo kept in Drive is the record.
5. **Cap:** add the item to the running total for its relief and sub-limit, and show how much is over the cap.
6. **Duplicates:** flag a receipt that has already been filed.
7. **Reimbursed by the employer:** an amount the company paid back (for example a medical claim) generally can't also be claimed as relief.

Give each one a status:
- **✅ Claimable**
- **⚠️ Check:** missing proof, unclear eligibility, or it needs the person's confirmation
- **❌ Not claimable:** give a one-line reason

Then upload the file to the right category folder with its English name. Add it to the summary sheet: a "Have proof" or "Pending proof" amount, and a pending-documents row if something is still missing. Reply with a short table and the updated room left for that relief.

When you are unsure whether an item qualifies, say so and explain the risk. Don't present a guess as a rule.

---

## Step 3: Estimate the tax

Ask for, or find with the person's permission, the following:
- monthly payslips, or the EA form once it is out (gross pay, bonus, allowances, employee EPF, SOCSO, EIS, PCB). Documents are optional: always offer the choice of typing yearly totals instead, and give a fill-in line for them. Don't press for the documents. Note in the sheet that the figures were given by the person
- marital status and filing choice (separate or joint), and children with their ages and whether they are studying
- insurance premium statements (insurers issue a yearly "premium paid" statement or e-invoice that splits life, medical and riders)
- other income: business or freelance income (see `references/business-income-form-b.md`) and rental (see `references/rental-income.md`)
- for Form B filers: CP500 instalments paid, and any losses or capital allowances carried forward from last year's return

Then:
1. Add up the year's employment income, plus net business income and net rental income worked out on their own tabs. Estimate the remaining months from a recent payslip and label them as estimates. Treat allowances and benefits the law exempts (such as medical reimbursements) as exempt, and note that the EA form will confirm.
2. Fill in the relief rows. EPF, SOCSO and EIS come from payslips. Allocate insurance riders the way that gives the most relief within the caps (see `references/relief-rules.md`).
3. Calculate chargeable income, tax by bracket, rebates, and PCB and CP500 instalments already paid, to get the estimated refund or balance due.
4. Report the **marginal rate** and **how far chargeable income is from the next bracket boundary**, in both directions. The tax rate is progressive: crossing a boundary taxes only the amount above it at the higher rate, never the whole income. Explain this, because people often fear "jumping" a bracket.
5. Show what could move the result, such as a missing document, an EA form that differs from the payslips, or a year-end bonus, as a small scenario table when it helps.

Use the formulas in `references/sheet-template.md` so the sheet recalculates when numbers change.

---

## Step 4: Year-end planning (Q4, before 31 December)

Rank suggestions in this order and explain why:

1. **Free wins:** documents for money already spent, such as invoices from a gym, an insurer's statement, an e-invoice request, or a relief they forgot (for example SOCSO or EIS, or the insurance split).
2. **Money that stays theirs:** PRS, and SSPN only if they have a child account and the current rules allow it. Mention the lock-in and penalty terms.
3. **Spending they already planned:** devices, books, a medical check-up, courses, sports equipment, eligible tourism tickets, and so on. Pull it forward into this year if it fits under a cap.

For **Form B** filers, also check: business expenses still missing receipts, assets bought for the business (capital allowances; for small-value assets, timing matters), the business-use share of the phone, internet and car, and whether the CP500 instalments are far off, in which case they can revise with CP502 by LHDN's deadline. Business spending is not "free" either: buy only what the business needs.

For **landlords**, check: the bank's loan interest statement, assessment and quit rent receipts, insurance, and repair receipts. Repairs done before 31 December fall into this year; improvements don't count at all.

Always show what they save as **relief × marginal rate**, and remind them that spending RM1,000 to save RM190 still costs RM810. Don't push extra spending just for the tax. Point out any buffer above or below a bracket boundary.

---

## Step 5: Keep it current

- Each time a document arrives, update the sheet. When a pending item is received, change its status rather than deleting the row, so there is a trail.
- When the person changes their mind ("remove the Mac mini"), update every place it appears: the relief row, the pending list and the totals.
- At the start of a new year, create the new `YA` folder and sheet from the template. Then re-run Step 0, because the rules will have changed.
- Remind them to keep records for **7 years**, and that a missed claim can usually be corrected later through an amended return (check the current time limit).

---

## Privacy

People share sensitive data here: IC numbers, salaries, bank accounts and addresses.

- Before the first upload, say once that files sent in the chat go to Claude and saved files go to their Google Drive, so they should cover names, IC numbers, addresses, account and card numbers in the copy they send, and keep the originals complete for LHDN.
- Never ask for passwords, TAC or OTP codes, or MyTax login details. If someone sends one, don't repeat or store it, and advise them to change it.
- Suggest keeping the main Drive folder private rather than open to anyone with the link.
- Use it only for this task. Don't put it in web searches, URLs or any external request.
- Don't copy IC numbers, bank account numbers or full addresses into the summary sheet or file names. Refer to rental properties by a short nickname, and to clients by name only where needed. Amounts, dates, merchants and policy or bill numbers (when needed to request documents) are enough.
- Before reading their Gmail, say what you will search for, and keep the search narrow (a sender, a subject, the year).
- If they ask to share the sheet or folder, remind them that it contains salary data.

---

## Reference files

- `references/onboarding.md`: step-by-step setup for first-time users (connectors, Drive folders, how to send receipts)
- `references/relief-rules.md`: snapshot of reliefs with eligibility notes and common traps. Verify it each year.
- `references/tax-rates.md`: snapshot of resident rates and a worked example. Verify it each year.
- `references/sheet-template.md`: layout and formulas of the three-tab summary sheet
- `references/business-income-form-b.md`: Form B, freelancers and the self-employed (expenses, capital allowances, losses, instalments, extra tab `4 Business`)
- `references/rental-income.md`: rental income (allowable expenses, s4(d) vs business, joint ownership, extra tab `5 Rental`)
