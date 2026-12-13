# Lab 05 - HR: Recruitment to Onboarding Pack

[← Homework index](README.md)

| | |
|---|---|
| **Function** | HR (Talent Acquisition, L&D, Performance Management, HR Operations) |
| **Estimated time** | 60 minutes |
| **Tools** | Copilot in Word, Copilot in Outlook, Copilot in PowerPoint, Copilot Chat |
| **HR areas** | Talent Acquisition, Learning & Development, Performance Management, HR Operations |

---

## Objectives

- Produce a complete, consistent hiring-to-onboarding pack for one role
- Build reusable templates for JDs, interview guides, candidate emails and onboarding
- Create a simple recruitment dashboard view from requisition data
- Apply inclusive-language and fairness checks

## Prerequisites

- Completed [HR Demo 01](../HR/Demo-01-Talent-Acquisition-JD-and-Interview-Guide.md)
- `HR-Open-Requisitions.xlsx` saved in OneDrive ([Sample-Data (e)](../HR/Sample-Data.md#e-open-requisitions-as-on-14-12-2026))

## Scenario

REQ-2605 **Demand Planner, Supply Chain, Delhi NCR** has just opened. The hiring manager wants everything ready by tomorrow: JD, interview guide, candidate communication, and an onboarding plan so the new joiner is productive quickly.

---

## Tasks

### Task 1 - JD and inclusive-language check (10 min)

Using Copilot in Word, create `JD-Demand-Planner.docx`:

```text
Create a job description for a Demand Planner in an FMCG confectionery company, Delhi NCR, working with sales, marketing and supply teams on monthly demand and supply planning across product families (hard candy, chewing gum, lollipops, mints, chewy candy). Sections: Role purpose, Responsibilities (7), KPIs (forecast accuracy, bias, fill rate), Qualifications, Competencies, What we offer. Under 450 words, inclusive language, no salary.
```

Then run the inclusive-language review from Demo 01 Step 2.

### Task 2 - Interview guide and scorecard (10 min)

```text
Create a structured interview guide for this role: 3 rounds (HR screen, functional with case, hiring manager). For each round: purpose, 4-5 questions, what good looks like, red flags, a 1-4 rating scale. Add a short case exercise on reconciling a demand forecast with a supply plan (fictitious data). Add a note: panel members rate independently against evidence before discussing.
```

### Task 3 - Candidate communication set (10 min)

In Outlook (drafts only), create templates for: application acknowledgement, interview invitation, reschedule request, regret, and offer-call follow-up. Use one prompt:

```text
Draft 5 short candidate email templates for the Demand Planner role: 1) application acknowledgement, 2) interview invitation (Teams, 45 minutes), 3) reschedule request, 4) regret after interview, 5) follow-up after verbal offer. Warm, professional, under 100 words each, with [placeholders] for names, dates and links.
```

Save them in a Word document `Candidate-Email-Templates.docx`.

### Task 4 - Recruitment dashboard view (10 min)

Open `HR-Open-Requisitions.xlsx` with Copilot in Excel:

```text
Add a column "Days Open" from Opened On to today, and "Risk" = "At risk" if Target Close Date is within 7 days or past, or Stage is On Hold; otherwise "On track". Create a PivotTable of requisitions by Stage and Department, and a bar chart of Days Open by Req ID. Highlight At risk rows.
```

### Task 5 - Onboarding pack (10 min)

```text
Create an onboarding pack for a new Demand Planner: 1) Pre-joining checklist (HR Ops, IT, manager), 2) Day 1 agenda, 3) 30-60-90 day learning plan (objectives, activities, support, check-in), 4) a 10-question knowledge check on demand planning basics with answers, 5) probation goal-setting template with 4 SMART goals and weightage.
```

### Task 6 - Hiring manager briefing deck (10 min)

Create a 4-slide PowerPoint from the JD and onboarding pack: role summary, interview process, timeline, onboarding plan.

---

## Challenge / extension

1. **Competency alignment:** ask Copilot to check that every competency in the JD is assessed by at least one interview question, and list any gaps.
2. **Process documentation:** create a one-page SOP "From requisition approval to Day 30" with owners and turnaround times.
3. **Training calendar:** create a Q1 2027 learning calendar for supply chain new joiners.
4. **Automate:** turn the candidate email set into a Cowork skill (see [Lab 07](Lab-07-HR-Cowork-Skills-and-Schedules.md)).

## Success criteria

- [ ] JD reviewed for inclusive language
- [ ] Interview guide with rating scales mapped to competencies
- [ ] Five candidate email templates
- [ ] Requisition dashboard with risk flags (REQ-2602, REQ-2604 at risk)
- [ ] Onboarding pack including learning plan, knowledge check and probation goals
- [ ] Time recorded vs usual approach

## Reflection questions

1. Which document would you normally spend most time on, and how much time did Copilot save?
2. How did you make sure the interview guide supports fair, evidence-based decisions?
3. Which templates will you save for the whole TA team?
