---
name: client-brief
description: Brief the user on one accounting client from SuperFiler. Use when the user says 'brief me on', 'tell me about' or 'where are we with' a client, or is preparing for a client call or meeting.
---

# Client brief

1. Call `client_facts` with the client's name. If several match, ask which one.
2. If a job is blocked or due within 30 days, open it with `fetch` to see its records and notes.
3. Call `search` with the client's name to find related notes and tasks. Open a note only if it looks recent and relevant.
4. Reply in half a page at most:
   - Position: one or two sentences.
   - Due next: work, date, status, owner.
   - Waiting for: what the client still owes, and how late.
   - Raise with them: up to three points, each with its reason.
   - Link to the client in SuperFiler.
5. After a call, offer to save the outcome with the capture-to-superfiler skill.

## Rules

- State only what SuperFiler shows. If something is missing, say 'not in SuperFiler'.
- Leave identifiers such as UTRs out unless the user asks for them.
- Do not give a view on tax treatment. Flag the question for the accountant.

## Layout

- Start with one summary line of counts, for example '3 overdue, 5 due this week, 2 clients to chase'.
- Use markdown tables, not paragraphs, for any list of jobs, tasks, requests or clients, most urgent first, at most 15 rows. Jobs: | Client | Job | Period | Deadline | Days | Status | Owner | Next action |. Tasks: | # | Task | Due | Priority | Client | Next action |. Requests: | Client | Request | Due | Still owed | Days late | Next action |.
- Link each client or item name with the url SuperFiler gave. Dates as '31 Jan'; Days is negative when late.
- Leave out empty tables and say 'Nothing' in the summary instead. Don't repeat the tables in words.
- In Next action, give each row a code and a verb (A1 Chase records, A2 Start job, A3 Assign owner, A4 Review, A5 Check and send). The user replies with codes to start them; anything that changes or sends still shows a preview and waits for a yes.
- End with 'Next steps': up to four numbered choices the user can answer with just the number.
