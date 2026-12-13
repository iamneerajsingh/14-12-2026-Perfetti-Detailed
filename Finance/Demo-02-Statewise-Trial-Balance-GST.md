# Finance Demo 02 - State-wise Trial Balance and GST Reconciliation in Excel

| | |
|---|---|
| **Module** | 4. Analyse data with Analyst agent and Excel |
| **Time slot (IST)** | 2:20-3:05 PM (joint demo 2:20-2:31, follow-along 2:33-3:00) |
| **Duration** | About 15 minutes hands-on |
| **Tool(s)** | Copilot in Excel |
| **Use case mapped** | **F1** State-wise trial balance for GST audit |
| **Difficulty** | Beginner-Intermediate |
| **What you'll produce** | A sanitised purchase register, a state-wise TB PivotTable (State × GL), and a reconciliation of register vs GST return with variances flagged |

[← Finance index](README.md) | [Sample data (a)](Sample-Data.md#a-purchase-register---november-2026) | [Sample data (b)](Sample-Data.md#b-gst-return-summary-by-state---november-2026-gstr-3b-style-itc-totals)

---

## Before you start

- Copy **Sample-Data.md → (a) Purchase Register - November 2026** into cell A1 of a new workbook, **Insert > Table**, rename the table `PurchaseRegister` (**Table Design > Table Name**).
- Add a second sheet `GST-Return-Summary`, paste **(b) GST Return Summary by State** (without the bold Total row), make it a table named `GSTReturn`.
- Save to OneDrive as `Copilot-Training/Finance/Purchase-Register-Nov26.xlsx`. Close and reopen if the Copilot button is greyed out.
- In real work, this register would be an **SAP export** saved to OneDrive/SharePoint - Copilot does not connect to SAP directly.

---

## Steps

### Step 1 - Ask Copilot to profile the data

Select any cell in `PurchaseRegister`, open **Copilot** (Home tab) and enter:

```text
Review the PurchaseRegister table for data-quality issues that would affect a state-wise trial balance and GST reconciliation. Check: inconsistent state names, duplicate MIRO Doc No, missing Vendor GSTIN, and rows where CGST/SGST vs IGST doesn't match the vendor GSTIN state code vs place of supply. List each issue with the row numbers.
```

✅ **What you should see:** A list including Delhi variants (Delhi / NCT of Delhi / DL), TN and "Maharastra", a duplicate MIRO 5105600105 (rows 5 and 20), a blank GSTIN in row 16, and row 17 (Uttarakhand vendor and place of supply, but IGST charged).

### Step 2 - Add a clean state column

```text
Add a formula column "State Clean" that standardises Place of Supply/State: "NCT of Delhi" and "DL" become "Delhi", "TN" becomes "Tamil Nadu", "Maharastra" becomes "Maharashtra"; all others stay the same.
```

✅ **What you should see:** Copilot proposes a formula (for example, nested `IF` / `SWITCH`) and a preview. Select **Insert column**. Only five values remain: Delhi, Haryana, Maharashtra, Tamil Nadu, Uttarakhand.

### Step 3 - Flag issues with a formula column

```text
Add a column "DQ Flag" that shows: "Duplicate" if the MIRO Doc No appears more than once and this is not the first occurrence; "Missing GSTIN" if Vendor GSTIN is blank; "Tax type mismatch" if the first two characters of Vendor GSTIN equal the GST state code of State Clean (Delhi 07, Haryana 06, Maharashtra 27, Tamil Nadu 33, Uttarakhand 05) and IGST is greater than 0; otherwise "OK".
```

✅ **What you should see:** Row 20 = Duplicate, row 16 = Missing GSTIN, row 17 = Tax type mismatch, all others OK.

### Step 4 - Highlight the problem rows

```text
Highlight rows where DQ Flag is not "OK" in light red.
```

✅ **What you should see:** Conditional formatting applied to three rows.

### Step 5 - Build the state-wise trial balance

First filter out the duplicate (or ask Copilot to), then:

```text
Create a PivotTable on a new sheet called "Statewise TB" with State Clean and GL Account as rows, and sum of Taxable Value, CGST, SGST and IGST as values. Exclude rows where DQ Flag is "Duplicate".
```

✅ **What you should see:** A PivotTable on a new sheet. Total taxable value **₹4643000**. If Copilot can't apply the exclusion, add DQ Flag as a **Filter** field and untick "Duplicate".

### Step 6 - Summarise ITC by state

```text
Create a second PivotTable on the "Statewise TB" sheet with State Clean as rows and sum of Taxable Value, IGST, CGST, SGST as values, excluding duplicates, and add a calculated total GST column.
```

✅ **What you should see:** Five states. Delhi total GST ₹148200; Maharashtra ₹62940; Uttarakhand ₹187760.

### Step 7 - Reconcile with the GST return

Go to the `GST-Return-Summary` sheet, select a cell in `GSTReturn`, and enter:

```text
Add columns "Register Taxable Value" and "Register Total GST" that look up the totals for each State from the PurchaseRegister table using State Clean, excluding rows where DQ Flag is "Duplicate". Then add "Variance Taxable" = Taxable Value (Inward) - Register Taxable Value, and "Variance ITC" = Total ITC - Register Total GST.
```

✅ **What you should see:** `SUMIFS`-style formula columns. All states show 0 variance **except Maharashtra: ₹50000 taxable / ₹9000 ITC**.

### Step 8 - Flag and explain

```text
Highlight any row where Variance ITC is not zero. Then write 3 bullets I can use in the GST audit working paper explaining what the variances mean and what documents I should check next.
```

✅ **What you should see:** Maharashtra highlighted, and suggested next steps such as checking for an invoice claimed in the return but not posted in the register, and checking supplier data in GSTR-2B. Treat the bullets as a draft for your review.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Copilot button greyed out | Workbook not saved to OneDrive/SharePoint, or data not a table | Save to OneDrive, **Insert > Table**, reopen |
| Formula column returns errors | Numbers pasted as text, or GSTIN blank | Convert text to numbers (Data > Text to Columns); wrap formula in `IFERROR` |
| "Duplicate" flags both rows 5 and 20 | Formula counts all occurrences | Ask: "flag only the second and later occurrences" |
| PivotTable includes the duplicate | Exclusion not applied | Add DQ Flag as a filter and untick Duplicate |
| Lookups show 0 for Delhi | Lookup used the raw state column | Ask Copilot to use **State Clean** |

---

## Verify before you trust it

- [ ] Total taxable value in the TB (₹4643000) equals the register total minus the duplicate row (₹540000)
- [ ] Each tax amount = rate × taxable value (spot-check 3 rows)
- [ ] Only the expected three DQ flags appear
- [ ] Reconciliation variance appears only where you expect it; you can explain each one
- [ ] The working paper is reviewed and signed off by the responsible person before it goes to auditors

Compare with the trainer answer key in [Sample-Data.md (b)](Sample-Data.md#b-gst-return-summary-by-state---november-2026-gstr-3b-style-itc-totals).

---

## Time-saver insight

For a GST audit across several state registrations, the slow work is **cleaning SAP exports, building state-wise pivots and lining them up with each month's return**. Copilot in Excel creates the clean-up columns, pivots and lookups from plain-English instructions, so you spend your time investigating variances, not building formulas. For 12 months × several states, keep one workbook per month with the same table names and reuse your prompts from the [Prompt Library](../Common/Prompt-Library.md#f1---state-wise-trial-balance-for-gst-audit-copilot-in-excel).
