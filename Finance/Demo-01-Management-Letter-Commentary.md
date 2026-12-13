# Finance Demo 01 - Management Letter Commentary: Researcher → Word → PowerPoint → Outlook

| | |
|---|---|
| **Module** | 3. Draft content with Researcher, Word, PowerPoint, Outlook |
| **Time slot (IST)** | 1:25-2:10 PM (joint demo 1:25-1:36, follow-along 1:38-2:04) |
| **Duration** | About 25 minutes hands-on |
| **Tool(s)** | Researcher agent, Copilot in Word, Copilot in PowerPoint, Copilot in Outlook |
| **Use case mapped** | **F4** Monthly management letter (BU and Corporate); regulatory context for **F1** GST audit and **F2** Capex refund |
| **Difficulty** | Beginner |
| **What you'll produce** | A Researcher briefing note, a 1-2 page management letter draft in Word, a 5-slide BU summary deck, and a cover email draft |

[← Finance index](README.md) | [Sample data](Sample-Data.md#e-monthly-management-letter-data---business-unit-illustrative)

---

## Before you start

- Copy the three tables from **Sample-Data.md → section (e) Monthly Management Letter Data** into one Excel workbook (sheets `PL`, `KPI`, `FamilySales`), make each an Excel table (**Insert > Table**), and save to OneDrive as `Copilot-Training/Finance/MgmtLetter-Data-Nov26.xlsx`.
- Open the **Microsoft 365 Copilot app** (https://m365.cloud.microsoft) and check you can see the **Researcher** agent.
- Keep a blank Word document open, saved to OneDrive as `Mgmt-Letter-Nov26-Draft.docx`.

---

## Steps

### Step 1 - Start Researcher on regulatory context (runs in the background)

In the Microsoft 365 Copilot app, open **Researcher** and enter:

```text
Research, for an Indian FMCG manufacturing company with GST registrations in several states:
1) What records and reconciliations are typically expected in a GST audit, especially state-wise reconciliation of purchase records and input tax credit to monthly GSTR-3B returns.
2) General background on how capital expenditure related refunds or incentives are usually treated in management reporting when they become effective from a future date (for example, April 2027).
Give a concise briefing note (max 1 page) with headings, cite your sources, and list 5 questions I should confirm with our tax advisor.
```

✅ **What you should see:** Researcher may ask a clarifying question - answer it briefly. It then works for several minutes and returns a structured note with citations and a list of questions. **Move on to Step 2 while it runs.**

⚠️ This is background context only. It is **not** tax advice - confirm everything with your tax advisor.

### Step 2 - Draft the management letter in Word

In `Mgmt-Letter-Nov26-Draft.docx`, open **Copilot** and enter (type `/` and pick the workbook where shown):

```text
Draft the November 2026 monthly management letter for the Business Unit using /MgmtLetter-Data-Nov26.xlsx.
Structure: 1) Executive summary - 5 bullets; 2) P&L table for November: Actual, Budget, Last Year, Variance vs Budget and %, in ₹ lakh; 3) Commentary on Net Sales, Gross Margin, A&P, EBITDA; 4) Product family performance; 5) Working capital (debtor and inventory days); 6) Actions and open questions.
Tone: factual, concise, for the BU head and Corporate Finance. Where the data doesn't explain a variance, write "[reason to be confirmed]" - don't invent reasons.
```

✅ **What you should see:** A structured draft. Net Sales ₹1544 lakh vs budget ₹1585 lakh; EBITDA ₹246 lakh vs budget ₹331 lakh; Chewing Gum as the biggest product-family shortfall; debtor days 41 vs 35 budget. Placeholders where reasons are unknown.

### Step 3 - Check and tighten the numbers

Select the P&L table in the draft and ask Copilot:

```text
Check every number in this table against /MgmtLetter-Data-Nov26.xlsx for November 2026. List any number that doesn't match, and recalculate Variance and Variance % as (Actual - Budget) and (Actual - Budget) / Budget.
```

✅ **What you should see:** Either "all numbers match" or a list of corrections. Fix any mismatch yourself in the table.

### Step 4 - Rewrite the executive summary for Corporate

Select the executive summary and choose **Rewrite** (or ask Copilot):

```text
Rewrite this executive summary for the Corporate Finance team: 3 bullets only, lead with EBITDA vs budget, then Net Sales, then the one key risk. Keep numbers in ₹ lakh.
```

✅ **What you should see:** A shorter, sharper version you can **Replace** or **Insert below**.

### Step 5 - Add the Researcher context

When Researcher finishes, copy its 5 tax-advisor questions. In Word, place the cursor at the end of section 6 and ask:

```text
Add a short sub-section "Compliance notes" with these points, worded as open items to be confirmed with our tax advisor: [paste the Researcher questions]. Keep it under 80 words.
```

✅ **What you should see:** A short compliance sub-section clearly framed as items to confirm, not conclusions. Save the document.

### Step 6 - Create the BU summary deck in PowerPoint

Open PowerPoint, create a blank presentation and save it as `Mgmt-Letter-Nov26-Summary.pptx`. In **Copilot**, choose to create a presentation from a file and enter:

```text
Create a 5-slide presentation from /Mgmt-Letter-Nov26-Draft.docx: 1) November headlines, 2) P&L vs Budget and LY, 3) Product family performance, 4) Working capital, 5) Actions and open questions. One key message as each slide title, maximum 4 bullets per slide, add speaker notes.
```

✅ **What you should see:** A 5-slide draft deck with titles that state the message (for example, "EBITDA below budget driven by margin and A&P").

### Step 7 - Add a chart slide

```text
Add a slide after slide 3 with a simple column chart of November net sales by product family: Actual vs Budget, using the figures in the Word document. Title: "Chewing Gum drives the shortfall vs budget".
```

✅ **What you should see:** A new slide with a chart or a table of the five product families. If Copilot adds a table instead of a chart, select the table and use **Insert > Chart** manually.

### Step 8 - Draft the cover email in Outlook

In Outlook, start a **new email** (address it to yourself for practice). Open **Copilot > Draft** and enter:

```text
Draft a short cover email to the BU head and Corporate Finance sending the November 2026 management letter and summary deck. Include the 3 headline messages (EBITDA ₹246 lakh vs budget ₹331 lakh; Net Sales ₹1544 lakh vs budget ₹1585 lakh; debtor days 41 vs 35 budget), say that items marked "[reason to be confirmed]" will be closed by [date], and ask for comments by [date]. Professional, under 120 words.
```

✅ **What you should see:** A concise draft. Use **Coaching by Copilot** to check tone and clarity. **Attach the files and send only to yourself** during training.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Word Copilot can't find the workbook when you type `/` | File not saved to OneDrive yet, or just created | Save it, wait a minute, type more of the file name after `/` |
| Numbers in the draft don't match the workbook | Copilot misread a table or month | Use Step 3 to check; point it to the exact sheet and month |
| Copilot invents reasons for variances | Prompt didn't forbid it | Add "don't invent reasons - write [reason to be confirmed]" |
| Researcher takes more than 5 minutes | Deep research is multi-step | Carry on with Steps 2-4 and come back |
| PowerPoint can't create from the Word file | File not in OneDrive / not closed | Save and close the Word file, then retry |

---

## Verify before you trust it

- [ ] Every number in the letter and deck traces back to `MgmtLetter-Data-Nov26.xlsx`
- [ ] Variance signs are correct (Actual - Budget) and % uses Budget as the base
- [ ] No variance explanation appears that you can't support - placeholders are still marked
- [ ] Researcher content is labelled as context, with citations, and open items are sent to the tax advisor
- [ ] The email goes only to the intended audience, with the right attachments

---

## Time-saver insight

In real work, the **first draft of the management letter** (structure, tables, factual commentary) is the slowest part. With the data workbook in a fixed OneDrive/SharePoint location, Copilot can produce that draft in minutes, leaving you to add the business reasons and judgement. In [Demo 05](Demo-05-Management-Letter-Cowork-Skill.md) you turn this into a repeatable Cowork skill.
