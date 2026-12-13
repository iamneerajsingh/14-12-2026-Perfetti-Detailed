# Session Plan - Trainer Run-of-Show

**Session:** Microsoft 365 Copilot and Copilot Cowork for Finance and HR
**Date and time:** Monday 14 December 2026, 1:00 PM - 4:00 PM IST (3 hours)
**Trainer:** Neeraj Kumar, Microsoft Technical Trainer
**Course alignment:** AB-6008 Delegate work with AI (Copilot Cowork)
**Audience:** Finance team (AI Ambassadors for Finance, Microsoft 365 Copilot licences) and HR team - beginner level, comfortable with Microsoft 365 apps

---

## Pre-session readiness checklist

Complete by **Monday 14 December 2026, 11:00 AM IST**, and re-check 30 minutes before the start.

### Licences and access

- [ ] Every participant has a Microsoft 365 Copilot licence assigned and can open Copilot Chat
- [ ] **Researcher** agent visible for all participants (test one quick query)
- [ ] **Analyst** agent visible for all participants (test one file upload)
- [ ] **Copilot Cowork** available for all participants; Copilot Credits enabled for the tenant / users
- [ ] Copilot button visible in Word, Excel, PowerPoint and Outlook
- [ ] Participants can create folders in OneDrive and (optional) a shared SharePoint training site

### Trainer environment

- [ ] **Test tenant / demo account** signed in on a separate browser profile (no real customer data on screen)
- [ ] All sample workbooks created from [Finance/Sample-Data.md](Finance/Sample-Data.md) and [HR/Sample-Data.md](HR/Sample-Data.md), formatted as tables and **saved to OneDrive**
- [ ] Invoice folders created for [Finance Demo 04](Finance/Demo-04-Invoice-Retrieval-by-MIRO.md): `Invoices-Location-A` and `Invoices-Location-B` with 6 sample invoice files (2 deliberately missing)
- [ ] Management letter folder structure created for [Finance Demo 05](Finance/Demo-05-Management-Letter-Cowork-Skill.md)
- [ ] `Sample-Leave-Policy.docx` saved for [HR Demo 05](HR/Demo-05-HR-Ops-Cowork-Automation.md)
- [ ] Both end-to-end demos run once on the demo account, with outputs saved for backup
- [ ] One Cowork skill and one scheduled task **pre-built** as a fallback (in case live creation is slow)
- [ ] **Backup screenshots** of every demo's key result (Researcher report, Excel pivot, Analyst chart, Cowork plan, approval card, Scheduled page) in a single PowerPoint in case of latency or service issues
- [ ] GitHub link ready to share (QR code on the closing slide) **after** the session
- [ ] Room: projector, Wi-Fi tested, separate Finance and HR tables, power sockets
- [ ] Optional: one Finance and one HR "table lead" to help neighbours while the trainer is at the other table

### Participant pre-work (sent with the calendar invite)

- [ ] Sign in to https://m365.cloud.microsoft and open Copilot once
- [ ] Create a OneDrive folder called `Copilot-Training`
- [ ] Optional: save the sample tables for their function into that folder

---

## Minute-by-minute run-of-show (in-person)

**Format:** one room, one trainer. Finance and HR sit at separate tables. In each 45-minute module the trainer demos the **Finance stage**, then the **HR stage**, on the projector; then both groups do their own stage at their tables while the trainer walks the room.

