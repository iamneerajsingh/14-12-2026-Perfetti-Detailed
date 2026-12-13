# HR Demo 05 - HR Operations and TA Automation with Cowork

| | |
|---|---|
| **Module** | 5. Automation with Cowork |
| **Time slot (IST)** | 3:05-3:50 PM (joint demo 3:05-3:19, follow-along 3:19-3:44) |
| **Duration** | About 25 minutes hands-on (Parts A and C in class; B and D if time or as homework) |
| **Tool(s)** | Copilot Cowork - automations (schedule) and custom skills |
| **Use case mapped** | HR Operations (email tracking, policy FAQs, employee letters); Talent Acquisition (recruitment status reporting) |
| **Difficulty** | Intermediate |
| **What you'll produce** | A scheduled Monday HR mailbox tracker, a weekly TA hiring status report, a "Leave Policy FAQ" skill and a "New Joiner Letter" skill |

[← HR index](README.md) | [Sample data (e)](Sample-Data.md#e-open-requisitions-as-on-14-12-2026) | [Sample data (f)](Sample-Data.md#f-sample-leave-policy-fictitious)

---

## Key ideas

- **Automation = WHEN** work runs: on a **schedule** (e.g., "every Monday 9 AM") or on an **event trigger** (an email, a Teams channel message or a Teams chat message, optionally filtered by keyword, sender or @mention). Manage on the **Scheduled** page: edit, run now, pause, delete, and the **Runs** tab.
- **Custom skill = HOW** work runs: a process, a format, reference material. Built through conversation, managed in **Customize**, shareable with only you or specific users.
- **Approvals:** Cowork asks before sending email, posting in Teams, changing meetings, or sharing/uploading/deleting files. Options: **Approve / Always allow / Cancel**.
- Cowork sees only what **you** can access, and only files in OneDrive, SharePoint and Teams.

---

## Before you start

- Create the folder `Copilot-Training/HR` in OneDrive with sub-folders `HR-Ops`, `TA-Status` and `Letters`.
- Save **Sample-Data.md → (e) Open Requisitions** as `HR-Open-Requisitions.xlsx` and **(f) Sample Leave Policy** as `Sample-Leave-Policy.docx` in `Copilot-Training/HR`.
- For Part A practice, send yourself 3-4 test emails from your own account with subjects like "Leave balance query", "Need experience letter", "Payroll query - November" (fictitious content only).

---

## Part A - Scheduled Monday HR mailbox tracker

### Step 1 - Describe the task to Cowork

Open **Cowork**:

```text
Goal: Every Monday at 9:00 AM IST, create an HR Operations email tracker.
Source: Emails in my inbox from the last 7 days whose subject contains "leave", "letter", "payroll" or "policy".
Deliverable: An Excel file in Copilot-Training/HR/HR-Ops named "HR-Ops-Tracker-<date>.xlsx" with columns Date received, Sender, Topic (Leave / Letter / Payroll / Policy / Other), Ask in one line, Status (Replied / Awaiting reply), Days waiting. Then draft (don't send) a summary email to me listing items waiting more than 3 days.
Boundaries: Don't reply to anyone or forward anything. First, run it once now so I can check the output.
```

✅ **What you should see:** Cowork shows a plan, finds your test emails, and creates the tracker. Approve file creation if asked.

### Step 2 - Check, refine and confirm the schedule

Open the tracker. Then:

```text
The tracker looks good. Also add a column "Suggested reply" with a one-line suggested response. Now set this up to run every Monday at 9:00 AM IST.
```

✅ **What you should see:** Confirmation of the schedule. Open the **Scheduled** page - the task is listed with **edit, run now, pause, delete** options and a **Runs** tab.

💡 **Event trigger alternative:** instead of a schedule, an automation can run **when an email arrives** matching a keyword or sender - for example, whenever an email with "experience letter" in the subject arrives. Use schedules for summaries, triggers for immediate actions.

---

## Part B - Weekly TA hiring status (scheduled)

### Step 3 - Create the weekly status task

```text
Every Friday at 4:00 PM IST: read /HR-Open-Requisitions.xlsx and any emails from this week mentioning the requisition IDs in it. Create a one-page Word report in Copilot-Training/HR/TA-Status named "TA-Status-<date>.docx" with: requisitions by stage (table), days open (calculate from Opened On to today), at-risk roles (target close date passed or within 7 days, or On Hold), and suggested next steps. Don't send it to anyone. Run it once now as a test.
```

✅ **What you should see:** A report showing REQ-2602 (offer made, target 15-12-2026 - at risk) and REQ-2604 (On Hold, target passed). Days open are calculated from today's date.

### Step 4 - Check the run history

On the **Scheduled** page, open the task and the **Runs** tab.

✅ **What you should see:** Your test run listed. From here you can **Run now** or **Pause** the task.

---

## Part C - Leave Policy FAQ skill

### Step 5 - Build the skill through conversation

```text
Create a custom skill called "Leave Policy FAQ". When I use it with a question from an employee, it should:
1. Answer only from Copilot-Training/HR/Sample-Leave-Policy.docx.
2. Reply in simple, friendly English, under 100 words.
3. Quote the policy section number used.
4. If the policy doesn't cover the question, say so and suggest contacting HR Operations - never invent a rule.
5. Draft the reply but never send it without my approval.
Ask me anything you need to make it reliable.
```

✅ **What you should see:** Cowork asks a few questions, then offers to save the skill. Confirm. Find it later in **Customize**.

### Step 6 - Test the skill

```text
Use my "Leave Policy FAQ" skill: An employee asks, "Can I carry forward 35 days of earned leave and can I use casual leave together with earned leave for a week-long trip?"
```

✅ **What you should see:** A short answer: carry-forward is limited to 30 days (Section 2); casual + earned leave cannot be combined for more than 5 consecutive days (Section 3). Test one question the policy doesn't cover (e.g., "work from abroad") - it should say it's not covered.

### Step 7 - Generate a full FAQ document

```text
Use my "Leave Policy FAQ" skill to create a Word document "Leave-Policy-FAQ.docx" in Copilot-Training/HR with 12 common employee questions and answers, each with the section number.
```

✅ **What you should see:** An FAQ document saved to OneDrive (approve file creation if asked).

---

## Part D - New Joiner Letter skill

### Step 8 - Build the letter skill

```text
Create a custom skill called "New Joiner Welcome Letter". Inputs I'll give: Employee ID, role, department, location, joining date, reporting manager's role. Output: a Word letter in Copilot-Training/HR/Letters named "Welcome-<Employee ID>.docx" with: welcome paragraph, Day 1 details (time, venue placeholder, documents to bring), first-week plan, contacts by role (HR Ops, IT helpdesk), and a warm closing from HR. Tone: warm, professional, under 300 words. Use placeholders in [square brackets] for anything not provided. Never email the letter without my approval.
```

✅ **What you should see:** Skill saved in **Customize**.

### Step 9 - Use it

```text
Use my "New Joiner Welcome Letter" skill for: Employee ID E2001, Demand Planner, Supply Chain, Delhi NCR, joining 04-01-2027, reporting to the Demand Planning Lead.
```

✅ **What you should see:** A letter saved in the Letters folder with placeholders where details are missing.

### Step 10 - Check credits and tidy up

```text
/cost
```

✅ **What you should see:** Credits used in this conversation. After the session, **pause** the scheduled tasks you don't need on the **Scheduled** page so they don't keep using credits.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| Tracker is empty | Test emails don't match keywords, or are older than 7 days | Send new test emails; widen keywords |
| Cowork wants to reply to employees | Boundary not stated | Add "draft only, don't reply or forward" |
| FAQ answer adds rules not in the policy | Source not restricted | Repeat "answer only from the policy document" |
| Scheduled run shows **Needs input** | Approval pending | Open from **Recent / Runs**, review and approve or cancel |
| Can't find the skill | Wrong page | Skills are in **Customize**; schedules on **Scheduled** |

---

## Verify before you trust it

- [ ] Tracker rows match the actual emails (open 2 to check)
- [ ] Nothing was sent, forwarded or shared without your approval
- [ ] FAQ answers quote the right section and add nothing new
- [ ] Letters contain no personal data beyond what's needed; placeholders are filled by a person
- [ ] Unneeded schedules are paused after testing

---

## Time-saver insight

HR Operations spends hours every week tracking mailbox queries, answering the same policy questions and writing standard letters. A Monday tracker, a policy FAQ skill and a letter skill remove most of the repetitive effort - while **you** keep control of every message that goes out. For high-volume employee self-service (hundreds of queries a day), consider a Copilot Studio agent with IT.
