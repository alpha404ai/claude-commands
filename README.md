# Claude Code commands, the short list

![12 Claude Code commands](cover.png)

There are more than 100. These 29 do the work. Type `/` in Claude Code and the name.

## Every day

| Type this | You get |
|---|---|
| `/clear` | a new empty chat. Do it for every new job: an old chat is read again with each message |
| `/compact keep the plan and the file names` | makes a long chat short, and you say what must stay |
| `/context` | shows what eats your space |
| `/btw what does this word mean` | a side question that doesn't get into the chat |
| `/rewind` | takes the chat or the code back to an earlier point. Also: /undo |
| `/resume` | opens an old chat |
| `/recap` | one line: where did we stop |

## Before you build

| Type this | You get |
|---|---|
| `/plan add a price alarm` | Claude writes a plan first and waits for you |
| `/init` | writes the first CLAUDE.md for your project |
| `/memory` | edit what Claude always remembers |
| `/branch` | try another way and keep the old chat safe |
| `/deep-research which free price sources need no key` | searches the web, checks the sources, gives you a report with links |

## While you do something else

| Type this | You get |
|---|---|
| `/goal all tests pass` | Claude keeps working until it is true |
| `/loop 5m check if the build is done` | repeats a prompt while the chat is open |
| `/schedule every morning at 8 check my repo` | runs in the cloud, your laptop can be off |
| `/background` | moves this job away and gives you the terminal back |
| `/batch rename the old field in every file` | splits a big change into 5 to 30 parts and does them side by side |

## Check the work

| Type this | You get |
|---|---|
| `/code-review` | looks for real bugs in your last change. Add --fix and it repairs them |
| `/insights` | a report on how you work and where it goes wrong |
| `/usage` | your limits and what used them |
| `/doctor` | finds problems in your setup and offers a fix |

## Set it up once

| Type this | You get |
|---|---|
| `/model` | choose the model |
| `/effort high` | how long Claude thinks |
| `/permissions` | what it may do without asking |
| `/fewer-permission-prompts` | reads your old chats and stops the questions you always answer with yes |
| `/statusline show model, context and cost` | a fuel gauge under your prompt |
| `/mcp` | connect a browser, GitHub, your database |
| `/skills` | what Claude has learned to do |
| `/export chat.txt` | saves the chat to a file |

## Learn 3 today

1. `/clear` when a job is finished
2. `/plan` before a job starts
3. `/rewind` when a job goes wrong

## Make your own

Create `~/.claude/skills/morning/SKILL.md`:

```markdown
---
name: morning
description: My morning check
---
Look at what changed in this folder since yesterday.
Tell me in 5 lines: what works, what is broken, what I do first.
```

Now `/morning` is a command.

All commands: [official list](https://code.claude.com/docs/en/commands).

Made with Claude Code by [@EnthusiastXBT](https://x.com/EnthusiastXBT).
