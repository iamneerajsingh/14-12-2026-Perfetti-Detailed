# Prompt Library

Ready-to-use prompts for HR, Finance and Cowork delegation. Copy, then replace the text in `[square brackets]`.

[← Back to README](../README.md)

> ⚠️ Practise with fictitious or anonymised data. Every output is a draft - verify before you use it.

**Contents**
- [HR prompts (8 areas)](#hr-prompts)
- [Finance prompts (F1-F5)](#finance-prompts)
- [Cowork delegation prompts](#cowork-delegation-prompts)
- [Prompt boosters](#prompt-boosters)

---

## HR prompts

### 1. Talent Acquisition - JD and interview guide (Copilot in Word)

```text
Create a job description and a structured interview guide for a [role] in [department], based in [location], for an FMCG confectionery company.
JD: role purpose, 6-8 responsibilities, measurable KPIs, qualifications, competencies, what we offer. Under 450 words, inclusive language, no salary.
Interview guide: 8 competency-based questions (STAR format) mapped to the competencies, with what a strong answer looks like and a 1-4 rating scale per question.
```

### 2. HR Business Partnering - attrition insights (Copilot in Excel or Analyst)

```text
Using the Headcount table, calculate attrition % by department, location and tenure band (exits / employees listed). Show the top 3 exit reasons. Create a chart of attrition by tenure band and write 4 insights for the HR Business Partner. Look only at aggregate patterns - do not comment on individual employees.
```

### 3. Compensation & Benefits - compa-ratio and policy summary

```text
Add a column Compa-ratio = Annual CTC / Band Mid (match grade to the Bands table). Add a column "Position in Band" (Below min / Within band / Above max). Highlight compa-ratio below 0.85 or above 1.15. Then summarise, by grade, average compa-ratio and the number of records needing review. Do not identify or rank individuals.
```

### 4. Learning & Development - training calendar and assessment (Copilot Chat / Word)

```text
Create a Q1 2027 learning calendar (January-March) for sales, supply chain and manufacturing teams in an FMCG company: 8 programmes with month, audience, format (classroom / virtual / on-the-job), duration and objective. Then create a 10-question multiple-choice assessment for the "Demand Planning Basics" programme with an answer key.
```

### 5. Employee Engagement - survey analysis and recognition message

```text
Analyse the attached engagement survey comments. Group them into 5-7 themes, show the number of comments and average score per theme, and give 2 representative (anonymised) quotes for each. Then draft a short, warm recognition message from the HR head to the manufacturing team at the plant for their safety record and team spirit.
```

### 6. HR Operations - policy FAQ and employee letter (Copilot in Word)

```text
Using /Sample-Leave-Policy, create an employee FAQ with 12 questions and answers in simple English. Quote the policy section number for each answer. Add a final line: "For anything not covered here, contact HR Operations." Do not add rules that aren't in the policy.
```

### 7. Performance Management - goal-setting template and cycle communication

```text
Create a goal-setting template for FY 2027-28 for managers and team members: 4-6 SMART goals across Business results, Customer/Process, People, and Learning, with weightage, measures and mid-year check-in notes. Then draft an email from HR announcing the goal-setting window from [start date] to [end date], with 3 steps, key dates and where to get help.
```

### 8. HR Leadership - executive presentation and budget commentary

```text
Using /HR-Budget-Note, create a 6-slide executive presentation for the leadership team: 1) Headlines, 2) Workforce snapshot, 3) Attrition and hiring, 4) HR budget vs actual with commentary, 5) Key risks, 6) Asks/decisions needed. One key message per slide title, maximum 4 bullets per slide, speaker notes for each slide.
```

---

## Finance prompts

### F1 - State-wise trial balance for GST audit (Copilot in Excel)

```text
In the PurchaseRegister table: 1) add a column "State Clean" that standardises Place of Supply/State (Delhi, NCT of Delhi and DL = Delhi; TN = Tamil Nadu; fix spelling of Maharashtra); 2) highlight duplicate rows with the same MIRO Doc No; 3) highlight rows with a blank Vendor GSTIN; 4) highlight rows where the first two digits of the Vendor GSTIN match the state code of State Clean but IGST is charged. Then create a PivotTable: rows State Clean and GL Account, values sum of Taxable Value, CGST, SGST, IGST.
```

### F2 - Scenario-based IDS computation (Analyst agent)

```text
I've uploaded IDS-Scenario-Inputs.xlsx with base inputs by quarter (₹ lakh) and scenario assumptions. Compute the illustrative amount per quarter = Sales - Purchases - RMPM cost - Other operating costs + stock transfer pricing adjustment + Capex refund. Build Base and scenarios S1-S5 exactly as defined, respecting the "applies from" quarter for each. Show a comparison table (quarters + total + change vs Base), a clustered bar chart of totals, and an RMPM sensitivity from -4% to +8%. Show your workings and list any assumptions you made.
```

### F3 - Invoice extraction by MIRO number (Cowork)

```text
Using the MIRO numbers in /MIRO-Request-List.xlsx, find the matching purchase invoices in my OneDrive folders Copilot-Training/Invoices-Location-A and Invoices-Location-B. For each one found, extract MIRO Doc No, Vendor, Vendor GSTIN, Invoice No, Invoice Date, Taxable Value, GST and Total into a new Excel workbook "MIRO-Invoice-Register" with a link to the source file. Add a second sheet "Exceptions" listing MIRO numbers not found and any amount that differs from the request list. Don't move, rename or delete any file.
```

### F4 - Monthly management letter (Word + Cowork skill)

```text
Using the PL, KPI and FamilySales tables in /MgmtLetter-Data-Nov26.xlsx, draft the November 2026 management letter for the Business Unit: 1) Executive summary (5 bullets), 2) P&L Actual vs Budget vs LY table in ₹ lakh with variance and %, 3) Commentary on Net Sales, Gross Margin, A&P, EBITDA, 4) Product family performance, 5) Working capital, 6) Actions and open questions. Mark any explanation not supported by the data as "[reason to be confirmed]".
```

### F5 - IBP RR financial view (Copilot in Excel → PowerPoint)

```text
In the IBP table, add columns: Revenue (₹ lakh) = Supply Plan Volume (t) x Net Price (₹/kg) / 100; Std Cost (₹ lakh) = Supply Plan Volume x Standard Cost / 100; Gross Margin (₹ lakh); GM %; Fill Rate % = Supply / Demand; Revenue at Risk (₹ lakh) = (Demand - Supply) x Net Price / 100. Then create a PivotTable by Product Family and Month with the sums, and a chart of Revenue and Gross Margin by Product Family.
```

---

## Cowork delegation prompts

### C1 - Weekly HR helpdesk tracker (scheduled)

```text
Every Monday at 9 AM: review emails received in the last 7 days in my inbox from employees with subjects containing "leave", "letter", "payroll" or "policy". Create a tracker in Excel in OneDrive/Copilot-Training/HR-Ops with columns: Date received, Sender, Topic, Ask, Status (Replied / Awaiting reply), Days waiting. Then send me (only me) a summary of items waiting more than 3 days. Ask for approval before sending any email.
```

### C2 - Weekly TA hiring status

```text
Every Friday at 4 PM: read /HR-Open-Requisitions.xlsx and any emails this week about the requisition IDs in it. Produce a one-page Word status report: requisitions by stage, days open, at-risk roles (past or within 7 days of target close date), and next steps. Save it in OneDrive/Copilot-Training/TA-Status with the date in the file name. Don't send it to anyone - I'll review first.
```

### C3 - Invoice pull for IDS actualisation

```text
I need supporting invoices for the MIRO numbers in /MIRO-Request-List.xlsx. Search the folders Invoices-Location-A and Invoices-Location-B, build an Excel register of the invoices found with key fields and file links, and list exceptions (not found, amount mismatch). Show me your plan before you start. Don't share, move or delete any file.
```

### C4 - Management letter preparation (skill + schedule)

```text
Use my "Monthly Management Letter" skill to prepare this month's draft from the files in OneDrive/Copilot-Training/MgmtLetter/Input/[YYYY-MM]. Save the Word draft and the PowerPoint summary in OneDrive/Copilot-Training/MgmtLetter/Output/[YYYY-MM]. Then draft (don't send) a cover email to me with the 5 headline messages and any data gaps.
```

### C5 - Meeting preparation pack

```text
Prepare me for the IBP RR meeting on [date]. Find the latest IBP planning workbook in OneDrive/Copilot-Training/IBP, the last meeting's notes and related emails from the past 2 weeks. Produce a 1-page brief: key changes vs last month by product family, revenue at risk, open actions and 5 questions I should ask. Save as a Word document. Don't contact anyone.
```

---

## Prompt boosters

Add any of these lines to improve a prompt:

| Booster | Why |
|---|---|
| "Show your workings / list assumptions." | Makes verification easier |
| "If information is missing, write [to be confirmed] - don't guess." | Reduces invented content |
| "Use ₹ lakh with one decimal." | Consistent number format |
| "Ask me up to 3 clarifying questions before you start." | Better first result for complex tasks |
| "Show me your plan before you start." (Cowork) | Lets you correct scope early |
| "Don't send, share, move or delete anything." (Cowork) | Sets clear approval boundaries |
| "Look only at aggregate trends; do not comment on individuals." (HR) | Responsible people analytics |
