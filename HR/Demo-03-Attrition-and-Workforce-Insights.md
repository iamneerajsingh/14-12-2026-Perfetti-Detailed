# HR Demo 03 - Attrition and Workforce Insights with Excel and Analyst

| | |
|---|---|
| **Module** | 4. Analyse data with Analyst agent and Excel |
| **Time slot (IST)** | 2:20-3:05 PM (follow-along 2:33-3:00) |
| **Duration** | About 15 minutes hands-on |
| **Tool(s)** | Copilot in Excel, Analyst agent |
| **Use case mapped** | HR Business Partnering (attrition analysis, workforce planning); HR Leadership (workforce insights) |
| **Difficulty** | Beginner-Intermediate |
| **What you'll produce** | Attrition % by department, tenure band and exit reason; a chart; Analyst insights and a workforce-planning view |

[← HR index](README.md) | [Sample data (a)](Sample-Data.md#a-headcount-and-attrition-apr-nov-2026)

> ⚠️ Look at **aggregate** patterns only. The rating band column is there only to see trends across groups - never use Copilot to judge, rank or score individual employees.

---

## Before you start

- Copy **Sample-Data.md → (a) Headcount and Attrition** into Excel, **Insert > Table**, name it `Headcount`, save as `Copilot-Training/HR/HR-Headcount-Attrition.xlsx`.
- Make sure the Copilot button in Excel is active (workbook saved to OneDrive, data in a table).

---

## Steps

### Step 1 - Add helper columns

Select a cell in `Headcount`, open **Copilot** in Excel:

```text
Add two formula columns: "Exited" = 1 if Exit Date is not blank, otherwise 0; and "Tenure Band" = "Under 2 yrs" if Tenure (yrs) is less than 2, "2-5 yrs" if 2 to 5, otherwise "Over 5 yrs".
```

✅ **What you should see:** Two new columns. Total of Exited = **7**.

### Step 2 - Attrition by department

```text
Create a PivotTable on a new sheet "Attrition" with Department as rows, count of Emp ID and sum of Exited as values, and add attrition % = exits / employees listed.
```

✅ **What you should see:** Overall **28%** (7 of 25). Sales 3 of 7 (42.9%); Finance 0. If the % column isn't added, ask Copilot to add a formula next to the PivotTable.

### Step 3 - Attrition by tenure band

```text
Add a second PivotTable by Tenure Band with the same values and attrition %.
```

✅ **What you should see:** All 7 exits are in **Under 2 yrs** (7 of 8 = 87.5%).

### Step 4 - Exit reasons and chart

```text
Show the count of exits by Exit Reason, sorted from highest to lowest, and create a bar chart of it.
```

✅ **What you should see:** "Better pay elsewhere" (3) at the top, then "Career growth" (2).

### Step 5 - Deeper analysis with Analyst

Open the **Analyst** agent in the Microsoft 365 Copilot app, attach `HR-Headcount-Attrition.xlsx`:

```text
Analyse attrition patterns in this file at an aggregate level only: by department, location, grade and tenure band. Which combinations have the highest attrition? Is there any pattern by rating band across groups? Show your workings and one chart. Don't comment on any individual Emp ID.
```

✅ **What you should see:** Analyst explains its steps (it may run Python), highlights early-tenure attrition in Sales and grades G1-G2, and notes the small sample size.

### Step 6 - Workforce planning view

```text
Assuming the same attrition rates by department continue for the next 4 months, estimate how many replacement hires each department may need. Present a simple table and state your assumptions and the limits of this estimate given the small sample.
```

✅ **What you should see:** A simple projection table with clearly stated assumptions.

### Step 7 - Insights for the HR Business Partner

```text
Write 5 insights and 3 recommended actions for the Sales and Manufacturing HR Business Partners, based only on these aggregate results. Link to likely drivers (pay, career growth, shift timings) but mark them as hypotheses to validate through stay interviews or the engagement survey.
```

✅ **What you should see:** Practical, hypothesis-framed recommendations you can paste into a Word note.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Copilot button disabled | Not saved to OneDrive or not a table | Save to OneDrive, **Insert > Table** |
| Exited counts blanks as exits | Blank cells contain spaces | Ask "treat cells that are empty or contain only spaces as blank" |
| Analyst comments on individual IDs | Prompt not explicit | Repeat "aggregate only; do not mention Emp IDs" |
| Tenure band boundaries differ | "2 to 5" ambiguous | Specify "2 <= tenure <= 5" |

---

## Verify before you trust it

- [ ] Totals: 25 employees, 7 exits, 28% overall
- [ ] Tenure band boundaries are what you intended
- [ ] Small sample size is acknowledged in any conclusion
- [ ] No individual is identified, ranked or scored
- [ ] Real attrition uses average headcount for the period - adjust the formula for real reporting

Compare with the answer key in [Sample-Data.md (a)](Sample-Data.md#a-headcount-and-attrition-apr-nov-2026).

---

## Time-saver insight

HR Business Partners often rebuild the same attrition cuts every month from HRMS exports. With the export saved as a table in OneDrive, Copilot builds the pivots, charts and talking points in minutes, so your time goes into conversations with managers about **why** people leave.
