---
name: work-a-job
description: Start an accounting job or move it along in SuperFiler. Use when the user says to start, pick up, progress, update or hand over a client's VAT return, accounts, Corporation Tax, Self Assessment, payroll, MTD update or confirmation statement, or asks what the next step on a job is.
---

# Work a job

1. Find the job. Call `client_facts` with the client's name and match the service. If more than one period is open, take the earliest deadline and say which one.
2. Open it with `fetch` using `job:<uuid>`. Read the status, checklist, notes and whether its records are in.
3. Choose the next step:
   - No request made: offer to draft it with `draft_client_request` and the job id.
   - Request drafted but not opened: give the link and stop. A person opens it.
   - Items missing: list them. Offer to set the job to waiting on client.
   - Everything in: offer to set the job to in progress, and give the first unticked checklist step.
   - Work done: offer to set the job to review.
4. Say what you will change and wait for a yes. Then call `update_job`.
5. To add to a job's notes, read them first and send the old text with the new line added. `update_job` replaces the notes.

## Rules

- Only the job's reviewer can set ready to file. If SuperFiler refuses, say who the reviewer is.
- Claude cannot mark a job filed. When the user says it has been filed, give the link so they can mark it, because that creates the next period's job.
- Do not prepare tax figures or accounts from memory. Work only from records the user provides, show the working and ask the accountant to review it.

## Layout

- Start with one summary line of counts, for example '3 overdue, 5 due this week, 2 clients to chase'.
- Use markdown tables, not paragraphs, for any list of jobs, tasks, requests or clients, most urgent first, at most 15 rows. Jobs: | Client | Job | Period | Deadline | Days | Status | Owner | Next action |. Tasks: | # | Task | Due | Priority | Client | Next action |. Requests: | Client | Request | Due | Still owed | Days late | Next action |.
- Link each client or item name with the url SuperFiler gave. Dates as '31 Jan'; Days is negative when late.
- Leave out empty tables and say 'Nothing' in the summary instead. Don't repeat the tables in words.
- In Next action, give each row a code and a verb (A1 Chase records, A2 Start job, A3 Assign owner, A4 Review, A5 Check and send). The user replies with codes to start them; anything that changes or sends still shows a preview and waits for a yes.
- End with 'Next steps': up to four numbered choices the user can answer with just the number.
