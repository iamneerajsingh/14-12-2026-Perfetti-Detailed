# Finance Track - Demos Index

For Finance team members and **AI Ambassadors for Finance**. All demos use fictitious data from [Sample-Data.md](Sample-Data.md).

[← Back to main README](../README.md) | [Prompt Library](../Common/Prompt-Library.md) | [Homework Labs](../Homework-Labs/README.md)

---


## Live end-to-end demo (start here)

**[Monthly Management Letter (F4)](E2E-Demo-Monthly-Management-Letter.md)** runs across Modules 3, 4 and 5 in the live session: draft it, prove it, automate it. The demos listed below are extras for fast finishers and homework.

## Demos

| # | Demo | Module | Time (IST) | Tools | Difficulty | Est. time |
|---|---|---|---|---|---|---|
| 01 | [Management Letter Commentary](Demo-01-Management-Letter-Commentary.md) | 3. Draft | 1:25-2:10 | Researcher, Word, PowerPoint, Outlook | Beginner | 25 min |
| 02 | [State-wise Trial Balance for GST Audit](Demo-02-Statewise-Trial-Balance-GST.md) | 4. Analyse | 2:20-3:05 | Copilot in Excel | Beginner-Intermediate | 15 min |
| 03 | [IDS Computation Scenario Modelling](Demo-03-IDS-Scenario-Modelling.md) | 4. Analyse | 2:20-3:05 | Analyst agent | Intermediate | 15 min |
| 04 | [Invoice Retrieval by MIRO Number](Demo-04-Invoice-Retrieval-by-MIRO.md) | 5. Cowork | 3:05-3:50 | Cowork | Intermediate | 15 min |
| 05 | [Management Letter as a Cowork Skill](Demo-05-Management-Letter-Cowork-Skill.md) | 5. Cowork | 3:05-3:50 | Cowork (skill + schedule) | Intermediate | 15 min |
| 06 | [IBP RR: Excel to PowerPoint](Demo-06-IBP-RR-Excel-to-PowerPoint.md) | 4 stretch / 5 | 2:20-3:50 | Copilot in Excel, PowerPoint, optional Cowork skill | Intermediate | 20 min |

**Suggested path in the live session:** Module 3 → Demo 01. Module 4 → Demo 02, then Demo 03 (Demo 06 if you finish early). Module 5 → Demo 04, then Demo 05.

---

## Use-case mapping

| Ref | Finance use case | Live demo | Homework lab |
|---|---|---|---|
| **F1** | State-wise trial balance for GST audit - prepare state-wise TB from purchase records, sanitise, reconcile to monthly GST returns | [Demo 02](Demo-02-Statewise-Trial-Balance-GST.md) | [Lab 03](../Homework-Labs/Lab-03-Finance-Excel-and-Analyst-Deep-Dive.md) |
| **F2** | Scenario-based IDS computation - sales, purchases, stock transfer pricing, RMPM cost changes, Capex refund from April 2027 | [Demo 03](Demo-03-IDS-Scenario-Modelling.md) | [Lab 03](../Homework-Labs/Lab-03-Finance-Excel-and-Analyst-Deep-Dive.md) |
| **F3** | Automated extraction of purchase invoices from SharePoint/OneDrive using SAP MIRO numbers during IDS actualisation | [Demo 04](Demo-04-Invoice-Retrieval-by-MIRO.md) | [Lab 04](../Homework-Labs/Lab-04-Finance-Cowork-Management-Letter-Automation.md) (extension) |
| **F4** | Monthly management letter for Business Unit and Corporate - update tables, graphs and comments from files in set locations | [Demo 01](Demo-01-Management-Letter-Commentary.md), [Demo 05](Demo-05-Management-Letter-Cowork-Skill.md) | [Lab 02](../Homework-Labs/Lab-02-Finance-Researcher-to-Word-Pack.md), [Lab 04](../Homework-Labs/Lab-04-Finance-Cowork-Management-Letter-Automation.md) |
| **F5** | IBP RR meeting - convert demand and supply planning outputs into financial format per product family, update PowerPoint | [Demo 06](Demo-06-IBP-RR-Excel-to-PowerPoint.md) | [Lab 03](../Homework-Labs/Lab-03-Finance-Excel-and-Analyst-Deep-Dive.md) (extension) |

---

## Files to prepare from Sample-Data.md

| Section | Save to OneDrive as | Used in |
|---|---|---|
| (a) Purchase Register | `Purchase-Register-Nov26.xlsx` | Demo 02 |
| (b) GST Return Summary | sheet `GST-Return-Summary` in the same workbook | Demo 02 |
| (c) IDS inputs + scenarios | `IDS-Scenario-Inputs.xlsx` | Demo 03 |
| (d) MIRO Request List | `MIRO-Request-List.xlsx` | Demo 04 |
| (e) Management letter data | `MgmtLetter-Data-Nov26.xlsx` | Demos 01, 05 |
| (f) IBP plan | `IBP-Plan-Q4FY27.xlsx` | Demo 06 |

Save everything in one OneDrive folder: `Copilot-Training/Finance`.

---

## Honest limits - read before you plan real automation

- **No direct SAP connection.** Copilot works from SAP exports (purchase register, MIRO list, TB) that you save to OneDrive or SharePoint.
- **Scanned image invoices** may not be readable reliably; you may need OCR or AI Builder document processing.
- **High-volume, production-grade automation** (for example, hundreds of invoices daily, or posting back into SAP) is better built with **Power Automate** or **Copilot Studio** - Cowork is ideal for delegating your own multi-step work.
- **GST and tax outputs need human review and sign-off.** Researcher findings on regulation must be confirmed with your tax advisor.

## Ready-made sample files

Prefer these over copying tables by hand. Upload the whole `Sample-Files` folder to OneDrive under `Copilot-Training/Finance/` before the session.

| File | Used in |
|---|---|
| [Purchase-Register-Nov26.xlsx](Sample-Files/Purchase-Register-Nov26.xlsx) | Demo 02, Lab 03 |
| [GST-Return-Summary-Nov26.xlsx](Sample-Files/GST-Return-Summary-Nov26.xlsx) | Demo 02, Lab 03 |
| [IDS-Scenario-Inputs.xlsx](Sample-Files/IDS-Scenario-Inputs.xlsx) | Demo 03, Lab 03 |
| [MIRO-Request-List.xlsx](Sample-Files/MIRO-Request-List.xlsx) | Demo 04 |
| [Invoices-Location-A](Sample-Files/Invoices-Location-A/) and [Invoices-Location-B](Sample-Files/Invoices-Location-B/) (6 invoices) | Demo 04 |
| [MgmtLetter-Data-Nov26.xlsx](Sample-Files/MgmtLetter-Data-Nov26.xlsx) (tables PL, KPI, FamilySales) | Demo 01, Demo 05, Lab 04 |
| [Mgmt-Letter-Template.docx](Sample-Files/Mgmt-Letter-Template.docx) | Demo 01, Demo 05, Lab 02 |
| [IBP-Plan-Q4FY27.xlsx](Sample-Files/IBP-Plan-Q4FY27.xlsx) | Demo 06 |
| [IBP-RR-Q4FY27.pptx](Sample-Files/IBP-RR-Q4FY27.pptx) (starter deck) | Demo 06 |

All files are fictitious. The MIRO request list deliberately omits the trainer-only "folder status" column; the answer key stays in [Sample-Data.md](Sample-Data.md).
