# Rental income: letting a house, condo, room or shop

Read this when the person earns rent from property in Malaysia.

**Snapshot, compiled in late 2026. Check every figure and rule against the current hasil.gov.my pages and the Public Ruling on letting of real property (PR 12/2018 at the time of writing, which may be updated).** Explain things simply. Recommend a tax agent for complicated situations, such as many properties, business-style letting or sales of property.

## Contents
1. Is it ordinary rental or a business?
2. How rental income is taxed
3. Allowable and non-allowable expenses
4. Common situations
5. Folder layout and sheet tab
6. Questions to ask

---

## 1. Ordinary rental (s4(d)) or a business (s4(a))?

- **Ordinary rental (most landlords):** letting a property with few or no services. The income is "rents" under **s4(d)**. It is declared on **Form BE** (in the rental section) if the person has no business income, or on Form B if they do.
- **Rental as a business:** if the person provides **active, comprehensive services** (for example a managed serviced apartment or short-stay letting with cleaning, linen, reception and so on), or lets many properties in an organised way, LHDN may treat it as **business income under s4(a)**. In that case use `business-income-form-b.md`: Form B, capital allowances, and losses that can be carried forward.
- Short-term letting (Airbnb and similar) often depends on the level of service. Explain the difference and suggest confirming with LHDN or a tax agent when unsure.

## 2. How rental income is taxed (ordinary rental)

```
Gross rent received for the year (include rent received in advance for the year, and any amount the tenant pays on the owner's behalf)
− Allowable expenses (from the date the property was first let)
= Net rental income (statutory income from rents)
```

- Net rental income is added to employment and other income, and taxed at the same resident rates after personal reliefs.
- **Several rental properties:** for ordinary rental, all the person's rental income is treated together, so a loss on one property can reduce the profit on another in the same year. Check the current Public Ruling.
- **A rental loss** (expenses more than rent) under s4(d) **can't** be set off against salary or business income, and **can't** be carried forward. It simply means no rental income for that year.
- **No capital allowances** for ordinary rental. Furniture, air-conditioners and appliances bought for a rental unit are not deductible under s4(d). Replacing an existing item like for like may count as a repair: check.
- **Exemption on residential rent (check if it still applies):** for YA2021–YA2025, a resident individual could get **50% of rental income exempt**, for residential homes let at no more than **RM2,000 a month** under a written tenancy agreement, up to certain limits. Check whether the current YA has this or a similar incentive.
- **Deposits:** a security deposit is not income unless it is kept by the owner, for example to cover unpaid rent or damage. It becomes income in the year it is kept.

## 3. Allowable and non-allowable expenses

**Usually allowable** (only for the period the property was let or available for letting, after the first tenancy started):
- **Assessment tax** (cukai taksiran / cukai pintu) and **quit rent** (cukai tanah)
- **Interest on a loan used to buy, build or renovate the let property.** Interest only, not the principal repayment. Keep the bank's yearly loan statement.
- **Fire or home insurance** on the property
- **Repairs and maintenance** that restore the property to its original condition, such as repainting, fixing leaks, servicing the air-conditioner, plumbing
- **Strata maintenance and service charges** (check how the sinking fund is treated)
- **Rent collection or property management fees**
- **Agent fees and stamp duty for renewing** a tenancy
- **Legal fees for drafting a renewal agreement**

**Usually not allowable:**
- **Principal** repayments on the loan
- **Renovation or improvement** that adds value or changes the property, such as an extension, a new kitchen or upgrades (capital)
- Expenses **before the first tenancy**, such as the first agent fee to find the first tenant, the first tenancy agreement and its stamp duty, and repairs to get the property ready to let. These are generally not deductible because they come before the rental income starts. Check the current ruling.
- Furniture, fittings and appliances (capital, and no capital allowances under s4(d))
- Expenses for periods when the property was **not** available for letting (for example while the owner lived in it)
- Personal use, family members living rent-free
- **Real property gains tax (RPGT)** and the costs of buying or selling the property

## 4. Common situations

- **Jointly owned property:** each co-owner declares their share of the net rental income, normally by ownership share. Split the rent and the expenses the same way, unless there is a clear and documented reason for another split.
- **A room let in the person's own home:** only the share of expenses that relates to the let room counts, for example by floor area. Many landlords leave out shared expenses; be conservative.
- **Rent paid into a spouse's account:** the rent belongs to the **owner** of the property, whoever collects it.
- **A property vacant between tenants:** expenses are generally still allowable if the property was actively available for letting. Check.
- **A tenant who stopped paying:** rent that is truly irrecoverable may be treated as a bad debt. Keep evidence of the attempts to collect.
- **Selling a property:** that is RPGT, a separate tax, not covered here. Suggest a tax agent.

## 5. Folder layout and sheet tab

Inside `YA<year>`, add one folder per property, only when needed:

```
30 Rental - <ShortName>/        (e.g. "30 Rental - Condo KL")
   tenancy agreement, rent receipts or bank credits, assessment & quit rent bills,
   loan interest statement, insurance, repair receipts, management fee statements
```

Use a short name such as an area or building nickname. **Don't use the full address**, for privacy.

File names: `2026-02-15_Rental-Repair_SomePlumber_KitchenLeak_RM350.00.jpg`, `2026-12-31_Rental-LoanInterest_SomeBank_AnnualStatement_RM8420.00.pdf`.

Add a **`5 Rental`** tab to the summary sheet:

```
Section A: Properties
  Property | Ownership share (%) | First let on | Monthly rent (RM) | Months let this year | Gross rent (RM, your share)

Section B: Expenses (one row per expense)
  Date | Property | Type (Assessment / Quit rent / Loan interest / Insurance / Repair / Management / Agent-renewal / Other) | Amount (RM) | Your share (RM) = Amount × Ownership share | Allowable? (Yes / No / Check) | Proof | Notes

Section C: Summary
  Total gross rent (your share)        = SUM(...)
  Total allowable expenses (your share) = SUMIF(Allowable?, "Yes", Your share)
  Net rental income                     = MAX(0, gross − expenses)
  Rental loss this year (not carried forward) = MAX(0, expenses − gross)
  Exempt portion (if an incentive applies this YA) = per the current rule
  Taxable rental income                 = net − exempt portion
```

In `2 Tax Estimate`, add a row **"Rental income (net)"** linked to the taxable rental income, and include it in total income. Mark any months that are estimated.

## 6. Questions to ask (only what is relevant)

- How many properties are let, and what type (residential, commercial, a room)?
- Is the property owned alone or jointly? What is the person's share?
- When did the first tenancy start? Was the property let for the whole year?
- What is the monthly rent? Is there a written tenancy agreement?
- Is there a housing loan on it? (Ask for the bank's yearly interest statement.)
- What services are provided to tenants? (This decides between s4(d) and s4(a).)
- Were there any large repairs or renovations this year?
