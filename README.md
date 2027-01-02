# SuperFiler for accounting practices

SuperFiler keeps a UK accounting practice's clients, jobs, deadlines, requests for records, tasks and notes in one place. This plugin lets you run it from Claude in plain English.

## What to say

- 'What's at risk this week?'
- 'Who is holding us up?'
- 'Brief me on Barton Care before my call.'
- 'Start Barton Care's VAT return.'
- 'Add these notes to SuperFiler.'

You don't need commands or ids. Use the client's name.

## Set up

1. Add the SuperFiler plugin from the Claude directory.
2. Connect SuperFiler when Claude asks, and sign in with your SuperFiler account. You need a SuperFiler account at https://practice.superfiler.co.uk.
3. Start a new chat and type /radar, or ask 'What's at risk this week?'

Slash commands include /today, /radar, /due, /overdue, /waiting, /chase, /client, /onboard, /start-a-job, /notes-to-tasks, /import, /set-up-firm, /at-risk, /my-day, /week and /drafts. You can give them your own words in SuperFiler, Settings, Claude commands.

It also works the other way. In SuperFiler, press Ask Claude, then the arrow beside a request, to open it in Claude.

## What it can change

Claude can import a client list, draft requests to clients, move a job along, and add tasks, notes and contacts. It asks first, and you can undo each change in SuperFiler under Settings, Connected apps.

Claude sends to clients only if an owner or admin has switched this on in SuperFiler. Even then it shows a preview and sends only after you choose to. Claude cannot mark a job filed or delete anything. A person does those in SuperFiler.

## Data

The plugin sends your request to your own SuperFiler account at practice.superfiler.co.uk and shows Claude the answer. Claude sees only what you can see in SuperFiler. National Insurance numbers, anti-money-laundering records and documents that clients upload are never shared. The plugin stores nothing itself, installs nothing, runs no code or packages on your computer and changes nothing on it. Its only connection is SuperFiler's own server at practice.superfiler.co.uk; signing in uses SuperFiler's sign-in service (Supabase Auth, hosted in London). See https://practice.superfiler.co.uk/privacy.
