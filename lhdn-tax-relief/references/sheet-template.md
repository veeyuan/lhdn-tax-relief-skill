# Summary Google Sheet: `YA<year> Tax Summary`

The sheet has three tabs, plus `4 Business` for Form B filers (`business-income-form-b.md`) and `5 Rental` for landlords (`rental-income.md`), added only when needed. Keep it plain: bold headers, light fill on header rows, thin borders, number format `#,##0.00`, and frozen header rows. Write formulas with the Sheets formulas tool (or USER_ENTERED), never as plain values.

Row numbers below assume the layout shown. Change the formula ranges if there are more or fewer relief rows.

---

## Tab 1: `1 Reliefs`

```
A1: YA<year> Tax Relief Tracker
A2: Rules checked: <source> on <date>. Figures marked * are not verified against hasil.gov.my.
A3: Main folder: <link to the person's main folder>
Row 4 headers:
A  #
B  Relief
C  Cap (RM)
D  Have Proof (RM)
E  Pending Proof (RM)
F  Claimable (RM)
G  Room Left (RM)
H  Status
I  Notes
```

Each relief the person can use goes in one row from row 5 onwards. Include rows that are not used yet if the relief is relevant to them, so they can see the room left. Leave out reliefs that clearly don't apply (for example child reliefs for someone with no children). Show sub-limits as separate rows marked "(within row N)".

Formulas for row `r`:
- `F r` = `=MIN(C r, D r + E r)`
- `G r` = `=C r - F r`

Sub-limit rows should not be added into the total twice. Leave their F column out of the total, or write the sub-limit amounts only inside the parent row.

The **TOTAL** row (`t` = the last relief row + 1):
- `F t` = `=SUM(F5:F<t-1>)`
- `G t` = `=SUM(G5:G<t-1>)`

For a combined cap (EPF + life insurance), use one row per part and a note, or one row with a combined cap. Make sure the total doesn't count more than the combined cap.

**Status** (dropdown, with conditional colours):
- `Done`: green
- `Need document`: amber
- `Room left`: light blue
- `Not used`: grey

---

## Tab 2: `2 Tax Estimate`

```
A4  Income                          B4  (RM)
A5  Basic salary (12 months)        B5  <value>
A6  Bonus                           B6  <value>
A7  Other taxable allowances        B7  <value>
A8  Total income                    B8  =SUM(B5:B7)
A9  Total reliefs                   B9  ='1 Reliefs'!F<t>
A10 Chargeable income               B10 =MAX(0, B8 - B9)
A11 Tax (by bracket)                B11 =SUMPRODUCT((B10>D5:D14)*(((B10<E5:E14)*B10+(B10>=E5:E14)*E5:E14)-D5:D14)*F5:F14)
A12 Rebate                          B12 =IF(B10<=35000, 400, 0)
A13 Tax payable                     B13 =MAX(0, B11 - B12)
A14 PCB/MTD paid                    B14 <value>
A15 Estimated refund (+) / owe (-)  B15 =B14 - B13
A16 Marginal rate                   B16 =LOOKUP(MAX(0,B10-0.01), D5:D14, F5:F14)
A17 Tax saved per RM100 more relief B17 =100*B16
A18 Room before next bracket        B18 =INDEX(E5:E14, MATCH(MAX(0,B10-0.01), D5:D14, 1)) - B10
A19 Above lower boundary by         B19 =B10 - INDEX(D5:D14, MATCH(MAX(0,B10-0.01), D5:D14, 1))
```

The bracket table is in `D4:F14`. Headers are From, To and Rate. Rates are decimals, formatted as %.

| D (From) | E (To) | F (Rate) |
|---|---|---|
| 0 | 5000 | 0 |
| 5000 | 20000 | 0.01 |
| 20000 | 35000 | 0.03 |
| 35000 | 50000 | 0.06 |
| 50000 | 70000 | 0.11 |
| 70000 | 100000 | 0.19 |
| 100000 | 400000 | 0.25 |
| 400000 | 600000 | 0.26 |
| 600000 | 2000000 | 0.28 |
| 2000000 | 1000000000000 | 0.30 |

Keep `E14` as a **number** (1e12) so the formula works. To show "and above", give it the custom number format `[>=1000000000000]"and above";#,##0`. Replace the table with the current year's rates from Step 0.

Mark estimated inputs (for example a month that has not been paid yet) in column C as "estimate", so the person knows what to update.

Optional: add a scenarios block below, with rows that change one input (a missing document, a different bonus) and the tax that results.

---

## Tab 3: `3 Pending Documents`

```
Row 4 headers:
A  #
B  Document
C  For relief
D  Amount (RM)
E  Where to get it
F  Priority (Must / Optional)
G  Status (Pending / Received / Not needed)
```

Add a row whenever something is claimed without strong proof, or an input is only an estimate (for example the December payslip, the EA form, the insurer's yearly statement). When the document arrives, set the status to `Received` and move the amount in Tab 1 from "Pending Proof" to "Have Proof".

---

## New year

Copy last year's sheet structure. Clear the amounts, update the caps and the bracket table from the new year's rules, and add recurring items (telco bill, gym, insurance) as pending rows.
