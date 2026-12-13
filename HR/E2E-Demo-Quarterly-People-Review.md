# HR End-to-End Demo: Quarterly People Review for HR Leadership

> **The one HR demo we run start to finish today.** It follows a single HR job (the quarterly people review for the HR head) through every module: **draft it → prove it → automate it**.

| | |
|---|---|
| **Runs across** | Module 3 (Stage 1), Module 4 (Stage 2), Module 5 (Stage 3) |
| **Time slots (IST)** | Stage 1: 1:36–2:05 · Stage 2: 2:28–3:00 · Stage 3: 3:17–3:44 |
| **Tools** | Researcher, Word, PowerPoint, Outlook, Excel, Analyst agent, Cowork |
| **HR areas mapped** | HR Leadership (executive deck, workforce insights), HR Business Partnering (attrition, feedback synthesis, workforce planning), Employee Engagement (survey analysis), Talent Acquisition (recruitment dashboard), HR Operations (process documentation) |
| **Difficulty** | Beginner → Intermediate |
| **What you'll produce** | A Word people-insights note, a 5-slide leadership deck, a draft email, a verified attrition analysis with charts, and a saved Cowork skill on a monthly schedule |

All data is **fictitious and anonymised** (employee IDs only).

⚠️ **Ground rule:** use Copilot for **aggregate trends only**. Never ask it to judge, rank or score individual employees.

---

## Before you start (do this at 12:45 or as pre-work)

1. In OneDrive, create the folder `Copilot-Training/HR/`.
2. Upload these files from [Sample-Files](Sample-Files/) into it:
   - `HR-Headcount-Attrition.xlsx` (table `Headcount`)
   - `HR-Engagement-Survey.xlsx` (table `Survey`)
   - `HR-Open-Requisitions.xlsx` (table `OpenReqs`)
3. Open each file once in Excel for the web to check it opens.
4. Sign in to the Microsoft 365 Copilot app and check that **Researcher**, **Analyst** and **Cowork** are visible.

💡 **The story:** the HR head has asked for a people review before the leadership meeting: how many people are leaving, why, and what HR will do about it.

---

## Stage 1: Draft it (Module 3, 1:25–2:10)

### Step 1: Start Researcher first (it runs in the background)

Open **Researcher** and enter:

```text
Prepare a one-page briefing for an HR leadership team in an Indian FMCG company on
attrition trends among early-tenure sales and manufacturing employees in 2025-2026,
and the retention practices that work best (onboarding, pay, career paths, manager quality).
Use bullet points, cite every source, and end with 3 actions an HR team could start this quarter.
Keep it under 400 words.
```

✅ **What you should see:** Researcher works for several minutes. **Leave it running** and go to Step 2.

### Step 2: Draft the people-insights note in Word

Open a new Word document, save it as `People-Insights-Q3.docx`, open **Copilot** and enter (type `/` to pick the files):

```text
Draft a 1-page people-insights note for the HR head using /HR-Headcount-Attrition.xlsx and
/HR-Engagement-Survey.xlsx. Sections: Headline summary (3 bullets), Attrition snapshot,
What employees are telling us, Hiring status, Recommended actions. Use aggregate numbers only,
no individual employee IDs. Mark anything you are unsure about with [CHECK].
```

✅ **What you should see:** a draft note that says **7 exits out of 25 employees listed**, with Sales having the most exits.

### Step 3: Make it leadership-ready

Select the Headline summary, open Copilot and enter:

```text
Rewrite this for the leadership team in plain business language. Lead with the biggest risk
and keep it under 60 words.
```

### Step 4: Create the leadership deck

Open a new PowerPoint presentation, open Copilot and enter:

```text
Create a 5-slide presentation from /People-Insights-Q3.docx for the quarterly HR leadership review:
1 title, 2 headline summary, 3 attrition snapshot, 4 what employees are telling us,
5 recommended actions and decisions needed. Keep text short.
```

✅ **What you should see:** a 5-slide draft deck. Save it as `HR-Leadership-Review.pptx`.

### Step 5: Draft the email

In Outlook, start a new email to yourself, open **Draft with Copilot** and enter:

```text
Draft a short email to the HR head sharing the quarterly people review note and deck.
Three bullet headlines, one decision we need (approval for an early-tenure retention pilot
in Sales), and a request for a 30-minute review slot this week.
```

Check the tone with **Coaching by Copilot**. **Do not send.**

### Step 6: Add the Researcher context

When Researcher finishes, copy the two most relevant practices into **Recommended actions**, with the source names.

**Stage 1 checkpoint:** a note, a deck and a draft email in under 25 minutes.

---

## Stage 2: Prove it (Module 4, 2:20–3:05)

Now check the numbers and find the real drivers.

### Step 7: Attrition by department and tenure in Excel

Open `HR-Headcount-Attrition.xlsx`, select the `Headcount` table, open **Copilot** and enter:

```text
Add a column "Exited" that is 1 if Exit Date is not blank, otherwise 0. Add a column
"Tenure Band" with values Under 2 yrs, 2-5 yrs and Over 5 yrs. Then create a PivotTable showing
employees, exits and attrition % by Department, and a second one by Tenure Band.
```

