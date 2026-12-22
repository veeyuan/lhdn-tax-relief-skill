# LHDN Tax Relief Helper: a Claude skill for Malaysian taxpayers

A free Claude skill that helps Malaysian tax residents to manage their personal income tax:

- **employees** (Form BE)
- **freelancers, the self-employed and sole proprietors** (Form B): business expenses, capital allowances, CP500 instalments
- **landlords**: rental income and allowable expenses

It helps you to:

- **check the latest LHDN reliefs** each year (it looks them up every time, so it isn't stuck on one year's rules)
- **sort and name receipts** in Google Drive, by year and by category
- **flag receipts that may not qualify**, and explain why
- **track each relief** in a Google Sheet: cap, used so far, room left
- **estimate the tax**, the tax bracket and the refund or balance due
- **plan year-end spending**, without pushing anyone to spend just to save tax

It works in English, Bahasa Melayu and Chinese. It isn't professional tax advice.

---

## Install (5 minutes, no coding)

1. Download **[`lhdn-tax-relief.skill`](lhdn-tax-relief.skill)** (click the file, then the download button).
2. Open **claude.ai** in a browser or the Claude desktop app. A computer is easiest for this first setup.
   - In **Settings → Capabilities**, turn on **Code execution and file creation** (it may be called **Create and edit files**). Skills don't work without it.
   - Find **Skills** in the settings or customize menu, choose to upload a skill, and pick the file. Menu names change from time to time. On a team or enterprise plan, your admin may need to allow skills.
3. In **Settings → Connectors**, connect **Google Drive** (skip this if it's already connected). Gmail is optional: it lets Claude find e-bills and invoices in your email.
4. In your Google Drive, **create your own main folder** (for example `LHDN`) where you want your tax records kept, and copy its link (right-click → Share → Copy link).
5. Start a new chat, paste the folder link and type, for example:
   - *"Help me set up my LHDN tax relief folder for this year."*
   - *"Tolong semak resit ini boleh claim pelepasan cukai tak?"*
   - *"帮我整理今年的扣税收据"*

Claude will walk you through the rest.

## Using it every year

At the start of each year, paste your main folder link and say *"set up YA2027"* (or whichever year). The skill:
- re-checks LHDN and Budget changes for that year
- creates a new `YA<year>` folder and summary sheet inside your main folder
- carries recurring items over as reminders

## Who it's for

| | Supported |
|---|---|
| Employees (Form BE) | ✅ |
| Freelancers / self-employed / sole proprietors (Form B) | ✅ Organising and estimating. Use a tax agent for complex businesses |
| Landlords (rental income) | ✅ |
| Families, joint or separate assessment, OKU | ✅ |
| Non-residents | ❌ No personal reliefs (flat rate) |
| Companies / partnerships (Form C / P) | ❌ Only the individual partner's side |

## Common questions

**Do I need a paid Claude plan?** Try the free plan first. Claude's Help Center says free accounts can upload skills and connect Google Drive, but usage is limited, so send receipts a few at a time.

**Can I use my phone?** Do the first setup on a computer. After that, you can take photos of receipts and send them from your phone.

**Do I have to upload my payslips?** No. Add up the numbers yourself and type only the totals:

> My income this year: salary RM__, bonus RM__, EPF RM__, SOCSO + EIS RM__, PCB RM__. Single, no children. Estimate my tax.

## Privacy and data safety: please read

Anything you send is uploaded to **Claude**, and files you ask it to save go to **your Google Drive**. No online service is free of the risk of a leak, so share only what is needed.

- **Cover personal details** in the copy you send: name, IC number, address, bank account and card numbers. Keep the **original receipts complete** for 7 years, because LHDN may ask for them.
- **Never share** passwords, TAC or OTP codes, or your MyTax login. This skill never needs them.
- **Keep the Drive folder private.** Don't set it to "anyone with the link", and don't post the link.
- **Check Claude's privacy settings**, where you can choose whether your chats are used to improve its models.
- **Not comfortable uploading documents?** Type the amounts only.

The skill tells Claude not to put IC numbers, bank account numbers or addresses into file names, the sheet or web searches. That is an instruction to an AI, not a guarantee, so check the results. This repository contains no one's personal data.

## Disclaimer

This is a personal project shared for general information. It is **not tax, legal or financial advice**, and it is not affiliated with or endorsed by LHDN or Anthropic.

- AI can make mistakes, and relief caps and rules change every year. The skill tries to check the official LHDN (hasil.gov.my) information each time, and says when it can't.
- Check every amount against LHDN, or ask a licensed tax agent, before you file, especially if you have business, rental or foreign income.
- You are responsible for your own tax return and for how you use this skill. It is provided as is, without any warranty.

## Files

```
lhdn-tax-relief/
├── SKILL.md                    # the workflow Claude follows
└── references/
    ├── onboarding.md           # first-time setup steps
    ├── relief-rules.md         # relief checklist + common traps (yearly snapshot)
    ├── tax-rates.md            # resident tax rates snapshot + how to calculate
    ├── sheet-template.md       # Google Sheet layout and formulas
    ├── business-income-form-b.md  # Form B: freelancers / self-employed
    └── rental-income.md        # rental income
```

Contributions are welcome, especially updates after each Budget.
