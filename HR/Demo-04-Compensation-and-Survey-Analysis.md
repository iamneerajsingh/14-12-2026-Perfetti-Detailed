# HR Demo 04 - Compensation (Compa-ratio) and Engagement Survey Analysis

| | |
|---|---|
| **Module** | 4. Analyse data with Analyst agent and Excel |
| **Time slot (IST)** | 2:20-3:05 PM (after HR Demo 03 in the follow-along) |
| **Duration** | About 15 minutes hands-on (+5 min stretch) |
| **Tool(s)** | Copilot in Excel, Analyst agent, Copilot in Word |
| **Use case mapped** | Compensation & Benefits (salary data analysis, benefits communication, policy summaries); Employee Engagement (survey analysis); Learning & Development (training feedback analysis) |
| **Difficulty** | Intermediate |
| **What you'll produce** | Compa-ratio and band position for anonymised salary records, a grade summary, survey themes with scores, a benefits explainer, and (stretch) a training feedback summary |

[← HR index](README.md) | [Sample data (b)](Sample-Data.md#b-salary-bands-and-anonymised-salaries) | [Sample data (c)](Sample-Data.md#c-engagement-survey-comments) | [Sample data (d)](Sample-Data.md#d-training-feedback)

> ⚠️ Salary records are **anonymised** (S01-S15). Use outputs to review pay **structure and groups**, never to rank or score individuals. Pay decisions stay with people, following your policy.

---

## Before you start

- Copy **Sample-Data.md → (b) Salary bands** and **Anonymised salaries** into two sheets (`Bands`, `Salaries`) of one workbook; make each a table named `Bands` and `Salaries`; save as `Copilot-Training/HR/HR-Compensation.xlsx`.
- Copy **(c) Engagement Survey Comments** into `HR-Engagement-Survey.xlsx` (table `Survey`) and save to OneDrive.
- Optional stretch: copy **(d) Training Feedback** into `HR-Training-Feedback.xlsx`.

---

## Steps

### Step 1 - Bring the band mid-point into the salary table

Open `HR-Compensation.xlsx`, select a cell in `Salaries`, open **Copilot**:

```text
Add a column "Band Mid" that looks up the Mid value for each Grade from the Bands table, and a column "Compa-ratio" = Annual CTC / Band Mid, rounded to 2 decimals.
```

✅ **What you should see:** A lookup formula (for example `XLOOKUP`) and compa-ratios from 0.80 to 1.32.

### Step 2 - Position in band and highlighting

```text
Add a column "Position in Band": "Below min" if Annual CTC is below the grade Min, "Above max" if above the grade Max, otherwise "Within band". Highlight Compa-ratio below 0.85 or above 1.15 in amber.
```

✅ **What you should see:** S03 and S14 "Above max"; amber highlights on S03, S04, S08, S10, S14.

### Step 3 - Summary by grade

```text
Create a PivotTable by Grade with count of records and average Compa-ratio, and a count of records outside 0.85-1.15.
```

✅ **What you should see:** A 5-row summary. G1 and G4 have the highest average compa-ratio (1.07). Use this to discuss band design, not individuals.

### Step 4 - Survey themes with Analyst

Open **Analyst**, attach `HR-Engagement-Survey.xlsx`:

```text
Analyse these anonymised engagement survey comments. Group them into 5-7 themes. For each theme show: number of comments, average score, overall sentiment, and 1-2 short representative quotes. Then show average score by department in a chart. Don't try to identify who wrote any comment.
```

✅ **What you should see:** Themes such as pay and allowances, shift timings / work-life balance, career growth, manager support and recognition, tools and manual work, team culture. Average score about **3.27**.

### Step 5 - Turn themes into an engagement campaign idea

```text
Based on the two most negative themes, suggest a 6-week engagement campaign: weekly theme, activity, owner (role, not name), communication channel, and how we'll measure impact in the next pulse survey.
```

✅ **What you should see:** A practical campaign plan in a table.

### Step 6 - Benefits explainer (Word)

Create a Word document `Benefits-Explainer.docx` in OneDrive, open **Copilot**:

```text
Write a one-page, plain-English explainer for employees on how our pay structure works: what a salary band is, what min/mid/max mean, what compa-ratio means, and how pay is reviewed each year. Use a simple example with a fictitious grade (band ₹6.5 lakh mid). Friendly tone, no individual data, end with "Questions? Contact Compensation & Benefits."
```

✅ **What you should see:** A clear explainer suitable for an intranet page or FAQ.

### Step 7 - Compensation policy summary

```text
Summarise this explainer into 5 key points for a manager briefing, and add 3 questions managers commonly ask with short answers.
```

✅ **What you should see:** A short manager-ready summary.

### Step 8 - Stretch: training feedback (L&D)

Open `HR-Training-Feedback.xlsx` in Excel with **Copilot**:

```text
Highlight programmes with Overall Rating below 3.8. Then summarise the comments into 3 improvement themes, and recommend which 2 programmes to redesign first, with reasons.
```

✅ **What you should see:** TR10 and TR03 highlighted (3.5 and 3.6) and a theme of "more practical, real-scenario content".

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Lookup returns #N/A | Grade values have spaces, or Bands not a table | Clean the Grade column; make Bands a table |
| Compa-ratio uses Min instead of Mid | Prompt misread | Restate "divide by the Mid value" |
| Analyst produces too many themes | No limit given | Ask for "5-7 themes maximum" |
| Survey analysis quotes whole comments | Default behaviour | Ask for "short quotes, under 12 words" |

---

## Verify before you trust it

- [ ] Check 3 compa-ratios by hand (e.g., S04 = 5.2 / 6.5 = 0.80)
- [ ] Band position matches Min/Max for each grade
- [ ] Survey themes are supported by the comments shown
- [ ] No output ranks, scores or identifies individuals
- [ ] Benefits explainer matches your actual policy before publishing

Answer keys: [Sample-Data.md (b)](Sample-Data.md#b-salary-bands-and-anonymised-salaries), [(c)](Sample-Data.md#c-engagement-survey-comments), [(d)](Sample-Data.md#d-training-feedback).

---

## Time-saver insight

Compa-ratio checks before an annual pay review and theme analysis of hundreds of survey comments are classic "Excel + reading" marathons. Copilot in Excel and the Analyst agent do the mechanics and first-pass themes quickly; C&B and Engagement teams spend their time on judgement, fairness checks and action plans.
