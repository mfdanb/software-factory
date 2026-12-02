# Software factory

This repository contains a high level diagram written in an [Obsidian canvas](https://obsidian.md/help/plugins/canvas), representing an agentic software factory.

# Requirements

Build a simple, visual "software factory" in this repo using an [OpenCode](https://opencode.ai/) skill, subagents, and markdown files. 

Keep it small: a viewer should understand the whole thing in a few minutes. 

Inspect the repository first, so the agents know its language, build & test commands, and conventions.

## The orchestrator

The factory is one skill, `@factory`. 

Whichever OpenCode session runs it becomes the orchestrator: it runs the loop below, spawns every agent, and is the only writer of `history.md`

## The loop

Read the following [Obsidian canvas](https://obsidian.md/help/plugins/canvas):

![[factory-loop.canvas]]
## Directory structure

```
.opencode/
	skills/factory/SKILL.md      # the orchestrator's instructions
	agents/                      # one file per agent in the loop
factory/
	history.md                   # durable state
	jobs/003-rate-limiting/      # one folder per job
	    specification.md
	    build.md
	    round-1/                 # one folder per review round,
			security-review.md   # one file per reviewer
			ux-review.md
			ui-review.md
			code-review.md
			decision.md
```

## Rules

- Agents get context from files, not the conversation, and write only their own file.
- Each review starts with `VERDICT: PASS` or `VERDICT: CHANGES REQUESTED`
- `decision.md` starts with `APPROVE` or `ESCALATE`

## history.md

One self-contained markdown file, where the orchestrator preserves all progress related information about the tasks it is working on.

Progress should be tracked (e.g. task "A" is currently under review, task "B" has failed security review and needs human attention, task "C" has passed all reviews and is finished, etc)
