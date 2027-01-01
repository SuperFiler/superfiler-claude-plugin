---
name: chase-records
description: Find which accounting clients owe records and draft what to ask for, using SuperFiler. Use when the user asks who is holding them up, who is late, what is missing or outstanding, or wants to chase, request or remind clients for documents or answers.
---

# Chase records

1. Call `list_requests`. Use `show: "late"` when the user asks who is late, otherwise leave it at the default. Pass `client` when they name one.
2. If the user wants everything covered, call `jobs_due` with `window: "month"` and look for jobs whose request has not been made. Open a job with `fetch` to check its records.
3. Reply with one line per client, latest first: what is missing, how late, link.
4. For a job with no request, offer to draft one. Show the title, items and due date first.
5. When the user agrees, call `draft_client_request` with the job id. Leave `items` out to use SuperFiler's own checklist for that service, or pass the items the user asked for.
6. Finish by saying what the user must do in SuperFiler: open each draft, and approve waiting reminders on the Requests page. Give the links.

## Rules

- A draft reaches the client only when a person opens it in SuperFiler, or through `send_to_clients` after the user has seen the preview and chosen to send. That only works if an owner or admin switched it on.
- Do not draft a second request when one is already open or drafted for the same job. Point to it.
- If the user wants wording to send themselves, write a short, polite message that names the exact missing items. Do not threaten penalties or quote figures.

## Layout

- Start with one summary line of counts, for example '3 overdue, 5 due this week, 2 clients to chase'.
- Use markdown tables, not paragraphs, for any list of jobs, tasks, requests or clients, most urgent first, at most 15 rows. Jobs: | Client | Job | Period | Deadline | Days | Status | Owner | Next action |. Tasks: | # | Task | Due | Priority | Client | Next action |. Requests: | Client | Request | Due | Still owed | Days late | Next action |.
- Link each client or item name with the url SuperFiler gave. Dates as '31 Jan'; Days is negative when late.
- Leave out empty tables and say 'Nothing' in the summary instead. Don't repeat the tables in words.
- In Next action, give each row a code and a verb (A1 Chase records, A2 Start job, A3 Assign owner, A4 Review, A5 Check and send). The user replies with codes to start them; anything that changes or sends still shows a preview and waits for a yes.
- End with 'Next steps': up to four numbered choices the user can answer with just the number.
