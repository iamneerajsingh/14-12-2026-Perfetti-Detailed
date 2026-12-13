# Finance End-to-End Demo: Monthly Management Letter

> **The one Finance demo we run start to finish today.** It follows a single real Finance job (the monthly management letter for the Business Unit and Corporate) through every module: **draft it → prove it → automate it**.

| | |
|---|---|
| **Runs across** | Module 3 (Stage 1), Module 4 (Stage 2), Module 5 (Stage 3) |
| **Time slots (IST)** | Stage 1: 1:28–2:05 · Stage 2: 2:20–3:00 · Stage 3: 3:10–3:44 |
| **Tools** | Researcher, Word, PowerPoint, Outlook, Excel, Analyst agent, Cowork |
| **Use case mapped** | F4 Monthly management letter (tables, graphs and comments from files in set folders) |
| **Difficulty** | Beginner → Intermediate |
| **What you'll produce** | A Word management letter, a 5-slide BU summary deck, a draft cover email, a verified variance analysis with chart, and a saved Cowork skill on a monthly schedule |

All figures are **fictitious** (₹ lakh).

---

## Before you start (do this at 12:45 or as pre-work)

1. In OneDrive, create the folder `Copilot-Training/Finance/`.
2. Upload these files from [Sample-Files](Sample-Files/) into it:
   - `MgmtLetter-Data-Nov26.xlsx` (tables `PL`, `KPI`, `FamilySales`)
   - `Mgmt-Letter-Template.docx`
3. Open `MgmtLetter-Data-Nov26.xlsx` once in Excel for the web to check it opens. Close it.
4. Sign in to the Microsoft 365 Copilot app and check that **Researcher**, **Analyst** and **Cowork** are visible.

💡 **The story:** it is close day for November 2026. Net sales were below budget for the first time this quarter, and the BU head wants the letter by end of day.

---

## Stage 1: Draft it (Module 3, 1:25–2:10)

### Step 1: Start Researcher first (it runs in the background)

Open **Researcher** in the Microsoft 365 Copilot app and enter:

```text
Prepare a one-page briefing for an Indian confectionery manufacturer's finance team on the
external factors most likely to affect monthly results in Q3 FY27 (Oct-Dec 2026):
sugar and cocoa input cost trends, GST compliance changes relevant to manufacturers, and
festive-season demand patterns. Use bullet points, cite every source, and end with
3 questions management should ask. Keep it under 400 words.
```

✅ **What you should see:** Researcher may ask a clarifying question (answer briefly) and then work for several minutes. **Leave it running** and move to Step 2.

⚠️ External facts from Researcher must be checked by the tax or finance owner before they go into an official letter.

### Step 2: Draft the letter in Word from the data file

Open `Mgmt-Letter-Template.docx` in Word for the web. Open **Copilot** and enter (type `/` to pick the workbook):

```text
Using the November 2026 numbers in /MgmtLetter-Data-Nov26.xlsx, fill in this management
letter template. Follow the guidance under each heading. Compare Actual with Budget and
Last Year, use ₹ lakh, and only comment on variances above ±3% or ±₹10 lakh.
Mark anything you are unsure about with [CHECK].
```

✅ **What you should see:** a filled draft letter. The executive summary should say net sales were **₹1,544 lakh vs budget ₹1,585 lakh** and EBITDA **₹246 lakh vs budget ₹331 lakh**.

### Step 3: Tighten for Corporate

Select the executive summary, open Copilot and enter:

```text
Rewrite this as five one-sentence headline messages for Corporate Finance.
Lead with the biggest risk. Keep every number exactly as it is.
```

✅ **What you should see:** five crisp messages. EBITDA shortfall (-₹85 lakh) should come first.

### Step 4: Create the BU summary deck

Save the letter as `Mgmt-Letter-Nov26-Draft.docx`. Open a new PowerPoint presentation, open Copilot and enter:

```text
Create a 5-slide presentation from /Mgmt-Letter-Nov26-Draft.docx for the BU monthly review:
1 title, 2 headline messages, 3 P&L vs budget, 4 product family performance,
5 risks and decisions needed. Keep text short.
```

✅ **What you should see:** a 5-slide draft deck. Save it as `Mgmt-Letter-Nov26-Summary.pptx`.

### Step 5: Draft the cover email

In Outlook, start a new email to yourself. Open **Draft with Copilot** and enter:

```text
Draft a short cover email to the BU head and Corporate Finance attaching the November
management letter and summary deck. Three bullet headlines, one decision we need from them
(approval to reallocate A&P spend), and a request for comments by Wednesday.
```

Use **Coaching by Copilot** to check the tone. **Do not send** — keep it as a draft.

### Step 6: Add the Researcher context

Go back to Researcher. When the briefing is ready, copy the two most relevant points into the **Risks, opportunities and outlook** section of the letter, with the source names.

**Stage 1 checkpoint:** you have a draft letter, a deck and a draft email in under 25 minutes.

---

## Stage 2: Prove it (Module 4, 2:20–3:05)

The draft says *what* happened. Now use Excel and Analyst to check the numbers and explain *why*.

### Step 7: Build a variance view in Excel

Open `MgmtLetter-Data-Nov26.xlsx`, select the `PL` table, open **Copilot** and enter:

```text
Add two columns: "Var vs Budget" = Actual - Budget and "Var vs Budget %" = (Actual - Budget) / Budget.
Then highlight rows for Nov-2026 where the absolute variance is more than 10.
```

✅ **What you should see:** two formula columns added and November rows highlighted. Check: Net Sales -41, Material Cost +23, A&P +14, EBITDA -85.

### Step 8: Explain the EBITDA gap with Analyst

