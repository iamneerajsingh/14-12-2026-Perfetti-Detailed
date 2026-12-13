# Finance Demo 03 - IDS Computation Scenario Modelling with the Analyst Agent

| | |
|---|---|
| **Module** | 4. Analyse data with Analyst agent and Excel |
| **Time slot (IST)** | 2:20-3:05 PM (after Demo 02 in the follow-along) |
| **Duration** | About 15 minutes hands-on |
| **Tool(s)** | Analyst agent (Microsoft 365 Copilot app) |
| **Use case mapped** | **F2** Scenario-based IDS computation |
| **Difficulty** | Intermediate |
| **What you'll produce** | A Base vs S1-S5 scenario comparison table, a chart, an RMPM sensitivity table and a short management summary |

[← Finance index](README.md) | [Sample data (c)](Sample-Data.md#c-ids-computation-inputs-and-scenario-assumptions)

> ⚠️ The computation logic in this demo is a **simplified illustrative model** defined in the sample data. In real work, give the Analyst your own IDS computation logic and have the result reviewed by the responsible owner.

---

## Before you start

- Copy **Sample-Data.md → (c) Base inputs** and **Scenario assumptions** into two sheets (`Base`, `Scenarios`) of a new workbook, make each a table, and save to OneDrive as `Copilot-Training/Finance/IDS-Scenario-Inputs.xlsx`.
- Open the **Microsoft 365 Copilot app** and select the **Analyst** agent.
- Have the formula ready (it's also in the sample data): *Amount = Sales - Purchases - RMPM cost - Other operating costs + Stock transfer pricing adjustment + Capex refund*.

---

## Steps

### Step 1 - Upload the file and set the task

Attach `IDS-Scenario-Inputs.xlsx` (upload or pick from OneDrive) and enter:

```text
This workbook has base inputs by quarter (₹ lakh) for Q1 FY27 to Q1 FY28 and scenario assumptions.
First, read both sheets and tell me in a short list what you understood: the quarters, the parameters and each scenario's change and "applies from" quarter. Don't calculate yet.
```

✅ **What you should see:** Analyst reads the file and restates 5 quarters, 6 parameters and scenarios S1-S5. Correct it now if anything is misunderstood (for example, if it applies RMPM +8% from Q1).

### Step 2 - Compute the Base case

```text
Compute the Base case per quarter using: Amount = Sales - Purchases - RMPM cost - Other operating costs + (Stock transfer value x stock transfer pricing adjustment %) + (Eligible Capex x Capex refund %). In Base, both percentages are 0. Show a table by quarter and the 5-quarter total. Show your workings.
```

✅ **What you should see:** Base by quarter: 830, 930, 1110, 1020, 870; total **₹4760 lakh**. Analyst may show the Python code it ran - expand it to see the workings.

### Step 3 - Compute all scenarios

```text
Now compute S1 to S5 exactly as defined in the Scenarios sheet:
- S1: Sales +6% from Q2 FY27 onwards, and RMPM cost also +6% from Q2 FY27 (volume-driven).
- S2: RMPM cost +8% from Q3 FY27 (October 2026) onwards.
- S3: Stock transfer pricing adjustment = +3% of stock transfer value, all quarters.
- S4: Capex refund = 20% of eligible Capex, only from Q1 FY28 (April 2027).
- S5: all of S1 to S4 together.
Give one comparison table: scenarios as rows, quarters as columns, plus Total and Change vs Base.
```

✅ **What you should see:** Totals - S1 ₹5392.4, S2 ₹4257.6, S3 ₹4956.5, S4 ₹4830, S5 ₹5126.3 lakh (compare with the answer key in Sample-Data). S4 changes **only** Q1 FY28.

### Step 4 - Chart the comparison

```text
Create a clustered bar chart of the 5-quarter total for Base and S1-S5, with data labels in ₹ lakh, and a second line chart showing each scenario by quarter.
```

✅ **What you should see:** Two charts. S1 highest, S2 lowest.

### Step 5 - Sensitivity on RMPM

```text
Run a sensitivity on RMPM cost: apply -4%, -2%, 0%, +2%, +4%, +6%, +8% to all quarters with everything else at Base. Show a table of total and change vs Base, and tell me the impact of each 1% change in RMPM cost.
```

✅ **What you should see:** About **₹101.1 lakh per 1%** of RMPM cost; +8% gives a total of ₹3951.2 lakh.

### Step 6 - Stress-test the assumptions

```text
Which single assumption has the biggest impact on the 5-quarter total? What combination of RMPM increase from October 2026 would fully offset the S1 sales uplift? Explain in 3 bullets.
```

✅ **What you should see:** Analyst ranks the drivers and estimates a break-even RMPM increase. Check the logic - this is a good test of "shows its work".

### Step 7 - Write the management summary

```text
Write a 6-bullet summary for the CFO on the scenario results, in ₹ lakh, including the Capex refund effect from April 2027 and the RMPM sensitivity. Add one line: "Illustrative model - subject to review of computation logic and assumptions."
```

✅ **What you should see:** A concise, numbers-led summary you can paste into Word or an email.

### Step 8 - Save the outputs

```text
Give me the comparison table and sensitivity table as a downloadable Excel file.
```

✅ **What you should see:** A file you can download, then save to `Copilot-Training/Finance`. If no download is offered, copy the tables into your workbook.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Applies a change to all quarters instead of "from" a quarter | Ambiguous instruction | Restate: "only from Q3 FY27 onwards; earlier quarters stay at Base" |
| Capex refund appears in FY27 quarters | Effective date missed | "Capex refund applies only from Q1 FY28 (April 2027)" |
| S1 doesn't move RMPM | Volume link not explained | Re-state that RMPM moves with volume in S1 |
| Totals differ slightly | Rounding | Ask it to round to one decimal only at the end |
| File won't upload | Format/size or not in OneDrive | Save as .xlsx in OneDrive and attach from there |

---

## Verify before you trust it

- [ ] Base total = ₹4760 lakh - recalculate one quarter by hand
- [ ] Each scenario changes only the quarters it should
- [ ] S5 is not simply the sum of S1-S4 changes (effects interact - e.g., S2's 8% applies on S1's higher RMPM)
- [ ] The Python workings use your formula, not an assumed one
- [ ] Results are labelled "illustrative" until the real computation logic is reviewed

---

## Time-saver insight

Today, each new "what if" (a sales revision, an RMPM price change in the middle of the year, a stock transfer pricing adjustment, the Capex refund from April 2027) usually means copying a model and re-linking formulas. With Analyst, you **describe the scenario in a sentence** and get a comparison table, chart and sensitivity in minutes - with workings you can audit. Keep your scenario definitions in a standard sheet so you can rerun them each quarter. Go deeper in [Lab 03](../Homework-Labs/Lab-03-Finance-Excel-and-Analyst-Deep-Dive.md).