**Backbone:** two end-to-end demos, each run start to finish across Modules 3, 4 and 5 — **draft it → prove it → automate it**:
- Finance: [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md) (use case F4, the Finance leader's priority)
- HR: [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) (HR Leadership, HR Business Partnering, Engagement, TA, HR Ops)

The other demos are **fast-finisher extras** at the tables and **homework**.

Legend: **T** = trainer does, **L** = learners do.

### 12:30-1:00 - Room set-up and arrivals (buffer)

| Clock | T | L | File |
|---|---|---|---|
| 12:30 | Projector, Wi-Fi, demo account signed in; Researcher/Analyst/Cowork tested once; sample files already in demo OneDrive | - | - |
| 12:45 | Seat Finance and HR at separate tables; share the zip / OneDrive link | Sign in, create `Copilot-Training/Finance` or `/HR`, upload Sample-Files | [README.md](README.md) |

### 1:00-1:15 - Module 1: Introduction to Copilot (15 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 1:00 | 2 | Welcome, objectives, agenda; AI Ambassador framing for Finance | Listen | [README.md](README.md) |
| 1:02 | 2 | Opening poll (show of hands) | Raise hands | [01-Introduction](Common/01-Introduction-to-Copilot.md#opening-poll) |
| 1:04 | 4 | What Copilot is; grounding and permissions (Work IQ) | Listen, ask | [01-Introduction](Common/01-Introduction-to-Copilot.md) |
| 1:08 | 5 | Prompt formula; live weak → strong rewrite (one Finance, one HR) | Try the strong prompt | [01-Introduction](Common/01-Introduction-to-Copilot.md#the-prompt-formula) |
| 1:13 | 2 | Responsible use; **show the finished outputs of both E2E demos** ("by 3:50 you'll have built this") | Listen | Backup screenshots |

**If running late, cut:** the live rewrite — show it on screen instead.

### 1:15-1:25 - Module 2: What to use when (10 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 1:15 | 5 | Decision grid; map each E2E step to its tool (Researcher → Word → PowerPoint → Outlook → Excel → Analyst → Cowork) | Follow grid | [02-What-to-Use-When](Common/02-What-to-Use-When.md) |
| 1:20 | 4 | Quick quiz (show of hands) | Answer | [02-What-to-Use-When](Common/02-What-to-Use-When.md#quick-quiz) |
| 1:24 | 1 | "Start Researcher now" — both groups launch their E2E Step 1 | Launch Researcher | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md), [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |

**If running late, cut:** quiz questions 2 and 4.

### 1:25-2:10 - Module 3: Draft content — E2E Stage 1 (45 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 1:25 | 3 | Launch both Researcher prompts on the demo account (Finance and HR) | Check own Researcher is running | E2E Step 1 |
| 1:28 | 8 | **Finance Stage 1 demo:** Word letter from workbook, rewrite for Corporate, deck, Outlook draft (Steps 2-5) | Watch | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md) |
| 1:36 | 7 | **HR Stage 1 demo:** people-insights note, leadership rewrite, deck, Outlook draft (Steps 2-5) | Watch | [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 1:43 | 22 | **Hands-on at tables:** each group does Stage 1, Steps 2-6. Trainer walks Finance tables then HR tables | Build own drafts | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md), [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 2:05 | 5 | **Debrief:** one Finance and one HR learner show their draft on the projector; open the Researcher results | Share | - |

**Fast finishers:** Finance → [Demo 01](Finance/Demo-01-Management-Letter-Commentary.md) extras; HR → [HR Demo 01](HR/Demo-01-Talent-Acquisition-JD-and-Interview-Guide.md) (JD and interview guide).
**If running late, cut:** Step 3 (rewrite) and Step 6 (Researcher context) — do them at debrief.

### 2:10-2:20 - Break (10 min)

Trainer: open the Module 4 workbooks; check Analyst is responding.

### 2:20-3:05 - Module 4: Analyse data — E2E Stage 2 (45 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 2:20 | 8 | **Finance Stage 2 demo:** Excel variance columns; Analyst EBITDA bridge and KPI trend (Steps 7-9) | Watch | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md) |
| 2:28 | 7 | **HR Stage 2 demo:** Excel attrition pivots; Analyst drivers and survey themes (Steps 7-8) | Watch | [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 2:35 | 25 | **Hands-on at tables:** Stage 2, Steps 7-10 | Build analysis, update draft | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md), [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 3:00 | 5 | **Debrief:** compare with answer keys (EBITDA gap -85; attrition 7 of 25, 7 of 8 under 2 yrs); "Copilot works from SAP exports, not SAP" | Share | Sample-Data answer keys |

**Fast finishers:** Finance → [Demo 02 State-wise TB](Finance/Demo-02-Statewise-Trial-Balance-GST.md), then [Demo 03 IDS scenarios](Finance/Demo-03-IDS-Scenario-Modelling.md); HR → [HR Demo 04](HR/Demo-04-Compensation-and-Survey-Analysis.md).
**If running late, cut:** Step 9 in both demos.

### 3:05-3:50 - Module 5: Automation with Cowork — E2E Stage 3 (45 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 3:05 | 5 | Cowork basics: goal → plan → approval card (Approve / Always allow / Cancel) → Recent tasks → `/cost`; automation (WHEN) vs skill (HOW) | Watch | Slides (deck 01, 03) |
| 3:10 | 7 | **Finance Stage 3 demo:** folders, build "Monthly Management Letter" skill, test, schedule (Steps 11-14) | Watch | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md) |
| 3:17 | 7 | **HR Stage 3 demo:** build "People Review" skill, schedule monthly + weekly hiring task (Steps 11-14) | Watch | [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 3:24 | 20 | **Hands-on at tables:** Stage 3, Steps 11-14 | Build skill and schedule | [Finance E2E](Finance/E2E-Demo-Monthly-Management-Letter.md), [HR E2E](HR/E2E-Demo-Quarterly-People-Review.md) |
| 3:44 | 6 | **E2E recap:** trainer shows both full chains, draft → prove → automate, on the projector; what's realistic vs Power Automate / Copilot Studio | Listen | - |

**Fast finishers:** Finance → [Demo 04 Invoice retrieval by MIRO](Finance/Demo-04-Invoice-Retrieval-by-MIRO.md); HR → [HR Demo 05](HR/Demo-05-HR-Ops-Cowork-Automation.md) policy FAQ skill.
**If running late, cut:** Step 14 (schedule) for learners — the trainer shows it; use the pre-built fallback skill if creation is slow.

### 3:50-4:00 - Wrap-up, homework, commitments (10 min)

| Clock | Mins | T | L | File |
|---|---|---|---|---|
| 3:50 | 3 | Recap: draft it, prove it, automate it; you stay accountable | Listen | - |
| 3:53 | 3 | Homework labs; remaining Finance use cases (State-wise TB, IDS, MIRO invoices, IBP RR) are in Labs 03-04 and Demos 02-04, 06 | Note labs | [Homework-Labs/README.md](Homework-Labs/README.md) |
| 3:56 | 3 | Commitments: each person writes on a sticky note "One task I will hand to Copilot this week is..." | Write and post | - |
| 3:59 | 1 | Share GitHub link; close | - | [README.md](README.md) |

---

## Timing buffers and contingency

| Risk | Signal | Action |
|---|---|---|
| Researcher takes too long | Still running after 3 min | Continue with Word step using the pasted backup summary; return to Researcher result at debrief |
| Analyst slow or file upload fails | No response after 2 min | Show backup screenshot; learners continue with Copilot in Excel only |
| Copilot in Excel greyed out | Workbook not saved to OneDrive or data not in a table | Save to OneDrive, Insert > Table, close and reopen |
| Cowork not available for a learner | No Cowork entry point | Pair with a neighbour at the same table; note for admin follow-up |
| Cowork waiting for approval | Task shows **Needs input** | Show learners the Recent list filter **Needs input** - good teaching moment |
| Learners fall behind in split exercises | More than half still on step 3 at half-time | Trainer puts the step on the projector and completes it together with that table |
| Whole session over-runs | Module 4 debrief starts after 3:05 | Shorten Module 5 joint demo to 8 min, skip Scout mention |

Built-in buffers: 15 min pre-start doors-open; 1-2 min transitions in each module; Module 5 debrief can compress to 3 min.

---

## Key messages to repeat

1. **Lead with the outcome** - Goal, Context, Source, Expectations.
2. **Chat to think, Agents for specialised tasks, Cowork to delegate an outcome.**
3. **You stay accountable** - verify numbers, approve actions, sign off tax and people outputs.
4. **Work from exports** - Copilot does not connect to SAP directly; save SAP exports to OneDrive or SharePoint.
5. **HR:** aggregate trends only; never rank or score individuals.
