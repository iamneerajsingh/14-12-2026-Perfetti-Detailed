# Lab 06 - HR: People Analytics

[← Homework index](README.md)

| | |
|---|---|
| **Function** | HR (HR Business Partnering, Compensation & Benefits, Employee Engagement, L&D, HR Leadership) |
| **Estimated time** | 75 minutes (Part 1: 40 min, Part 2: 35 min) |
| **Tools** | Copilot in Excel, Analyst agent, Copilot in Word, Copilot in PowerPoint |
| **HR areas** | HR Business Partnering, Compensation & Benefits, Employee Engagement, Learning & Development, HR Leadership |

---

## Objectives

- Build a joined-up people insights pack: attrition, compensation, engagement and training
- Connect findings across datasets (for example, pay → attrition → survey comments)
- Present insights to leadership with clear caveats
- Practise **responsible people analytics**: aggregate only, anonymised, hypothesis-driven

## Prerequisites

- Completed [HR Demo 03](../HR/Demo-03-Attrition-and-Workforce-Insights.md) and [HR Demo 04](../HR/Demo-04-Compensation-and-Survey-Analysis.md)
- All HR sample workbooks saved in OneDrive ([HR Sample-Data](../HR/Sample-Data.md))

## Scenario

The HR head has a quarterly leadership review in two weeks. She wants one integrated story: *Why are we losing early-tenure people, what does pay and engagement data say, and what should we do?*

## Responsible-use rules

- Aggregate by department, location, grade or tenure band. **No individual-level conclusions.**
- Treat small groups carefully - with fewer than 5 people, don't report a percentage.
- Present drivers as **hypotheses** to validate, not facts.

---

## Part 1 - Analysis (40 min)

### Task 1.1 - Attrition baseline (10 min)

Repeat HR Demo 03 Steps 1-4. Then add:

```text
Add a PivotTable of attrition by Location and Grade. Hide or mark any group with fewer than 5 employees as "small group - interpret with care".
```

### Task 1.2 - Compensation structure (10 min)

Repeat HR Demo 04 Steps 1-3. Then:

```text
Summarise, by grade, the share of records below 0.90 compa-ratio. Which grades may be most exposed to "better pay elsewhere" exits? Frame as a hypothesis.
```

### Task 1.3 - Engagement themes (10 min)

In Analyst, attach both the survey and headcount files:

```text
Compare survey themes by department with attrition by department (aggregate only). Where do negative themes and higher attrition appear in the same department? Present a table and a chart, and list what further data would confirm or reject each link.
```

### Task 1.4 - Training effectiveness (10 min)

```text
Using HR-Training-Feedback.xlsx, calculate participant-weighted average ratings, identify the 3 weakest programmes, and suggest how each could address the engagement themes found earlier (e.g., career growth, manager capability).
```

---

## Part 2 - Insight pack (35 min)

### Task 2.1 - Insight note (15 min)

Create `People-Insights-Q3.docx` and ask Copilot:

```text
Write a 2-page people insights note for the HR leadership review using my analysis results (pasted below). Sections: Headlines (5 bullets), Attrition, Pay structure, Engagement, Learning, Hypotheses to validate, Recommended actions (owner as role, timeline), Caveats (sample size, aggregate data only). [paste key tables]
```

### Task 2.2 - Leadership deck (10 min)

Create a 6-slide deck from the note: headlines, attrition, pay, engagement, actions, decisions needed.

### Task 2.3 - Workforce planning view (10 min)

In Analyst:

```text
If early-tenure attrition stays at the current rate, how many replacement hires might Sales and Manufacturing need in the next 6 months, and what recruitment cost would that imply at ₹1.5 lakh per hire (illustrative)? State assumptions and limits.
```

---

## Challenge / extension

1. **Benefits communication:** write an employee-friendly benefits and pay-structure explainer based on the findings (no individual data).
2. **Engagement campaign:** build a 6-week campaign targeted at the top two negative themes, with measures for the next pulse survey.
3. **Real data (safely):** with permission, repeat Part 1 on an anonymised, aggregated export from your HRMS stored in your own OneDrive. Remove names and personal identifiers first.

## Success criteria

- [ ] Attrition, compensation, engagement and training analyses completed
- [ ] Cross-dataset links presented as hypotheses with validation steps
- [ ] Small-group caveats applied
- [ ] Insight note and 6-slide deck produced
- [ ] No individual identified, ranked or scored anywhere

## Reflection questions

1. Which insight surprised you most, and how confident are you in it?
2. What additional data would turn your hypotheses into evidence?
3. How would you explain to a business leader why we don't use Copilot to score individuals?
