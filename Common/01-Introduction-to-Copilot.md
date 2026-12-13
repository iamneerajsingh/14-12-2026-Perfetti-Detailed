# Module 1 - Introduction to Microsoft 365 Copilot

| | |
|---|---|
| **Time slot (IST)** | 1:00-1:15 PM |
| **Duration** | 15 minutes |
| **Audience** | Finance and HR together |
| **You will learn** | What Microsoft 365 Copilot is, how it uses your data safely, how to write a strong prompt, and how to use it responsibly |

[← Back to README](../README.md) | [Next: Module 2 - What to use when →](02-What-to-Use-When.md)

---

## Opening poll

Answer in the meeting chat:

> **Which of these takes most of YOUR time every month?**
> A. Pulling data from different files and reconciling it
> B. Writing reports, commentary or emails
> C. Building PowerPoint decks
> D. Chasing people for information and updates
> E. Answering the same questions again and again

💡 Trainer: keep the poll results visible. Refer back to them in Module 5 - most "D" and "E" answers are good Cowork candidates.

---

## What is Microsoft 365 Copilot?

Microsoft 365 Copilot is an AI assistant built into the apps you already use - Word, Excel, PowerPoint, Outlook, Teams - and available in the Microsoft 365 Copilot app as **Copilot Chat**.

You can work with Copilot in four ways:

| Way to work | What it is | Example |
|---|---|---|
| **Copilot Chat** | A conversation you steer turn by turn. Best for single tasks: draft, summarise, research, analyse | "Summarise this email thread about the audit queries" |
| **Agents** | Purpose-built for repeatable or domain tasks. **Researcher** does deep multi-step research with citations; **Analyst** does multi-step data analysis and can run Python | "Analyse these three scenarios and chart the result" |
| **Cowork** | You delegate a multi-step **outcome**. Cowork plans, works across mail, calendar, files and Teams, and produces deliverables. You approve sensitive actions | "Find these 8 invoices across our folders and build a register" |
| **Scout** | Longer-running monitoring of an initiative | Mentioned briefly - not covered hands-on today |

---

## How grounding and permissions work

**Grounding** means Copilot bases its answer on real information, not just general knowledge.

- **Work IQ** grounds Copilot and Cowork in *your* work context - your emails, meetings, files, chats and calendar.
- You can **point it at specific sources**: attach a file, type `/` in Word or Copilot Chat to reference a file, or name the people and folders to use.
- **Permissions are respected.** Copilot and Cowork work under your Microsoft Entra ID identity. They see **only what you can already access**. If you can't open a SharePoint folder, Copilot can't either.
- **Files must be in the cloud.** Copilot in Excel needs a workbook saved to OneDrive or SharePoint. Cowork works with files in OneDrive, SharePoint and Teams - no local file access.

> ⚠️ **What Copilot does not do:** it does not connect directly to SAP. Export reports from SAP (for example, purchase register, MIRO list, trial balance) to Excel, save them to OneDrive or SharePoint, then use Copilot.

---

## The prompt formula

Use four building blocks: **Goal, Context, Source, Expectations.**

| Block | Question to answer | Example phrase |
|---|---|---|
| **Goal** | What do you want? Lead with the outcome | "Draft a one-page commentary on November performance..." |
| **Context** | Why, for whom, what timeframe? | "...for the Business Unit head, who reads it on mobile..." |
| **Source** | Which files, emails, people? | "...using /MgmtLetter-Data-Nov26.xlsx..." |
| **Expectations** | Format, length, tone, what to check | "...as 5 bullets, ₹ lakh, flag anything over 5% vs budget." |

### Finance example: weak → strong

**Weak**

```text
Write commentary on the P&L.
```

**Strong**

```text
Goal: Draft management commentary on November 2026 Business Unit performance.
Context: It goes in the monthly management letter for the BU head and Corporate Finance. Keep it factual and concise.
Source: Use the PL and KPI tables in /MgmtLetter-Data-Nov26.xlsx.
Expectations: 5-7 bullets covering Net Sales, Gross Margin, A&P, EBITDA and working capital. Show Actual vs Budget vs Last Year in ₹ lakh with variance and %. Flag any variance above 5% and suggest one question management should ask. Don't invent reasons - write "[reason to be confirmed]" where the data doesn't explain it.
```

### HR example: weak → strong

**Weak**

```text
Write a job description for a sales manager.
```

**Strong**

```text
Goal: Create a job description for an Area Sales Manager.
Context: FMCG confectionery company, role based in Chennai, managing distributors and a team of 6 sales officers in general and modern trade. Audience is external candidates on LinkedIn and job portals.
Source: Use our standard JD structure: Role purpose, Key responsibilities, KPIs, Qualifications, Competencies, What we offer.
Expectations: Under 450 words, inclusive and gender-neutral language, 6-8 responsibilities, measurable KPIs, no salary figure. End with 3 suggested screening questions.
```

💡 Notice the strong prompts **tell Copilot what not to do** ("don't invent reasons", "no salary figure"). That's one of the easiest ways to improve quality.

---

## Responsible use

### For everyone

- **You are accountable for the output.** Copilot drafts; you review, edit and approve.
- **Check numbers and facts** against the source - especially totals, percentages and dates.
- **Use fictitious or anonymised data** when practising.
- **Read approval cards** in Cowork before choosing **Approve** or **Always allow**.

### Finance

- Treat GST, tax and statutory outputs as **working drafts** - they need human review and sign-off, and confirmation with your tax advisor where regulation is involved.
- Keep an **audit trail**: save the source export, the Copilot output and your reviewed version.
- Don't share unpublished results outside the approved audience.

### HR

- **Never use Copilot to judge, rank or score individual employees** or to make hiring, promotion, pay or exit decisions.
- Use it for **drafting, summarising and aggregate trends** (by department, location, tenure band).
- Check generated JDs and communications for **inclusive, unbiased language**.
- Remove names and personal identifiers from data before analysis whenever possible.

---

## Check your understanding

1. Can Copilot open a SharePoint folder you don't have access to? *(No - it respects your permissions.)*
2. Where must an Excel workbook be saved for Copilot in Excel to work on it? *(OneDrive or SharePoint, with data in a table.)*
3. What are the four parts of the prompt formula? *(Goal, Context, Source, Expectations.)*

[Next: Module 2 - What to use when →](02-What-to-Use-When.md)
