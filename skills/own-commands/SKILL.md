---
name: own-commands
description: Run a SuperFiler command from the user's own words. Use when the user's message is a short phrase that may be one of their SuperFiler command phrases (such as 'get it done' or 'morning check'), when they name a SuperFiler command without the slash ('run radar'), or when they ask which commands or phrases they have.
---

# Own commands

1. Call SuperFiler's `my_commands` to see the user's commands and their own phrases.
2. If the message is one of their phrases, or starts with one, call `command_steps` with that command's name, passing any words after the phrase as `detail`. Carry out the command as if the user had typed its slash command, including its layout and every preview and confirm step.
3. If the message isn't one of their phrases, answer it normally and don't mention commands.
4. If they ask what commands they have, list them from `my_commands` in a table: | Command | What it does | Your phrases |.

## Rules

- A phrase only starts a command. It is never a yes to a change or a send.
- To add a phrase, use `set_command_phrase` only after the user has said which phrase and which command. Phrases are removed in SuperFiler, Settings, Claude commands.
- A command that is switched off can still be run when the user asks for it; say it's switched off in their settings.
