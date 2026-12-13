# Microsoft 365 Copilot and Copilot Cowork for Finance and HR

**Hands-on training repository for Finance and HR teams in an FMCG / confectionery business**

Aligned to Microsoft course **AB-6008: Delegate work with AI (Copilot Cowork)** | Delivered by Neeraj Kumar, Microsoft Technical Trainer

Welcome! This repository has everything you used in the live session: demos, prompts, sample data and homework labs. Finance team members taking part as **AI Ambassadors for Finance** will find extra depth in the Finance demos and labs. HR team members have their own track with the same structure.

> ⚠️ **All sample data in this repository is fictitious and for training only.** Vendor names, GSTINs (deliberately fake), MIRO numbers, employee IDs, salaries and financial figures are invented. Product families are generic confectionery categories (Hard Candy, Chewing Gum, Lollipops, Mints, Chewy Candy).

---

## Live session agenda - Monday 14 December 2026, 1:00 PM - 4:00 PM IST

| Time (IST) | Module | Mins | Open this |
|---|---|---|---|
| 1:00-1:15 | 1. Introduction to Copilot | 15 | [Common/01-Introduction-to-Copilot.md](Common/01-Introduction-to-Copilot.md) |
| 1:15-1:25 | 2. What to use when | 10 | [Common/02-What-to-Use-When.md](Common/02-What-to-Use-When.md) |
| 1:25-2:10 | 3. Draft content with Researcher, Word, PowerPoint, Outlook | 45 | [Finance Demo 01](Finance/Demo-01-Management-Letter-Commentary.md) / [HR Demo 01](HR/Demo-01-Talent-Acquisition-JD-and-Interview-Guide.md), [HR Demo 02](HR/Demo-02-HR-Leadership-Deck-and-Communications.md) |
| 2:10-2:20 | Break | 10 | - |
| 2:20-3:05 | 4. Analyse data with Analyst agent and Excel | 45 | [Finance Demo 02](Finance/Demo-02-Statewise-Trial-Balance-GST.md), [Finance Demo 03](Finance/Demo-03-IDS-Scenario-Modelling.md) / [HR Demo 03](HR/Demo-03-Attrition-and-Workforce-Insights.md), [HR Demo 04](HR/Demo-04-Compensation-and-Survey-Analysis.md) |
| 3:05-3:50 | 5. Automation with Cowork | 45 | [Finance Demo 04](Finance/Demo-04-Invoice-Retrieval-by-MIRO.md), [Finance Demo 05](Finance/Demo-05-Management-Letter-Cowork-Skill.md) / [HR Demo 05](HR/Demo-05-HR-Ops-Cowork-Automation.md) |
| 3:50-4:00 | Wrap-up, homework, commitments | 10 | [Homework-Labs/README.md](Homework-Labs/README.md) |

Each 45-minute module follows the same rhythm: **joint demo (about 10-12 min) → follow-along exercise, Finance and HR in parallel (about 25-28 min) → joint debrief (about 5 min).**

---

## Start here: the two end-to-end demos

The live session is built around one Finance and one HR demo, each run start to finish across Modules 3, 4 and 5 (**draft it → prove it → automate it**):

| Function | End-to-end demo | What you build |
|---|---|---|
| Finance | [Monthly Management Letter](Finance/E2E-Demo-Monthly-Management-Letter.md) | Word letter, deck and email → Excel and Analyst variance proof → Cowork skill on a monthly schedule |
| HR | [Quarterly People Review](HR/E2E-Demo-Quarterly-People-Review.md) | People-insights note, deck and email → Excel and Analyst attrition drivers → Cowork skill plus weekly hiring update |

All other demos are extras for fast finishers and for practice after the session.

## How to use this repository

1. **Start with the Common folder** - Modules 1 and 2 apply to everyone.
2. **Go to your function's folder** - [Finance](Finance/README.md) or [HR](HR/README.md). Each folder has a README index, a `Sample-Data.md` file and numbered demos.
3. **Follow a demo step by step.** Every demo has the same layout: header block, "Before you start", numbered steps with the exact prompt in a grey box, "✅ What you should see", troubleshooting, a "Verify before you trust it" checklist and a time-saver insight.
4. **Copy prompts exactly the first time**, then adapt them to your own work.
5. **Do the homework labs** in the two weeks after the session - see [Homework-Labs](Homework-Labs/README.md).

