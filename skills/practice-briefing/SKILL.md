---
name: practice-briefing
description: Give a short briefing on an accounting practice from SuperFiler. Use when the user asks what is at risk, overdue, blocked, stuck or ready to file, what needs them today or this week, what can be finished, or who has too much on.
---

# Practice briefing

1. Call SuperFiler's `practice_overview`. For 'me', 'my' or 'today', pass `person: "me"` and also call `my_day`. For a named colleague, pass their name.
2. For a longer window ('this month', 'next quarter'), add `jobs_due` with the matching window.
3. For 'what can we finish', open the likely jobs with `fetch` and keep only those whose records are all in.
4. Reply in this order:
   - One line on the overall position.
   - Up to five items, most urgent first. For each: client, work, why it matters, first step, link.
   - Anything only a person can do in SuperFiler: reminders to approve, drafts to open, jobs to file. Give the links.
5. End with one offer that fits, such as drafting the missing requests. Do nothing until the user agrees.

## Rules

- Rank a passed deadline first, then deadlines inside 14 days, then late clients, then jobs with no owner.
- Use the dates SuperFiler gives. Never work out a deadline yourself.
- For 'who has too much on', use the 'Who has what' figures. Suggest moves; reassigning a job is done in SuperFiler.
- If SuperFiler asks which workspace, ask the user once and use that answer for the rest of the chat.
- If nothing is urgent, say so in one line.

## Layout

- Start with one summary line of counts, for example '3 overdue, 5 due this week, 2 clients to chase'.
- Use markdown tables, not paragraphs, for any list of jobs, tasks, requests or clients, most urgent first, at most 15 rows. Jobs: | Client | Job | Period | Deadline | Days | Status | Owner | Next action |. Tasks: | # | Task | Due | Priority | Client | Next action |. Requests: | Client | Request | Due | Still owed | Days late | Next action |.
- Link each client or item name with the url SuperFiler gave. Dates as '31 Jan'; Days is negative when late.
- Leave out empty tables and say 'Nothing' in the summary instead. Don't repeat the tables in words.
- In Next action, give each row a code and a verb (A1 Chase records, A2 Start job, A3 Assign owner, A4 Review, A5 Check and send). The user replies with codes to start them; anything that changes or sends still shows a preview and waits for a yes.
- End with 'Next steps': up to four numbered choices the user can answer with just the number.
