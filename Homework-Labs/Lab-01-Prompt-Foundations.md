# Lab 01 - Prompt Foundations (Finance and HR)

[← Homework index](README.md)

| | |
|---|---|
| **Function** | Both Finance and HR |
| **Estimated time** | 45 minutes |
| **Tools** | Copilot Chat, Copilot in Word, Copilot in Outlook |

---

## Objectives

By the end of this lab you will be able to:
- Write prompts using **Goal, Context, Source, Expectations**
- Reference files with `/` so Copilot is grounded in the right source
- Iterate on a response instead of starting again
- Choose the right Copilot tool for a task
- Build your own personal prompt library

## Prerequisites

- Completed Modules 1-2 ([Introduction](../Common/01-Introduction-to-Copilot.md), [What to use when](../Common/02-What-to-Use-When.md))
- At least one sample workbook from your function's Sample-Data file saved to OneDrive
- A Word document `My-Prompt-Library.docx` in OneDrive (blank is fine)

## Scenario

You've just been asked to become the "go-to Copilot person" for your team. Before you can help others, you want a reliable way of writing prompts that work the first time - and a personal library of the best ones.

---

## Tasks

### Task 1 - Diagnose weak prompts (10 min)

For each weak prompt below, write down what is missing (Goal / Context / Source / Expectations), then rewrite it in your Prompt Library document.

| # | Weak prompt | Function |
|---|---|---|
| 1 | "Make a summary of the sales numbers." | Finance |
| 2 | "Check the GST." | Finance |
| 3 | "Write an email about the audit." | Finance |
| 4 | "Write a policy FAQ." | HR |
| 5 | "Analyse attrition." | HR |
| 6 | "Make a training plan." | HR |

Then test **two** of your rewrites in Copilot Chat (use your function's sample files). Use this helper prompt if you're stuck:

```text
Here is a prompt I want to improve: "[weak prompt]". Ask me up to 4 questions to fill in Goal, Context, Source and Expectations, then give me the improved prompt.
```

### Task 2 - Ground the answer in a file (10 min)

In Copilot Chat, compare an ungrounded and a grounded prompt:

```text
What were our November 2026 net sales vs budget?
```

```text
Using /MgmtLetter-Data-Nov26.xlsx, what were November 2026 net sales vs budget in ₹ lakh, and what was the variance %?
```

*(HR: use `/HR-Headcount-Attrition.xlsx` and ask for exits by department.)*

Record: Which answer can you verify? What did Copilot say when it had no source?

### Task 3 - Iterate, don't restart (10 min)

Take one good response and improve it in **three follow-up turns**, for example:

```text
Make it shorter - 5 bullets maximum.
```

```text
Rewrite it for a senior leader who has 30 seconds to read it.
```

```text
Turn this into a table with columns: Topic, Finding, Action, Owner (role).
```

Note which follow-up made the biggest improvement.

### Task 4 - Pick the right tool (5 min)

For each task, write which tool you'd use and why (check your answers with [Module 2](../Common/02-What-to-Use-When.md)):

1. Reconcile 12 months of state-wise ITC with returns.
2. Create a Monday summary of unanswered HR mailbox emails, every week.
3. Get cited background on a new regulation.
4. Turn a finished Word report into slides.
5. Compare four what-if scenarios with charts.

### Task 5 - Build your personal prompt library (10 min)

In `My-Prompt-Library.docx`, create a table: **Task | Tool | Prompt | Notes / what to check**. Add at least **6 prompts** you'll actually reuse - 3 from the [Prompt Library](../Common/Prompt-Library.md) adapted to your job, and 3 of your own.

---

## Challenge / extension

- Ask Copilot to critique your prompt library: "Review these prompts for missing context or ambiguous instructions and suggest improvements."
- Add the **prompt boosters** from the [Prompt Library](../Common/Prompt-Library.md#prompt-boosters) to three prompts and compare results.
- Write one prompt that tells Copilot what **not** to do, and test whether it follows it.

## Success criteria

- [ ] Six weak prompts diagnosed and rewritten
- [ ] Grounded vs ungrounded comparison recorded
- [ ] One response improved over three follow-up turns
- [ ] Tool choices for all five tasks with reasons
- [ ] Personal prompt library with at least six reusable prompts

## Reflection questions

1. Which of the four prompt parts do you most often forget?
2. When did Copilot give a confident answer without a source? How will you spot that in real work?
3. Which prompt in your library will save you the most time this month?