✅ **What you should see:** total exits **7 of 25 (28%)**. Sales has the most exits (3 of 7). **7 of the 8 people under 2 years' tenure have left (87.5%)**; nobody with more tenure left.

### Step 8: Find the drivers with Analyst

Open **Analyst**, attach `HR-Headcount-Attrition.xlsx` and `HR-Engagement-Survey.xlsx`, and enter:

```text
Using both files, explain the main drivers of attrition at an aggregate level:
1. Exit reasons ranked by count, with a bar chart.
2. Attrition by tenure band and by department, with a chart.
3. Group the survey comments into themes with sentiment, and link the themes to the exit reasons.
Do not refer to individual employees. Show your calculations.
```

✅ **What you should see:** "Better pay elsewhere" is the top exit reason (3), then "Career growth" (2). The survey themes should include pay and incentives. Open the Python Analyst ran and check one number against Step 7.

### Step 9: Workforce plan

Still in Analyst:

```text
If early-tenure attrition stays at this level, how many Sales hires would we need next quarter
to keep headcount flat? Use the open requisitions in /HR-Open-Requisitions.xlsx as context.
Give a simple table and state your assumptions.
```

✅ **What you should see:** a simple hiring estimate with assumptions spelled out. Treat it as a planning starting point, not a forecast.

### Step 10: Update the note

Download the charts and insert them into the note. Then, in Word Copilot:

```text
Update the Attrition snapshot and What employees are telling us sections using these verified
findings: [paste Analyst's summary]. Remove any [CHECK] markers that are now confirmed.
```

**Stage 2 checkpoint:** every number in the note traces to the workbook, and the drivers are backed by evidence.

---

## Stage 3: Automate it (Module 5, 3:05–3:50)

### Step 11: Set up the folders

In OneDrive, create:

```text
Copilot-Training/PeopleReview/
├── Input/2026-11/   <- copy the three HR workbooks here
├── Reference/       <- copy your finished People-Insights-Q3.docx here
└── Output/
```

### Step 12: Build the skill through conversation

Open **Cowork** and enter:

```text
Help me create a custom skill called "People Review".
Process:
1. Read the headcount, survey and open requisitions workbooks in
   Copilot-Training/PeopleReview/Input/<latest YYYY-MM>/.
2. Calculate exits and attrition % by department and tenure band, top exit reasons,
   survey themes with sentiment, and open roles with days open.
3. Write a 1-page note in the same structure and tone as the note in the Reference folder,
   with two charts.
4. Create a 5-slide leadership deck.
5. Save both to Copilot-Training/PeopleReview/Output/<YYYY-MM>/.
Rules: aggregate data only, never name, rank or score individual employees;
never invent a number; if a file is missing, list the gap at the top.
```

✅ **What you should see:** Cowork asks a few questions, then shows a skill summary. Review and save it. You'll find it under **Customize**.

### Step 13: Test the skill

```text
Run my "People Review" skill for 2026-11.
```

✅ **What you should see:** a plan, progress, and an approval request before saving files. Compare the output with your Stage 1–2 note. Type `/cost` to see credits used.

### Step 14: Schedule it, plus a weekly hiring update

```text
Schedule my "People Review" skill for the 5th of every month at 10:00 AM IST.
Also create a weekly task every Monday at 9:00 AM that summarises open requisitions from
/HR-Open-Requisitions.xlsx (roles open more than 60 days first) and drafts (doesn't send)
an email to me with the summary.
```

✅ **What you should see:** two tasks on the **Scheduled** page. Open the **Runs** tab to see upcoming runs.

**Stage 3 checkpoint:** the monthly people review and the weekly hiring dashboard now prepare themselves. Your time goes into actions and conversations.

---

## If Copilot does something different

| What happens | Likely cause | What to do |
|---|---|---|
| Copilot in Excel is greyed out | File not opened from OneDrive | Open it from OneDrive; the sample file already contains a table |
| Note mentions individual employee IDs | Prompt not explicit enough | Add "aggregate only, no employee IDs" and regenerate |
| Attrition % differs from 28% | Different formula (for example, average headcount) | Ask Copilot to show the formula; agree one method |
| Researcher still running | It takes several minutes | Carry on; return at Step 6 |
| Cowork can't find the files | Path typed differently | Paste the folder link from OneDrive |

## Verify before you trust it

- [ ] Exits (7), headcount (25) and the tenure pattern match the workbook
- [ ] No individual employee is named, ranked or judged
- [ ] Survey themes are supported by actual comments
- [ ] External practices from Researcher are cited
- [ ] The email is still a draft
- [ ] The HR head or HRBP reviews before sharing

## Time-saver insight

Every HRBP builds some version of this review each month or quarter. Copilot drafts it, Analyst explains the drivers, and Cowork makes it repeat. Extend it with your own data in [Lab 06](../Homework-Labs/Lab-06-HR-People-Analytics.md) and [Lab 07](../Homework-Labs/Lab-07-HR-Cowork-Skills-and-Schedules.md).
