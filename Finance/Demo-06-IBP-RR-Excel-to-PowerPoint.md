# Finance Demo 06 - IBP RR: From Planning Output to Financial View and PowerPoint

| | |
|---|---|
| **Module** | 4. Analyse data (stretch) or 5. Automation with Cowork (optional skill) |
| **Time slot (IST)** | 2:20-3:05 PM stretch, or 3:05-3:50 PM if you finish Demos 04-05 early |
| **Duration** | About 20 minutes hands-on |
| **Tool(s)** | Copilot in Excel, Copilot in PowerPoint, optional Cowork skill |
| **Use case mapped** | **F5** IBP RR meeting - convert demand and supply planning outputs into financial format per product family and update the presentation |
| **Difficulty** | Intermediate |
| **What you'll produce** | A financial view per product family (revenue, standard cost, gross margin, fill rate, revenue at risk), a PivotTable and chart, and a 4-slide IBP RR summary deck |

[← Finance index](README.md) | [Sample data (f)](Sample-Data.md#f-ibp-demand-and-supply-plan-by-product-family)

---

## Before you start

- Copy **Sample-Data.md → (f) IBP Demand and Supply Plan by Product Family** into Excel, **Insert > Table**, name it `IBP`, save as `Copilot-Training/Finance/IBP-Plan-Q4FY27.xlsx`.
- Remember the conversion: **₹ lakh = tonnes × ₹/kg ÷ 100**.
- Create a blank PowerPoint `IBP-RR-Q4FY27.pptx` in the same folder.

---

## Steps

### Step 1 - Add financial columns

Select a cell in `IBP`, open **Copilot** and enter:

```text
Add these formula columns to the IBP table:
- Revenue (₹ lakh) = Supply Plan Volume (t) x Net Price (₹/kg) / 100
- Std Cost (₹ lakh) = Supply Plan Volume (t) x Standard Cost (₹/kg) / 100
- Gross Margin (₹ lakh) = Revenue - Std Cost
- GM % = Gross Margin / Revenue
- Fill Rate % = Supply Plan Volume / Demand Volume
- Revenue at Risk (₹ lakh) = (Demand Volume - Supply Plan Volume) x Net Price / 100
```

✅ **What you should see:** Six new columns. Check one row: Hard Candy Jan-2027 = 400 t × ₹210 / 100 = **₹840 lakh** revenue.

### Step 2 - Highlight supply gaps

```text
Highlight rows where Fill Rate % is below 97% in amber.
```

✅ **What you should see:** Conditional formatting on rows where supply is short of demand.

### Step 3 - Build the financial format per product family

```text
Create a PivotTable on a new sheet "Financial View" with Product Family as rows and Month as columns, showing sum of Revenue (₹ lakh). Below it, add a second PivotTable by Product Family with sum of Demand, Supply, Revenue, Std Cost, Gross Margin and Revenue at Risk for the quarter.
```

✅ **What you should see:** Quarter totals - Revenue **₹11512.25 lakh**, Gross Margin **₹4872.10 lakh**, overall fill rate about 96.8% (see answer key in Sample-Data).

### Step 4 - Add a chart

```text
Create a clustered column chart of Revenue and Gross Margin by Product Family for the quarter.
```

✅ **What you should see:** A chart on the Financial View sheet. Hard Candy and Chewing Gum are the largest.

### Step 5 - Get the talking points

```text
Give me 5 insights for the IBP RR meeting: which product families have the biggest revenue at risk from supply gaps, which have the highest and lowest GM %, and what decisions the meeting should take.
```

✅ **What you should see:** Insights citing specific families and ₹ lakh values. Save the workbook.

### Step 6 - Create the summary deck

Open `IBP-RR-Q4FY27.pptx`, open **Copilot** and enter:

```text
Create a 4-slide IBP RR summary for Jan-Mar 2027 using /IBP-Plan-Q4FY27.xlsx: 1) Headlines (revenue, gross margin, fill rate), 2) Financial view by product family (table in ₹ lakh), 3) Supply gaps and revenue at risk, 4) Decisions needed. Slide titles as full-sentence messages; speaker notes on each slide.
```

✅ **What you should see:** A 4-slide draft. If the table isn't created, copy the PivotTable from Excel and paste it onto slide 2.

### Step 7 - Update an existing deck next month (practice)

Change one value in Excel (for example, Chewing Gum Mar-2027 supply 310 → 330), save, then in PowerPoint:

```text
Update slides 1 to 3 using the latest numbers in /IBP-Plan-Q4FY27.xlsx. Tell me which numbers changed.
```

✅ **What you should see:** Copilot revises the slides and lists the changes. Check the changed numbers yourself.

### Step 8 - Optional: make it a Cowork skill

In **Cowork**:

```text
Create a custom skill "IBP RR Financial Pack": take the latest IBP planning workbook in Copilot-Training/IBP/<YYYY-MM>/, add the financial columns (Revenue, Std Cost, Gross Margin, GM %, Fill Rate, Revenue at Risk using tonnes x ₹/kg / 100), build the product-family summary and chart in a new Excel file, and create a 4-slide PowerPoint (Headlines, Financial view, Supply gaps, Decisions). Save outputs in the same folder. Don't share or send anything.
```

✅ **What you should see:** Cowork asks clarifying questions and saves the skill in **Customize**. Run it with "Use my IBP RR Financial Pack skill for 2027-01".

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Revenue 1000× too big/small | Unit conversion missed | Restate: "tonnes × ₹/kg ÷ 100 gives ₹ lakh" |
| GM % shows as 0.42 not 42% | Number format | Ask Copilot to "format GM % and Fill Rate % as percentages" |
| PivotTable doesn't include new columns | Pivot built before columns added | Refresh the PivotTable or recreate it |
| PowerPoint ignores the workbook | File not saved / not in OneDrive | Save and close Excel, retry |

---

## Verify before you trust it

- [ ] Recalculate one family by hand (e.g., Lollipops quarter revenue)
- [ ] Quarter revenue total = ₹11512.25 lakh, Gross Margin = ₹4872.10 lakh
- [ ] Fill rate and revenue at risk use **demand**, not supply, as the base
- [ ] Deck numbers match the workbook after every refresh

---

## Time-saver insight

After every demand and supply planning meeting, someone converts the planning output into a financial view per product family and updates the RR deck. With consistent column names, Copilot does the conversion, pivots, chart and deck draft in minutes, and a Cowork skill can repeat the same steps every month.