💡 Copy prompts from the grey boxes using the copy icon that GitHub shows at the top-right of each code block.

### Important: save sample tables to OneDrive as Excel first

Sample data is provided as Markdown tables so it can be read on GitHub. Before you use it:

1. Copy the table from `Sample-Data.md` and paste into cell A1 of a blank Excel workbook.
2. Select the data and choose **Insert > Table**.
3. **Save the workbook to your OneDrive** with the file name given in the Sample-Data file.

Copilot in Excel works on data in a table in a workbook saved to OneDrive or SharePoint. Cowork works with files in OneDrive, SharePoint and Teams - it does not access files on your local computer.

---

## Folder map

| Folder / file | What it contains |
|---|---|
| [README.md](README.md) | This page |
| [SESSION-PLAN.md](SESSION-PLAN.md) · [SLIDE-MAP.md](SLIDE-MAP.md) | Trainer run-of-show, minute by minute, with readiness checklist |
| **Common** | |
| [Common/01-Introduction-to-Copilot.md](Common/01-Introduction-to-Copilot.md) | Module 1: what Copilot is, grounding and permissions, prompt formula, responsible use |
| [Common/02-What-to-Use-When.md](Common/02-What-to-Use-When.md) | Module 2: decision grid, rule of thumb, quick quiz |
| [Common/Prompt-Library.md](Common/Prompt-Library.md) | Ready-to-use HR, Finance and Cowork delegation prompts |
| **Finance** | |
| [Finance/README.md](Finance/README.md) | Index of Finance demos and use-case mapping |
| [Finance/Sample-Data.md](Finance/Sample-Data.md) | Fictitious purchase register, GST summary, IDS inputs, MIRO list, management letter data, IBP plan |
| [Finance/Demo-01-Management-Letter-Commentary.md](Finance/Demo-01-Management-Letter-Commentary.md) | Module 3: Researcher → Word → PowerPoint → Outlook |
| [Finance/Demo-02-Statewise-Trial-Balance-GST.md](Finance/Demo-02-Statewise-Trial-Balance-GST.md) | Module 4: state-wise TB and GST reconciliation in Excel |
| [Finance/Demo-03-IDS-Scenario-Modelling.md](Finance/Demo-03-IDS-Scenario-Modelling.md) | Module 4: IDS computation scenarios with the Analyst agent |
| [Finance/Demo-04-Invoice-Retrieval-by-MIRO.md](Finance/Demo-04-Invoice-Retrieval-by-MIRO.md) | Module 5: Cowork finds invoices by MIRO number |
| [Finance/Demo-05-Management-Letter-Cowork-Skill.md](Finance/Demo-05-Management-Letter-Cowork-Skill.md) | Module 5: management letter as a Cowork skill + schedule |
| [Finance/Demo-06-IBP-RR-Excel-to-PowerPoint.md](Finance/Demo-06-IBP-RR-Excel-to-PowerPoint.md) | Module 4 stretch / Module 5: IBP output to financial format and deck |
| **HR** | |
| [HR/README.md](HR/README.md) | Index of HR demos and HR-area mapping |
| [HR/Sample-Data.md](HR/Sample-Data.md) | Fictitious, anonymised headcount, compensation, survey, training, requisitions and policy data |
| [HR/Demo-01-Talent-Acquisition-JD-and-Interview-Guide.md](HR/Demo-01-Talent-Acquisition-JD-and-Interview-Guide.md) | Module 3: JD, interview guide, candidate emails |
| [HR/Demo-02-HR-Leadership-Deck-and-Communications.md](HR/Demo-02-HR-Leadership-Deck-and-Communications.md) | Module 3: HR budget commentary, executive deck, performance-cycle comms |
| [HR/Demo-03-Attrition-and-Workforce-Insights.md](HR/Demo-03-Attrition-and-Workforce-Insights.md) | Module 4: attrition trends with Excel and Analyst |
| [HR/Demo-04-Compensation-and-Survey-Analysis.md](HR/Demo-04-Compensation-and-Survey-Analysis.md) | Module 4: compa-ratio, survey themes, benefits explainer |
| [HR/Demo-05-HR-Ops-Cowork-Automation.md](HR/Demo-05-HR-Ops-Cowork-Automation.md) | Module 5: scheduled tasks and skills for HR Operations and TA |
| **Homework-Labs** | |
| [Homework-Labs/README.md](Homework-Labs/README.md) | How homework works, schedule, checklist |
| [Lab 01](Homework-Labs/Lab-01-Prompt-Foundations.md) | Prompt foundations (both functions) |
| [Lab 02](Homework-Labs/Lab-02-Finance-Researcher-to-Word-Pack.md) | Finance: Researcher to Word pack |
| [Lab 03](Homework-Labs/Lab-03-Finance-Excel-and-Analyst-Deep-Dive.md) | Finance: Excel and Analyst deep dive (F1 + F2) |
| [Lab 04](Homework-Labs/Lab-04-Finance-Cowork-Management-Letter-Automation.md) | Finance: Cowork management letter automation |
| [Lab 05](Homework-Labs/Lab-05-HR-Recruitment-to-Onboarding-Pack.md) | HR: recruitment to onboarding pack |
| [Lab 06](Homework-Labs/Lab-06-HR-People-Analytics.md) | HR: people analytics |
| [Lab 07](Homework-Labs/Lab-07-HR-Cowork-Skills-and-Schedules.md) | HR: Cowork skills and schedules |
| [Lab 08](Homework-Labs/Lab-08-Capstone-Bring-Your-Own-Use-Case.md) | Capstone: bring your own use case |

