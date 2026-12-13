# Finance Demo 05 - Monthly Management Letter as a Cowork Skill and Scheduled Task

| | |
|---|---|
| **Module** | 5. Automation with Cowork |
| **Time slot (IST)** | 3:05-3:50 PM (after Demo 04 in the follow-along) |
| **Duration** | About 15 minutes hands-on |
| **Tool(s)** | Copilot Cowork - custom skill (HOW) + automation on a schedule (WHEN) |
| **Use case mapped** | **F4** Monthly management letter / performance reporting pack for Business Unit and Corporate (Finance leader's priority use case) |
| **Difficulty** | Intermediate |
| **What you'll produce** | A saved custom skill "Monthly Management Letter", a test run that creates a Word letter + PowerPoint summary from a set folder, and a monthly scheduled task that applies the skill |

[← Finance index](README.md) | [Sample data (e)](Sample-Data.md#e-monthly-management-letter-data---business-unit-illustrative) | [Previous: Demo 01](Demo-01-Management-Letter-Commentary.md)

---

## Key idea: skill vs automation

| | Custom skill | Automation |
|---|---|---|
| Answers | **HOW** the work is done | **WHEN** the work runs |
| Contains | A process, a format, reference material | A schedule (e.g., "every month on the 4th at 9 AM") or an event trigger (email / Teams message) |
| Managed in | **Customize** | **Scheduled** page (edit, run now, pause, delete; **Runs** tab) |

An automated task can **apply** a custom skill - that's what we build here.

---

## Before you start

- Create this folder structure in OneDrive (or a SharePoint library your Finance team uses):

```text
Copilot-Training/MgmtLetter/
├── Input/
│   └── 2026-11/        <- MgmtLetter-Data-Nov26.xlsx (from Sample-Data section e)
├── Reference/          <- optional: last month's approved letter, commentary style notes
└── Output/
    └── 2026-11/        <- Cowork saves drafts here
```

- Put `MgmtLetter-Data-Nov26.xlsx` (built in [Demo 01](Demo-01-Management-Letter-Commentary.md)) into `Input/2026-11/`.
- Optional: save the Word letter you produced in Demo 01 into `Reference/` as `Approved-Letter-Example.docx` - the skill can follow its style.
- Folder convention rule: **one input folder per month named YYYY-MM**, same file names every month. Consistency is what makes automation reliable.

---

## Steps

### Step 1 - Start building the skill through conversation

Open **Cowork** and enter:

```text
I want to create a custom skill called "Monthly Management Letter" for the Business Unit performance pack. Here is the process:
1. Inputs: the Excel workbook in Copilot-Training/MgmtLetter/Input/<YYYY-MM>/ with tables PL, KPI and FamilySales (₹ lakh). If a Reference folder example exists, follow its style.
2. Produce a Word document "Mgmt-Letter-<YYYY-MM>.docx" with: Executive summary (5 bullets), P&L table for the latest month (Actual, Budget, Last Year, Variance vs Budget, Variance %), commentary on Net Sales, Gross Margin, A&P and EBITDA, product family table and comments, working capital (debtor and inventory days), Actions and open questions.
3. Produce a PowerPoint "Mgmt-Letter-<YYYY-MM>-Summary.pptx" with 5 slides: Headlines, P&L, Product families (with a chart), Working capital, Actions.
4. Rules: numbers in ₹ lakh, one decimal for %; variance = Actual - Budget; flag variances above 5%; never invent reasons - write "[reason to be confirmed]"; list any missing input file or table as a data gap.
5. Save both files in Copilot-Training/MgmtLetter/Output/<YYYY-MM>/. Do not send or share anything.
Ask me any questions you need to make this skill reliable.
```

✅ **What you should see:** Cowork asks a few clarifying questions (for example, which month to use when several exist, who the audience is). Answer them briefly.

### Step 2 - Answer clarifying questions

Example answers:

```text
Use the most recent YYYY-MM folder that contains a workbook. Audience is the BU head and Corporate Finance. Keep the Word letter under 2 pages. If a table is missing, still produce the rest and list the gap at the top.
```

✅ **What you should see:** Cowork summarises the skill definition and offers to save it.

### Step 3 - Save the skill and find it in Customize

Confirm saving (approve if asked). Then open **Customize** and look for **Monthly Management Letter**.

✅ **What you should see:** The skill listed under your skills, with sharing set to **only you** by default.

### Step 4 - Test run the skill on November data

Start a new Cowork conversation:

```text
Use my "Monthly Management Letter" skill for 2026-11.
```

✅ **What you should see:** Cowork plans the steps, reads the workbook, and creates both files in `Output/2026-11/`. Approve file creation if asked. Expect the same headline numbers as Demo 01 (EBITDA ₹246 lakh vs budget ₹331 lakh).

### Step 5 - Review and refine the skill

Open the Word and PowerPoint outputs. Then improve the skill:

```text
Update my "Monthly Management Letter" skill: in the executive summary always lead with EBITDA vs budget; in the PowerPoint, make every slide title a full-sentence message; add a final slide "Data gaps and items to confirm".
```

✅ **What you should see:** Cowork confirms the skill is updated. Re-run Step 4 if time allows to see the difference.

### Step 6 - Schedule it to run every month

```text
Create a scheduled task that runs every month on the 4th at 9:00 AM IST and applies my "Monthly Management Letter" skill to the latest YYYY-MM input folder. When it finishes, draft (don't send) an email to me with the 5 headline messages and any data gaps.
```

✅ **What you should see:** Cowork confirms the schedule. Open the **Scheduled** page - the task is listed with options to **edit, run now, pause or delete**.

💡 **"Working day 3" scheduling:** schedules are set as recurring times (for example, "every month on the 4th at 9 AM"). If your close calendar is "working day 3", choose a fixed date that is usually WD3 or later, and rely on the skill's data-gap rule: if this month's input folder is empty, it reports the gap instead of producing a wrong letter. You can always use **Run now** on the actual WD3.

### Step 7 - Run now and check the Runs tab

On the **Scheduled** page, choose **Run now** for the new task, then open the **Runs** tab.

✅ **What you should see:** A run entry with its status. Open it to see what was produced and whether it is waiting for input.

### Step 8 - Optional: share the skill with a colleague

In **Customize**, open the skill and change sharing from **only you** to **specific users** (pick a colleague in your Finance team).

✅ **What you should see:** The skill is shared. Colleagues run it with **their own** permissions - they need access to the same folders.

### Step 9 - Check credits

```text
/cost
```

✅ **What you should see:** Credits used in this conversation. A monthly scheduled run will use credits each time it runs.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Skill picks the wrong month | Ambiguous folder rule | Add "use the folder name I give, otherwise the latest YYYY-MM" |
| Charts missing in PowerPoint | Chart instruction too vague | Specify chart type and data: "column chart, Actual vs Budget by product family" |
| Scheduled run shows **Needs input** | It needs approval to create files | Open the run, approve; consider whether a file-creation approval is acceptable to keep |
| Can't find skill later | Looking in the wrong place | Skills are in **Customize**; schedules are on the **Scheduled** page |
| Colleague's run fails | They lack folder access | Share the SharePoint folder with them through normal permissions |

---

## Verify before you trust it

- [ ] Output numbers match the input workbook (spot-check 5)
- [ ] Every "[reason to be confirmed]" is closed by a person before distribution
- [ ] Nothing was sent or shared automatically - drafts only
- [ ] The schedule time and recurrence are correct on the **Scheduled** page
- [ ] Data-gap behaviour works - test once with an empty month folder

---

## What's realistic in Cowork vs what needs Copilot Studio / Power Automate

| Need | Cowork skill + schedule | Consider Power Automate / Copilot Studio |
|---|---|---|
| Draft letter and deck from files in set folders | ✅ Good fit | - |
| Update **your** working files on a schedule, with your approvals | ✅ Good fit | - |
| Run exactly on "working day 3" from a corporate close calendar | Partial - fixed date + data-gap check | Power Automate with a calendar lookup |
| Pull data directly from SAP | No - Work from exports | Integration via connectors / IT-supported solution |
| Update linked Excel charts inside a controlled corporate template at scale, for many BUs, with formal approval workflow | Partial | Power Automate / Copilot Studio solution with IT |
| Distribute to a wide audience without human review | No - Not recommended | Formal workflow with approvals |

---

## Time-saver insight

The monthly management letter repeats the same structure every month - only the numbers and reasons change. Capturing **HOW** (the skill) once, and **WHEN** (the schedule) once, means the first draft is waiting in the Output folder on close day. Your time goes into the reasons, judgement and sign-off. Build this on your real folder structure in [Lab 04](../Homework-Labs/Lab-04-Finance-Cowork-Management-Letter-Automation.md).
