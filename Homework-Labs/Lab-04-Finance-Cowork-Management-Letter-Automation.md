# Lab 04 - Finance: Cowork Management Letter Automation (on Your Own Folder Structure)

[← Homework index](README.md)

| | |
|---|---|
| **Function** | Finance (AI Ambassadors: required) |
| **Estimated time** | 90 minutes |
| **Tools** | Copilot Cowork (custom skill, scheduled automation), Word, PowerPoint |
| **Use cases** | F4 Monthly management letter (BU and Corporate); F3 invoice retrieval (extension) |

---

## Objectives

- Design a **folder and file convention** that makes the monthly management letter automatable
- Build a robust **custom skill** with clear rules, reference material and data-gap handling
- Schedule it and test **run now**, **Runs** history and approvals
- Decide, honestly, what stays in Cowork and what needs Power Automate / Copilot Studio
- Measure time and credits

## Prerequisites

- Completed [Finance Demo 05](../Finance/Demo-05-Management-Letter-Cowork-Skill.md) and ideally [Lab 02](Lab-02-Finance-Researcher-to-Word-Pack.md)
- A personal OneDrive folder where you can create test sub-folders
- Optional: read access to the real SharePoint location where management letter inputs are kept

## Scenario

Your Finance leader wants the monthly management letter pack (BU and Corporate) to be **drafted automatically** from the files already stored in set locations - tables, graphs and comments updated - so the team only reviews and adds judgement. You'll design and test this safely.

## Safety rules for this lab

- Build and test first with **sample data** in a **personal test folder**.
- When moving to real folders: give the skill **read access only to inputs**, write outputs only to a **Draft** folder, and keep **"don't send or share"** in the skill.
- Do not use **Always allow** for email or sharing actions.
- Don't paste unpublished results into shared channels while testing.

---

## Tasks

### Task 1 - Map your real process (15 min)

In Word or Copilot Chat:

```text
Help me document my monthly management letter process as a table: Step, Input file and location (folder, not file contents), Output, Who does it (role), Time taken, Pain points. Ask me questions one at a time until we have the full process.
```

Identify which steps are **mechanical** (copying numbers, updating tables/charts, first-draft commentary) vs **judgement** (reasons, messages, sign-off).

### Task 2 - Design the folder convention (10 min)

Design (don't move real files yet) a structure like:

```text
MgmtLetter/
├── Input/<YYYY-MM>/     PL.xlsx, KPI.xlsx, FamilySales.xlsx (fixed names)
├── Reference/           Approved letter example, style guide, chart rules
├── Output/<YYYY-MM>/    Draft letter (Word), summary deck (PowerPoint)
└── Archive/
```

Recreate it in your **personal test folder** using the sample data ([Sample-Data (e)](../Finance/Sample-Data.md#e-monthly-management-letter-data---business-unit-illustrative)). Create **two** months: copy the November file into `2026-10` and change a few numbers so you have two different months.

### Task 3 - Build the skill with stronger rules (20 min)

Start from Demo 05, and add rules from your process map. Example:

```text
Create (or update) my custom skill "Monthly Management Letter" with these rules:
- Inputs: Input/<YYYY-MM>/ - required tables PL, KPI, FamilySales. Reference/ holds the approved example and style guide - follow them.
- Outputs: Output/<YYYY-MM>/Mgmt-Letter-<YYYY-MM>-BU.docx, Mgmt-Letter-<YYYY-MM>-Corporate.docx (1 page) and Mgmt-Letter-<YYYY-MM>-Summary.pptx.
- Compare with the previous month folder if it exists and add a "Changes vs last month" section.
- Charts: Net Sales and EBITDA trend (last 3 months), product family Actual vs Budget.
- Number rules: ₹ lakh, variance = Actual - Budget, % to one decimal, flag variances above 5%.
- Never invent reasons - use "[reason to be confirmed]". Start the letter with a "Data gaps" box if any input is missing.
- Never send, share, move or delete files.
```

Test it on both months:

```text
Use my "Monthly Management Letter" skill for 2026-10.
```

```text
Use my "Monthly Management Letter" skill for 2026-11.
```

Check the "Changes vs last month" section on November.

### Task 4 - Test the failure cases (10 min)

1. Create an empty folder `Input/2026-12` and run the skill for 2026-12. Expected: a data-gaps report, not an invented letter.
2. Rename one table in a copy of the workbook and re-run. Expected: the gap is reported.
3. Update the skill if it didn't behave as expected.

### Task 5 - Schedule and observe (10 min)

```text
Schedule my "Monthly Management Letter" skill to run every month on the 4th at 9:00 AM IST for the latest YYYY-MM input folder, and draft (don't send) an email to me with the headline messages and data gaps.
```

On the **Scheduled** page: **Run now**, then check the **Runs** tab. Note any **Needs input** approvals. Run `/cost` in the conversation and record credits.

### Task 6 - Real-folder pilot (optional, 15 min)

Only if you have permission and your manager agrees:
- Point a **copy** of the skill (e.g., "Monthly Management Letter - Pilot") at the real input location (read) and your personal **Draft** output folder.
- Run it once for last month. Compare with the approved letter.
- Record: what matched, what was wrong, what needed judgement.

---

## Challenge / extension

1. **Corporate consolidation:** extend the skill to read several BU folders and produce a Corporate summary table by BU.
2. **F3 add-on:** add a step that uses the invoice retrieval approach from [Finance Demo 04](../Finance/Demo-04-Invoice-Retrieval-by-MIRO.md) to list supporting invoices for any expense line with a variance above 10%.
3. **Share safely:** share the skill with one colleague (specific users), and have them run it on their own test folder.
4. **Advanced:** explore authoring the skill as a `SKILL.md` file in OneDrive, and compare it with the conversational version.
5. **Production view:** write a half-page note: what would need Power Automate or Copilot Studio (e.g., exact working-day scheduling from a close calendar, SAP data pulls, controlled corporate templates, multi-step approvals).

## Success criteria

- [ ] Process map with mechanical vs judgement steps
- [ ] Folder convention created in a test folder with two months of data
- [ ] Skill produces BU, Corporate and deck outputs with correct numbers
- [ ] Data-gap behaviour tested and working
- [ ] Schedule created; Run now and Runs tab checked; credits recorded
- [ ] Nothing sent or shared without approval
- [ ] Time saved estimated: (manual hours) - (review hours)

## Reflection questions

1. What percentage of the monthly letter effort is now mechanical vs judgement?
2. Which rule in the skill made the biggest difference to quality?
3. What would your Finance leader need to see before using this for a real month?
4. What's the realistic boundary between Cowork and a Power Automate / Copilot Studio solution for your team?
