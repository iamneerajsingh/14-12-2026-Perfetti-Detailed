# Lab 02 - Finance: Researcher to Word Pack

[← Homework index](README.md)

| | |
|---|---|
| **Function** | Finance |
| **Estimated time** | 60 minutes |
| **Tools** | Researcher agent, Copilot in Word, Copilot in PowerPoint, Copilot in Outlook |
| **Use cases** | F4 Monthly management letter; regulatory context for F1 (GST audit) and F2 (Capex refund from April 2027) |

---

## Objectives

- Use Researcher to build a cited briefing and turn it into structured Word content
- Produce a full management letter with Corporate and BU versions from one data source
- Build a reusable Word template and prompt set for next month
- Practise separating **facts from data**, **context from research**, and **judgement from you**

## Prerequisites

- Completed [Finance Demo 01](../Finance/Demo-01-Management-Letter-Commentary.md)
- `MgmtLetter-Data-Nov26.xlsx` saved in OneDrive ([Sample-Data (e)](../Finance/Sample-Data.md#e-monthly-management-letter-data---business-unit-illustrative))

## Scenario

The CFO wants the November management letter in two versions: a **BU version** (detailed) and a **Corporate version** (one page). The audit committee has also asked for a short note on GST audit readiness and how the Capex refund effective April 2027 will be reflected in reporting. You have one afternoon.

---

## Tasks

### Task 1 - Researcher briefing (15 min, mostly waiting)

Open **Researcher**:

```text
Prepare a 1-page briefing for the Finance team of an Indian FMCG manufacturer with multiple state GST registrations:
1) Typical GST audit readiness checklist: state-wise reconciliations of books vs GSTR-3B, ITC documentation, vendor GSTIN validation.
2) Common reasons for differences between purchase registers and returns.
3) General considerations for reflecting a capital-expenditure-related refund or incentive that becomes effective from April 2027 in management reporting and forecasts.
Use headings, cite sources, and end with 6 questions to confirm with our tax advisor. Flag anything that depends on state-specific rules.
```

While it runs, start Task 2. When finished, save the output into a Word document `GST-Capex-Briefing.docx`.

⚠️ Treat this as context only - confirm with your tax advisor before relying on it.

### Task 2 - Build a letter template (10 min)

Create `Mgmt-Letter-Template.docx` in OneDrive. Ask Copilot in Word:

```text
Create a reusable template for a monthly Business Unit management letter with these headings and short instructions in [square brackets] under each: Executive summary; P&L Actual vs Budget vs LY (table); Net Sales; Gross Margin; A&P; EBITDA; Product family performance; Working capital; Compliance notes; Actions and open questions. Add a header "Month: [MMM-YYYY] | Version: [Draft/Final] | Prepared by: [role]".
```

### Task 3 - BU version (15 min)

Save a copy of the template as `Mgmt-Letter-Nov26-BU.docx`. Fill it section by section with Copilot, for example:

```text
Fill the "P&L Actual vs Budget vs LY" section with a table for November 2026 from /MgmtLetter-Data-Nov26.xlsx: all P&L lines, Actual, Budget, LY, Variance vs Budget, Variance %, Growth vs LY %. ₹ lakh.
```

```text
Fill the "Product family performance" section from the FamilySales table: a table plus 3 bullets on the biggest movements vs budget and vs LY. Use "[reason to be confirmed]" where the data doesn't explain.
```

```text
Fill "Compliance notes" with 3 short open items based on /GST-Capex-Briefing.docx, framed as items to confirm with our tax advisor.
```

Also ask for a **three-month trend** (Sep-Nov) of Net Sales, GM % and EBITDA %.

### Task 4 - Corporate version (10 min)

```text
Using /Mgmt-Letter-Nov26-BU.docx, create a one-page Corporate version: 3 headline bullets (lead with EBITDA vs budget), a compact table (Net Sales, Gross Margin, EBITDA, GM %, EBITDA %: Actual, Budget, LY), 3 key risks, and 3 actions. No more than 300 words excluding the table.
```

Save as `Mgmt-Letter-Nov26-Corporate.docx`.

### Task 5 - Deck and email (10 min)

- PowerPoint: create a 5-slide deck from the Corporate version (see Demo 01 Step 6).
- Outlook: draft the cover email (to yourself) with the 3 headlines and the date by which open items will be closed.

---

## Challenge / extension

1. **Consistency check:** ask Copilot in Word to compare the BU and Corporate versions: "List any number or statement that differs between /Mgmt-Letter-Nov26-BU.docx and /Mgmt-Letter-Nov26-Corporate.docx."
2. **Next-month dry run:** change 5 numbers in the workbook to simulate December, and regenerate only the changed sections. Time yourself.
3. **Style guide:** ask Copilot to extract a style guide (tone, number format, wording) from your best letter, and save it to use in [Lab 04](Lab-04-Finance-Cowork-Management-Letter-Automation.md).

## Success criteria

- [ ] Cited Researcher briefing saved, with tax-advisor questions
- [ ] Reusable letter template created
- [ ] BU and Corporate versions with numbers matching the workbook
- [ ] Deck and cover email drafted
- [ ] All "[reason to be confirmed]" items listed for follow-up
- [ ] Time recorded: usual time vs time with Copilot

## Reflection questions

1. Which section of the letter benefited most from Copilot? Which still needs most of your judgement?
2. How did you make sure Researcher content didn't get mixed with your company's facts?
3. What would you need (folders, file names, template) to make this repeatable every month?
