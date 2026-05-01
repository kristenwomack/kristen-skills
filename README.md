# kristen-skills

This repo is a collection of **examples of AI skills I actually use** in my day-to-day work. They're personal: tuned to my voice, my preferences, and the kinds of tasks I do regularly. Sharing them in case they're useful as references, starting points, or inspiration for your own.

These aren't a polished product. They're working artifacts, kept here so I (and anyone else) can grab, fork, and adapt them.

## What's a "skill"?

A skill is a small, self-contained set of instructions that an AI assistant (e.g., GitHub Copilot CLI) loads when specific trigger phrases appear. Each skill lives in its own folder with a `SKILL.md` file. The frontmatter `description` defines when it activates, and the body defines how the AI should behave once it does.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`kristen-writing-style`](./kristen-writing-style) | Drafts or rewrites text in my voice (emails, replies, short-form posts, status updates). Synthesized from analysis of my own sent email. |

More will land here as I build them.

## Using a skill

Drop the skill folder into your local skills directory (e.g., `~/.copilot/skills/` for Copilot CLI), then invoke it via its trigger phrases (listed in each skill's `SKILL.md` description).

## A note on personalization

Skills like `kristen-writing-style` are deeply personal. If you fork one, treat it as a starting point and rewrite the rules to match your own voice and preferences. The structure transfers; the content shouldn't.
