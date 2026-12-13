# Lab 03 - Finance: Excel and Analyst Deep Dive (F1 + F2 End-to-End)

[← Homework index](README.md)

| | |
|---|---|
| **Function** | Finance |
| **Estimated time** | 90 minutes (Part 1: 45 min, Part 2: 45 min) |
| **Tools** | Copilot in Excel, Analyst agent |
| **Use cases** | F1 State-wise trial balance for GST audit; F2 Scenario-based IDS computation; F5 (extension) |

---

## Objectives

- Run the **full F1 workflow**: profile → sanitise → state-wise TB → reconcile to returns → audit working paper
- Run the **full F2 workflow**: define logic → base → scenarios → sensitivity → management summary
- Learn to validate Copilot and Analyst outputs with control totals
- Design reusable structures (table names, scenario sheets) for monthly or quarterly reuse

## Prerequisites

- Completed [Finance Demo 02](../Finance/Demo-02-Statewise-Trial-Balance-GST.md) and [Demo 03](../Finance/Demo-03-IDS-Scenario-Modelling.md)
- Workbooks from [Sample-Data (a), (b), (c)](../Finance/Sample-Data.md) saved in OneDrive

## Scenario

The GST auditors will visit in January and want state-wise trial balances reconciled to returns for each month. Separately, management wants the IDS computation re-run whenever sales, RMPM cost or other assumptions change - with a quick answer to "what if?". You'll build both workflows end-to-end on the November sample data so you can reuse them on real exports.

---

## Part 1 - F1: State-wise TB and GST reconciliation (45 min)

### Task 1.1 - Control totals first (5 min)

Before any clean-up, ask Copilot in Excel:

```text
Give me control totals for the PurchaseRegister table: row count, sum of Taxable Value, CGST, SGST, IGST and Total.
```

Write them down. Expected: 20 rows; Taxable Value ₹5183000 (including the duplicate).

### Task 1.2 - Sanitise with a documented log (15 min)

Repeat Demo 02 Steps 1-4 (State Clean, DQ Flag, highlighting). Then:

```text
Create a new sheet "DQ Log" listing every row where DQ Flag is not OK: Row, MIRO Doc No, Vendor, Issue, Suggested action, Owner (role), Status. Suggested actions: duplicate - exclude and inform AP; missing GSTIN - update vendor master and confirm ITC eligibility; tax type mismatch - raise with vendor and tax team.
```

### Task 1.3 - State-wise TB with GL detail (10 min)

```text
Create a "Statewise TB" sheet with a PivotTable: rows State Clean then GL Account and GL Description; values Taxable Value, CGST, SGST, IGST; exclude Duplicate rows; show subtotals per state and a grand total.
```

Check: grand total taxable value = ₹4643000 (control total minus ₹540000 duplicate).

### Task 1.4 - Reconcile and explain (10 min)

Repeat Demo 02 Steps 7-8. Then build a working paper:

```text
Create a sheet "Recon WP" with: State, Register Taxable, Return Taxable, Variance, Register ITC (IGST, CGST, SGST), Return ITC, Variance, Status (Matched / Investigate), Comment. Add a header block: Period Nov-2026, Prepared by [role], Reviewed by [role], Date.
```

### Task 1.5 - Raw vs clean comparison (5 min)

```text
Show what the reconciliation would look like if I had NOT removed the duplicate - which state would show a false variance and how much?
```

Expected: Uttarakhand false variance of ₹540000 taxable / ₹97200 IGST. This is your evidence for why sanitising comes first.

---

## Part 2 - F2: IDS computation scenarios (45 min)

### Task 2.1 - Write down the logic (5 min)

In your workbook, add a sheet "Logic" with the formula and each scenario's rule in words. Analyst performs best when the logic is written explicitly.

### Task 2.2 - Rebuild in Excel with Copilot (15 min)

Before using Analyst, build the Base and S2 directly in Excel so you have an independent check:

```text
In the IDSBase table, add a row "Computed amount" for each quarter = Sales - Purchases - RMPM cost - Other operating costs. Then create a copy of the table called S2 where RMPM cost is increased by 8% only for Q3 FY27, Q4 FY27 and Q1 FY28, and compute the same row.
```

Expected: Base total ₹4760 lakh; S2 total ₹4257.6 lakh.

### Task 2.3 - Full scenario run with Analyst (10 min)

Repeat Demo 03 Steps 1-5 in the Analyst agent. Compare S2 with your Excel result - they must match.

### Task 2.4 - Add your own scenarios (10 min)

```text
Add two more scenarios:
S6 "Price increase": Sales +4% from Q4 FY27 with no volume change (RMPM unchanged).
S7 "Downside": Sales -5% from Q3 FY27 (RMPM moves with volume) plus RMPM +8% from Q3 FY27.
Update the comparison table and chart, and rank all scenarios by total.
```

### Task 2.5 - Two-way sensitivity (5 min)

```text
Create a two-way sensitivity grid of the 5-quarter total: Sales change (-6%, -3%, 0%, +3%, +6%) across rows and RMPM change (-4%, 0%, +4%, +8%) across columns, both applied to all quarters. Highlight cells below the Base total.
```

---

## Challenge / extension

1. **Twelve months of F1:** describe how you'd structure 12 monthly SAP exports (file names, folders, table names) so the same prompts work every month. Ask Copilot to draft a one-page "standard operating procedure".
2. **F5 IBP:** complete [Finance Demo 06](../Finance/Demo-06-IBP-RR-Excel-to-PowerPoint.md) and add a scenario: "supply of Chewing Gum improves to 100% fill rate - what is the revenue and GM impact?"
3. **Real data (safely):** take a real SAP purchase register export for one small state and one month, saved in your own OneDrive. Run Tasks 1.1-1.4. Do not share outputs outside the approved audience; have results reviewed before use.
4. **Actualisation link:** for the MIRO numbers behind a variance, run [Finance Demo 04](../Finance/Demo-04-Invoice-Retrieval-by-MIRO.md) to pull the supporting invoices.

## Success criteria

- [ ] Control totals recorded and tied out (raw ₹5183000; clean ₹4643000)
- [ ] DQ Log with all three issues and actions
- [ ] State-wise TB and reconciliation working paper with only the Maharashtra variance
- [ ] Base and S2 match between Excel and Analyst
- [ ] Two additional scenarios and a two-way sensitivity grid
- [ ] Time recorded for each part

## Reflection questions

1. Which validation step caught (or would have caught) an error?
2. Where did Analyst's "show your work" help you trust - or challenge - the result?
3. What standard file and table structure will you propose to the team for the GST audit?
4. Which parts of the real IDS computation are too complex for this approach, and what would you need?
