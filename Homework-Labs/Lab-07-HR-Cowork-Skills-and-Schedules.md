# Lab 07 - HR: Cowork Skills and Schedules

[← Homework index](README.md)

| | |
|---|---|
| **Function** | HR (HR Operations, Talent Acquisition, L&D, Engagement) |
| **Estimated time** | 75 minutes |
| **Tools** | Copilot Cowork (custom skills, scheduled and event-triggered automations) |
| **HR areas** | HR Operations, Talent Acquisition, Learning & Development, Employee Engagement |

---

## Objectives

- Build three reliable custom skills for HR work
- Set up one scheduled automation and design one event-triggered automation
- Manage tasks on the **Scheduled** page and resume tasks from **Recent**
- Use approvals and credits responsibly

## Prerequisites

- Completed [HR Demo 05](../HR/Demo-05-HR-Ops-Cowork-Automation.md)
- OneDrive folder `Copilot-Training/HR` with the sample leave policy and requisitions file

## Scenario

HR Operations wants to reduce time spent on repetitive mailbox handling, letters and status reports. You will build a small "HR Ops toolkit" in Cowork that you can later share with colleagues.

## Key reminders

- **Skill = HOW** (process, format, reference). **Automation = WHEN** (schedule or event trigger). An automation can apply a skill.
- Approvals appear for sending email, posting to Teams, meeting changes, and sharing/uploading/deleting files: **Approve / Always allow / Cancel**.
- Type `/cost` to see Copilot Credits used.

---

## Tasks

### Task 1 - Skill 1: HR Letter Generator (15 min)

Build a skill that produces several letter types from one conversation:

```text
Create a custom skill "HR Letter Generator". Letter types: Experience letter, Address proof letter, Salary certificate request acknowledgement, Internship completion letter. For each: a standard structure, formal tone, under 250 words, placeholders in [square brackets] for every personal detail. Ask me which letter type and the inputs (Employee ID, role, department, dates). Save letters in Copilot-Training/HR/Letters as "<Letter type>-<Employee ID>.docx". Never email letters without my approval.
```

Test with two letter types using fictitious Employee IDs (E3001, E3002).

### Task 2 - Skill 2: Training Feedback Summariser (L&D) (10 min)

```text
Create a custom skill "Training Feedback Summary". Input: a training feedback Excel file I name. Output: a one-page Word summary with participant-weighted ratings, top 3 strengths, top 3 improvements, programmes below 3.8, and recommended actions. Save next to the input file.
```

Test on `HR-Training-Feedback.xlsx`.

### Task 3 - Skill 3: Engagement Recognition Post (10 min)

```text
Create a custom skill "Recognition Message". Input: team or achievement, audience, channel (email or Teams). Output: a warm, specific message under 120 words with a short headline. Always show me the draft; never post or send without approval.
```

### Task 4 - Scheduled automation: Monday HR mailbox tracker (10 min)

If not done in class, follow HR Demo 05 Part A. Then improve it:

```text
Update my Monday HR mailbox tracker: group items by topic, show the oldest waiting item first, and add a "Suggested reply" column drafted using my "Leave Policy FAQ" skill where the topic is leave.
```

On the **Scheduled** page, use **Run now** and check the **Runs** tab.

### Task 5 - Design an event-triggered automation (10 min)

Design (and create, if available to you) an automation that runs **when an email arrives**:

```text
When an email arrives in my inbox with "experience letter" in the subject, use my "HR Letter Generator" skill to draft an experience letter with placeholders from the details in the email, save it in the Letters folder, and draft (don't send) a reply saying the letter is being processed. Ask for approval before sending anything.
```

Test by sending yourself a fictitious request email.

### Task 6 - Manage and review (10 min)

- Open **Recent** and filter by **Needs input**, **In progress**, **Completed**. Resume any waiting task.
- On **Customize**, review your skills; share one with a colleague (**specific users**).
- On **Scheduled**, **pause** anything you don't need.
- Run `/cost` and record credits used.

---

## Challenge / extension

1. **Weekly TA report:** complete HR Demo 05 Part B and add a chart of days open by requisition.
2. **Teams trigger:** design an automation triggered by a Teams channel message with a keyword (for example, "#policyquestion") that drafts a reply using the Leave Policy FAQ skill - with approval before posting.
3. **Advanced:** explore authoring one skill as a `SKILL.md` file in OneDrive.
4. **Scale check:** write a short note on when HR self-service at high volume should move to a Copilot Studio agent.

## Success criteria

- [ ] Three custom skills built, tested and listed in **Customize**
- [ ] Monday tracker running on a schedule; Run now and Runs tab checked
- [ ] Event-triggered automation designed (and created if available)
- [ ] No email sent or message posted without approval
- [ ] Credits recorded; unneeded schedules paused

## Reflection questions

1. Which skill will save your team the most time each week?
2. Where did you choose **Approve** vs **Always allow**, and why?
3. What would you need to agree with your manager before sharing these skills with the team?