Open the **Analyst** agent, attach `MgmtLetter-Data-Nov26.xlsx` and enter:

```text
Build an EBITDA bridge for November 2026 from Budget (331) to Actual (246) using the PL table:
show the contribution of net sales, material cost, A&P, employee cost and other overheads.
Then use the FamilySales table to show which product family drove the net sales shortfall.
Give me a waterfall chart and a 3-sentence explanation. Show your calculations.
```

✅ **What you should see:** a bridge where the bars add up to -85, a waterfall chart, and **Chewing Gum (-₹41 lakh vs budget)** named as the main net sales driver. Analyst shows the Python it ran — open it and check one number.

### Step 9: Check the trend

Still in Analyst:

```text
Using the KPI table, show Gross Margin %, EBITDA % and Debtor Days for Sep, Oct and Nov 2026
against budget as a line chart. Which KPI moved the most in November and what should we watch?
```

✅ **What you should see:** EBITDA % drops from 19.7% to 15.9% in November, and debtor days rise to 41 against a budget of 35.

### Step 10: Update the letter

Download the waterfall chart and insert it into the letter under **Variance explanations**. Then, in Word Copilot:

```text
Update the Variance explanations section using these verified findings: [paste Analyst's
3-sentence explanation]. Remove any [CHECK] markers that are now confirmed.
```

**Stage 2 checkpoint:** every number in the letter now traces to the workbook, and the chart explains the gap.

---

## Stage 3: Automate it (Module 5, 3:05–3:50)

You have now done the job once by hand with Copilot. Cowork can do it every month.

### Step 11: Set up the monthly folders

In OneDrive, create:

```text
Copilot-Training/MgmtLetter/
├── Input/2026-11/      <- copy MgmtLetter-Data-Nov26.xlsx here
├── Reference/          <- copy Mgmt-Letter-Template.docx and your finished letter here
└── Output/
```

Rule: **one input folder per month, same file names every month.** Consistency is what makes automation reliable.

### Step 12: Build the skill through conversation

Open **Cowork** and enter:

```text
Help me create a custom skill called "Monthly Management Letter".
Process:
1. Read the workbook in Copilot-Training/MgmtLetter/Input/<latest YYYY-MM>/ (tables PL, KPI, FamilySales, ₹ lakh).
2. Fill Mgmt-Letter-Template.docx from the Reference folder, matching the style of the finished letter there.
3. Calculate variances vs Budget and Last Year; only comment on variances above ±3% or ±₹10 lakh.
4. Add an EBITDA bridge chart and a product family chart.
5. Create a 5-slide summary deck.
6. Save both to Copilot-Training/MgmtLetter/Output/<YYYY-MM>/.
Rules: never invent a number; if a table or file is missing, still produce the rest and list
the gap at the top of the letter; mark uncertain items with [CHECK].
```

✅ **What you should see:** Cowork asks a few questions, then shows a skill summary. Review it and save. You can find it later under **Customize**.

### Step 13: Test the skill

```text
Run my "Monthly Management Letter" skill for 2026-11.
```

✅ **What you should see:** a plan, then progress. If Cowork asks for approval to save files, choose **Approve**. Open the output and compare it with the letter you built in Stages 1–2. Type `/cost` to see how many credits the run used.

### Step 14: Schedule it

```text
Schedule my "Monthly Management Letter" skill to run on the 4th of every month at 9:00 AM IST
on the latest input folder. When it finishes, draft (don't send) an email to me with the
five headline messages and any data gaps.
```

✅ **What you should see:** the task appears on the **Scheduled** page, where you can edit, run now, pause or delete it.

💡 **"Working day 3" close calendars:** schedules run on fixed dates. Pick a date that is usually on or after working day 3, and rely on the data-gap rule. Use **Run now** on the real working day 3 if needed.

**Stage 3 checkpoint:** next month, the first draft is waiting in the Output folder. Your time goes into judgement and sign-off.

---

## If Copilot does something different

| What happens | Likely cause | What to do |
|---|---|---|
| Copilot in Excel is greyed out | File not saved in OneDrive, or data not in a table | Open from OneDrive; the sample files already contain tables |
| Word draft uses wrong month | Workbook has three months | Say "November 2026 only" in the prompt |
| Analyst bridge doesn't add to -85 | It mixed months or lines | Ask "Show the calculation; filter to Nov-2026 only" |
| Researcher still running | It takes several minutes | Carry on; come back at Step 6 |
| Cowork can't find the folder | Path typed differently | Paste the folder link from OneDrive |
| Skill misses the chart | Step was unclear | Edit the skill under Customize and add "always include" |

## Verify before you trust it

- [ ] Net Sales, Gross Margin and EBITDA in the letter match the `PL` table exactly
- [ ] The EBITDA bridge adds up from 331 to 246
- [ ] Every comment refers to a real variance above the threshold
- [ ] External facts from Researcher are cited and checked by the owner
- [ ] The email is still a draft
- [ ] A finance owner signs off before the letter goes to Corporate

## What's realistic today and what needs more

| Part of the job | Fit |
|---|---|
| Drafting letter, deck and email from files in set folders | ✅ Good fit for Copilot and Cowork |
| Monthly run on a schedule with a data-gap check | ✅ Good fit for Cowork |
| Pulling data directly from SAP | ⚠️ Not direct — save the SAP export into the Input folder first |
| Fully unattended, high-volume production reporting | ⚠️ Consider Power Automate or Copilot Studio |

## Time-saver insight

The letter has the same structure every month; only the numbers and reasons change. Copilot removes the first-draft work, Analyst explains the gap with evidence, and Cowork makes it repeat. Build it on your own folders in [Lab 04](../Homework-Labs/Lab-04-Finance-Cowork-Management-Letter-Automation.md).