---

## Prerequisites

- **Microsoft 365 Copilot licence** assigned to your account, with access to the **Researcher** and **Analyst** agents and **Copilot Cowork** (check with your IT / Microsoft 365 admin if you don't see them).
- **Signed in to Microsoft 365** in a browser (Edge or Chrome recommended) with your work account.
- **OneDrive** available and working - you will save sample workbooks and documents there.
- Word, Excel, PowerPoint and Outlook (web or desktop) with the Copilot button visible.
- Optional: access to a SharePoint site or Teams channel where you can create a test folder.

---

## Data safety - please read

- **Cowork and Copilot see only what you can access.** They work under your own Microsoft Entra ID identity and permissions. They don't give you access to anything you couldn't already open.
- **Use fictitious or anonymised data while learning.** Don't paste real salary records, employee personal data, bank details or unpublished financial results into practice prompts.
- **Finance:** every tax, GST or statutory output prepared with Copilot needs **human review and sign-off** by the responsible person (and your tax advisor where relevant).
- **HR:** never use Copilot to judge, rank or score individual employees. Use it for drafting, summarising and **aggregate** trends.
- **Approvals:** Cowork asks for approval before sensitive actions (sending email, posting in Teams, changing meetings, sharing or deleting files). Read what it's about to do before you choose **Approve**.
- **Copilot Credits:** Cowork usage is consumption-based. Type `/cost` in a Cowork conversation to see credits used.

---

## After the session

1. Choose at least **three homework labs** (Lab 01 plus two from your function) and complete them within two weeks.
2. Note the **time saved** on each - AI Ambassadors will share these with the group.
3. Design one real use case with the [Capstone template](Homework-Labs/Lab-08-Capstone-Bring-Your-Own-Use-Case.md).

*Microsoft 365 Copilot features and menus change regularly. If a button or menu looks different from these instructions, look for the closest equivalent or ask Copilot "where do I find...".*

## Ready-made Excel, Word and PowerPoint files

Each function folder has a `Sample-Files` subfolder with the sample data as real Office files. Upload it to your OneDrive before starting, so Copilot can work on the files:

- [Finance/Sample-Files](Finance/Sample-Files/): 6 workbooks, 6 sample invoices in two folders, a management letter template and an IBP RR starter deck
- [HR/Sample-Files](HR/Sample-Files/): 5 workbooks and a sample leave policy
