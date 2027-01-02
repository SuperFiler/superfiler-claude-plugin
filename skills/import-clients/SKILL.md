---
name: import-clients
description: Bring an accounting firm's client list into SuperFiler from a spreadsheet or an export from other practice software (Xero Practice Manager, TaxCalc, IRIS, Karbon, CCH, Excel or CSV). Use when the user attaches a client list, or says import, migrate, move across, upload or bring over their clients.
---

# Import clients

1. Read the whole attached file as Claude already shows it. If it is Excel, use the sheet with the client list and write it out as CSV text with the header row first. Never drop rows to save space.
2. Call `import_clients` with `csv` and no `confirm`. Nothing changes yet.
3. Show the preview as it comes: the columns matched, how many clients are ready, already in SuperFiler, repeated in the file or need fixing, and the reasons.
4. If a column was matched wrongly or not at all, ask the user which field it is and call again with `columns` (for example `{"year_end": "ARD"}`).
5. Offer: 1. Add the ready clients, 2. Fix the file or change a column, 3. Stop. Wait for the answer.
6. Only if the user chooses 1, call `import_clients` again with the same `csv`, the same `columns` and the confirm code. For more than 100 ready clients, keep calling with `from_row` as each answer says.
7. Finish with how many clients and jobs were added, the rows not added and why, and offer to fill missing year ends with `refresh_from_companies_house`.

## Rules

- Don't install, download or run any software or package to read the file. If the file can't be read as it is, ask the user to save it as CSV and attach it again.
- National Insurance numbers, managers and statuses in the file are never imported. Say so if the file has them; NI numbers can be added in SuperFiler under Clients > Import.
- Never invent values to fill gaps, and never work out deadlines yourself. SuperFiler sets the jobs from the services and dates in the file.
- Every imported client starts in Onboarding and can be undone in SuperFiler under Settings > Connected apps.

## Layout

- Start with one summary line of counts, for example '3 overdue, 5 due this week, 2 clients to chase'.
- Use markdown tables, not paragraphs, for any list of jobs, tasks, requests or clients, most urgent first, at most 15 rows. Jobs: | Client | Job | Period | Deadline | Days | Status | Owner | Next action |. Tasks: | # | Task | Due | Priority | Client | Next action |. Requests: | Client | Request | Due | Still owed | Days late | Next action |.
- Link each client or item name with the url SuperFiler gave. Dates as '31 Jan'; Days is negative when late.
- Leave out empty tables and say 'Nothing' in the summary instead. Don't repeat the tables in words.
- In Next action, give each row a code and a verb (A1 Chase records, A2 Start job, A3 Assign owner, A4 Review, A5 Check and send). The user replies with codes to start them; anything that changes or sends still shows a preview and waits for a yes.
- End with 'Next steps': up to four numbered choices the user can answer with just the number.
