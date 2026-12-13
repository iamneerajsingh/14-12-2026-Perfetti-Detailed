# HR Sample Data (Fictitious and Anonymised)

> ⚠️ **All data in this file is fictitious and anonymised, for training only.** There are no names - only codes such as `E1001` or `S01`. Departments, locations and amounts are illustrative and are not real company figures.
>
> ⚠️ **Responsible use:** use these tables only to look at **aggregate trends** (by department, location, tenure band, grade). Never use Copilot to judge, rank or score individual employees. In real work, always use anonymised or aggregated data unless you have a clear business need and the right permissions.

> 💡 **Shortcut:** every table below is also available as a ready-made Excel or Word file in [Sample-Files](Sample-Files/). See [HR/README.md](README.md#ready-made-sample-files).

## How to use these tables

1. Copy a whole table from this page (header row to last row).
2. In **Excel for the web**, click cell **A1** of a blank workbook and paste.
3. Click inside the data and choose **Insert > Table** (tick "My table has headers").
4. **Save to OneDrive** using the suggested file name. Copilot in Excel needs a saved OneDrive/SharePoint workbook with data in a table.

For text sections (comments, policy), you can also upload the file or paste the text directly into Copilot Chat or the Analyst agent.

---

## (a) Headcount and Attrition (Apr-Nov 2026)

**Save as:** `HR-Headcount-Attrition.xlsx` (table name: `Headcount`)

"Last rating band" is included **only** to look at aggregate patterns (for example, "are we losing more B-rated people?"). Do not use it to discuss any individual.

| Emp ID | Department | Location | Grade | Tenure (yrs) | Exit Date | Exit Reason | Last Rating Band |
|---|---|---|---|---|---|---|---|
| E1001 | Sales | Delhi NCR | G3 | 4.5 |  |  | B |
| E1002 | Sales | Mumbai | G2 | 1.2 | 15-07-2026 | Better pay elsewhere | B |
| E1003 | Sales | Chennai | G2 | 0.8 | 30-09-2026 | Better pay elsewhere | C |
| E1004 | Sales | Delhi NCR | G4 | 7.0 |  |  | A |
| E1005 | Sales | Mumbai | G1 | 1.5 | 31-10-2026 | Career growth | B |
| E1006 | Sales | Chennai | G3 | 3.2 |  |  | B |
| E1007 | Supply Chain | Uttarakhand Plant | G2 | 2.4 |  |  | B |
| E1008 | Supply Chain | Delhi NCR | G3 | 5.1 |  |  | A |
| E1009 | Supply Chain | Uttarakhand Plant | G1 | 0.9 | 31-08-2026 | Relocation | C |
| E1010 | Manufacturing | Uttarakhand Plant | G1 | 3.6 |  |  | B |
| E1011 | Manufacturing | Uttarakhand Plant | G2 | 6.2 |  |  | A |
| E1012 | Manufacturing | Uttarakhand Plant | G1 | 1.1 | 20-11-2026 | Shift timings / work-life balance | B |
| E1013 | Manufacturing | Uttarakhand Plant | G3 | 8.4 |  |  | B |
| E1014 | Manufacturing | Uttarakhand Plant | G2 | 2.9 |  |  | B |
| E1015 | Finance | Delhi NCR | G3 | 3.8 |  |  | A |
| E1016 | Finance | Delhi NCR | G2 | 1.9 |  |  | B |
| E1017 | Finance | Delhi NCR | G4 | 9.5 |  |  | B |
| E1018 | HR | Delhi NCR | G3 | 4.1 |  |  | B |
| E1019 | HR | Delhi NCR | G2 | 1.4 | 31-07-2026 | Career growth | B |
| E1020 | Marketing | Delhi NCR | G4 | 2.7 |  |  | A |
| E1021 | Marketing | Mumbai | G3 | 1.0 | 15-10-2026 | Better pay elsewhere | B |
| E1022 | Marketing | Delhi NCR | G5 | 6.8 |  |  | A |
| E1023 | Supply Chain | Chennai | G2 | 3.0 |  |  | B |
| E1024 | Sales | Delhi NCR | G2 | 2.2 |  |  | B |
| E1025 | Manufacturing | Uttarakhand Plant | G1 | 4.7 |  |  | C |

<details>
<summary>Trainer answer key: attrition</summary>

Simplified attrition % = exits / employees listed (training simplification; real attrition uses average headcount for the period).

| Department | Employees Listed | Exits | Attrition % |
|---|---|---|---|
| Finance | 3 | 0 | 0.0 |
| HR | 2 | 1 | 50.0 |
| Manufacturing | 6 | 1 | 16.7 |
| Marketing | 3 | 1 | 33.3 |
| Sales | 7 | 3 | 42.9 |
| Supply Chain | 4 | 1 | 25.0 |
| **Total** | 25 | 7 | 28.0 |

| Tenure Band | Employees | Exits | Attrition % |
|---|---|---|---|
| Under 2 yrs | 8 | 7 | 87.5 |
| 2-5 yrs | 11 | 0 | 0.0 |
| Over 5 yrs | 6 | 0 | 0.0 |

| Exit Reason | Count |
|---|---|
| Better pay elsewhere | 3 |
| Career growth | 2 |
| Relocation | 1 |
| Shift timings / work-life balance | 1 |

Key insights to expect: Sales has the highest exits; most exits are in the under-2-years tenure band; "Better pay elsewhere" is the top reason - links to the compensation analysis in section (b) and survey comments in section (c).

</details>

---

## (b) Salary Bands and Anonymised Salaries

**Save as:** `HR-Compensation.xlsx` (tables: `Bands` and `Salaries`)

### Salary bands by grade (₹ lakh per annum, illustrative)

| Grade | Min | Mid | Max |
|---|---|---|---|
| G1 | 3.0 | 4.0 | 5.0 |
| G2 | 5.0 | 6.5 | 8.0 |
| G3 | 8.0 | 10.5 | 13.0 |
| G4 | 13.0 | 16.5 | 20.0 |
| G5 | 20.0 | 26.0 | 32.0 |

### Anonymised salaries (₹ lakh per annum)

| Record ID | Grade | Annual CTC |
|---|---|---|
| S01 | G1 | 3.4 |
| S02 | G1 | 4.2 |
| S03 | G1 | 5.3 |
| S04 | G2 | 5.2 |
| S05 | G2 | 6.6 |
| S06 | G2 | 7.4 |
| S07 | G2 | 5.6 |
| S08 | G3 | 8.6 |
| S09 | G3 | 10.9 |
| S10 | G3 | 12.4 |
| S11 | G3 | 9.1 |
| S12 | G4 | 14.2 |
| S13 | G4 | 17.8 |
| S14 | G4 | 21.0 |
| S15 | G5 | 25.5 |

<details>
<summary>Trainer answer key: compa-ratio</summary>

Compa-ratio = Annual CTC / Band Mid. "Review" flag = compa-ratio below 0.85 or above 1.15, or outside band.

| Record ID | Grade | Annual CTC | Band Mid | Compa-ratio | Position in Band | Flag |
|---|---|---|---|---|---|---|
| S01 | G1 | 3.4 | 4.0 | 0.85 | Within band |  |
| S02 | G1 | 4.2 | 4.0 | 1.05 | Within band |  |
| S03 | G1 | 5.3 | 4.0 | 1.32 | Above max | Review |
| S04 | G2 | 5.2 | 6.5 | 0.80 | Within band | Review |
| S05 | G2 | 6.6 | 6.5 | 1.02 | Within band |  |
| S06 | G2 | 7.4 | 6.5 | 1.14 | Within band |  |
| S07 | G2 | 5.6 | 6.5 | 0.86 | Within band |  |
| S08 | G3 | 8.6 | 10.5 | 0.82 | Within band | Review |
| S09 | G3 | 10.9 | 10.5 | 1.04 | Within band |  |
| S10 | G3 | 12.4 | 10.5 | 1.18 | Within band | Review |
| S11 | G3 | 9.1 | 10.5 | 0.87 | Within band |  |
| S12 | G4 | 14.2 | 16.5 | 0.86 | Within band |  |
| S13 | G4 | 17.8 | 16.5 | 1.08 | Within band |  |
| S14 | G4 | 21.0 | 16.5 | 1.27 | Above max | Review |
| S15 | G5 | 25.5 | 26.0 | 0.98 | Within band |  |

Average compa-ratio by grade:

| Grade | Records | Average Compa-ratio |
|---|---|---|
| G1 | 3 | 1.07 |
| G2 | 4 | 0.95 |
| G3 | 4 | 0.98 |
| G4 | 3 | 1.07 |
| G5 | 1 | 0.98 |

</details>

---

## (c) Engagement Survey Comments

**Save as:** `HR-Engagement-Survey.xlsx` (table name: `Survey`) - or paste into Analyst / Copilot Chat

Score scale: 1 (very dissatisfied) to 5 (very satisfied).

| Comment ID | Department | Location | Score | Comment |
|---|---|---|---|---|
| C01 | Sales | Delhi NCR | 4 | My manager gives clear targets and supports me in the field. |
| C02 | Sales | Mumbai | 2 | Incentive payouts are delayed and the scheme is hard to understand. |
| C03 | Sales | Chennai | 2 | Travel allowance has not been revised in a long time; peers in other companies get more. |
| C04 | Manufacturing | Uttarakhand Plant | 3 | Safety training is good but the night shift rotation is tiring. |
| C05 | Manufacturing | Uttarakhand Plant | 2 | Shift timings make it hard to manage family commitments. |
| C06 | Manufacturing | Uttarakhand Plant | 4 | Team spirit on the line is excellent and supervisors are approachable. |
| C07 | Supply Chain | Delhi NCR | 3 | Too many manual reports every week; we need better tools. |
| C08 | Supply Chain | Chennai | 4 | Good learning opportunities, especially cross-functional projects. |
| C09 | Finance | Delhi NCR | 3 | Month-end closing hours are long; automation would help a lot. |
| C10 | Finance | Delhi NCR | 5 | I feel recognised for my work and my manager shares feedback regularly. |
| C11 | HR | Delhi NCR | 4 | Leadership is open to new ideas, but career paths are not always clear. |
| C12 | Marketing | Delhi NCR | 5 | Exciting brand projects and a lot of ownership. |
| C13 | Marketing | Mumbai | 2 | I don't see a clear growth path for my role in the next two years. |
| C14 | Sales | Delhi NCR | 3 | Recognition happens but mostly for top performers only. |
| C15 | Supply Chain | Uttarakhand Plant | 3 | Canteen and transport facilities could improve. |

<details>
<summary>Trainer answer key: likely themes</summary>

| Theme | Comment IDs | Sentiment |
|---|---|---|
| Pay, incentives and allowances | C02, C03 | Negative |
| Shift timings / work-life balance | C04, C05, C09 | Negative / mixed |
| Career growth and paths | C08, C11, C13 | Mixed |
| Manager support and recognition | C01, C10, C14 | Mostly positive (C14 mixed) |
| Tools and manual work | C07, C09 | Negative - automation opportunity |
| Team culture and ownership | C06, C12 | Positive |
| Facilities | C15 | Neutral |

Average score: 3.27

</details>

---

## (d) Training Feedback

**Save as:** `HR-Training-Feedback.xlsx` (table name: `TrainingFeedback`)

Ratings out of 5.

| Program ID | Program | Month | Participants | Overall Rating | Trainer Rating | Content Relevance | Sample Comment |
|---|---|---|---|---|---|---|---|
| TR01 | Excel for Finance - Advanced | Sep-2026 | 18 | 4.4 | 4.6 | 4.5 | Very practical; want more on PivotTables. |
| TR02 | Safe Manufacturing Practices | Sep-2026 | 42 | 4.1 | 4.3 | 3.9 | Useful, but session was too long. |
| TR03 | Key Account Management | Oct-2026 | 22 | 3.6 | 3.4 | 4.0 | Examples were not relevant to modern trade. |
| TR04 | First-Time Managers | Oct-2026 | 15 | 4.7 | 4.8 | 4.7 | Best training this year; please add follow-up coaching. |
| TR05 | POSH Awareness | Oct-2026 | 60 | 4.2 | 4.4 | 4.1 | Clear and important; quiz was helpful. |
| TR06 | Demand Planning Basics | Oct-2026 | 12 | 3.8 | 4.0 | 3.5 | Trainer rushed through the forecasting part. |
| TR07 | Business Communication | Nov-2026 | 25 | 4.0 | 3.9 | 4.2 | Good, but more role-plays needed. |
| TR08 | Food Safety and Hygiene | Nov-2026 | 48 | 4.5 | 4.6 | 4.4 | Practical demonstrations worked well. |
| TR09 | Microsoft 365 Productivity | Nov-2026 | 30 | 3.9 | 4.2 | 3.7 | Content good; hands-on time was short. |
| TR10 | Negotiation Skills | Nov-2026 | 16 | 3.5 | 3.6 | 3.3 | Too theoretical; needs real sales scenarios. |

<details>
<summary>Trainer answer key</summary>

- Highest overall: TR04 First-Time Managers (4.7). Lowest: TR10 Negotiation Skills (3.5) and TR03 Key Account Management (3.6).
- Common improvement theme: more practical / hands-on / real-scenario content (TR03, TR07, TR09, TR10).
- Participant-weighted average overall rating: 4.12

</details>

---

## (e) Open Requisitions (as on 14-12-2026)

**Save as:** `HR-Open-Requisitions.xlsx` (table name: `Requisitions`)

| Req ID | Role | Department | Location | Opened On | Stage | Candidates in Pipeline | Target Close Date | Days Open |
|---|---|---|---|---|---|---|---|---|
| REQ-2601 | Area Sales Manager | Sales | Chennai | 15-09-2026 | Interview Round 2 | 6 | 31-12-2026 | 90 |
| REQ-2602 | Production Supervisor | Manufacturing | Uttarakhand Plant | 01-10-2026 | Offer Made | 2 | 15-12-2026 | 74 |
| REQ-2603 | Management Accountant | Finance | Delhi NCR | 20-10-2026 | Shortlisting | 14 | 31-01-2027 | 55 |
| REQ-2604 | Brand Executive | Marketing | Mumbai | 05-08-2026 | On Hold | 0 | 30-11-2026 | 131 |
| REQ-2605 | Demand Planner | Supply Chain | Delhi NCR | 10-11-2026 | Sourcing | 9 | 28-02-2027 | 34 |
| REQ-2606 | HR Business Partner | HR | Delhi NCR | 25-09-2026 | Interview Round 1 | 5 | 15-01-2027 | 80 |

<details>
<summary>Trainer answer key</summary>

- Overdue vs target close date: REQ-2602 (target 15-12-2026 is tomorrow - at risk) and REQ-2604 (On Hold, target already passed).
- Oldest open requisition: REQ-2604 (131 days).
- Average days open: 77.3

</details>

---

## (f) Sample Leave Policy (Fictitious)

**Save as:** a Word document `Sample-Leave-Policy.docx` in OneDrive (copy the text below into Word).

> **Sample Leave Policy - fictitious, for training only**
>
> **1. Purpose.** This policy explains the types of leave available to permanent employees and how to apply for them.
>
> **2. Earned leave.** Employees accrue 18 days of earned leave per calendar year, credited at 1.5 days per month. Up to 30 days can be carried forward to the next year. Earned leave must be applied for at least 7 days in advance through the HR portal, except in emergencies.
>
> **3. Casual leave.** Employees receive 8 days of casual leave per year. Casual leave cannot be carried forward and cannot be combined with earned leave for more than 5 consecutive days.
>
> **4. Sick leave.** Employees receive 10 days of sick leave per year. A medical certificate is required for sick leave longer than 2 consecutive days.
>
> **5. Parental leave.** Maternity and paternity leave are provided as per applicable law and the separate parental leave guideline.
>
> **6. Leave during notice period.** Earned leave cannot be used to shorten the notice period unless approved by the department head and HR.
>
> **7. Leave encashment.** Unused earned leave above the carry-forward limit is encashed at the end of the year based on basic salary.
>
> **8. Approvals.** All leave requires approval from the reporting manager. Queries can be raised with HR Operations through the HR helpdesk mailbox.
