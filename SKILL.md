---
name: plan-first
description: For big or multi-step tasks (new feature, refactor, anything touching several files), show a short plan and get the user's OK before writing code. Use when the user says "plan", "plan first", or asks for something large.
---

# Plan first

Redoing work in the wrong direction is the most expensive way to use tokens. Agree on the plan first.

1. Look only at what you need to understand the task (Grep/Glob first, read small).
2. Reply with a plan of at most 10 lines:
   - **Goal:** one line, in your own words.
   - **Steps:** 3-7 numbered steps.
   - **Files:** which files you'll create or change.
   - **Questions:** anything you need from the user (only real blockers).
3. Stop and wait for "ok" before writing any code.
4. After the OK, do the steps in order and test as you go (one file, test, continue).

Tip for the user: for really big tasks, `/plan` (or Shift+Tab) switches Claude Code into plan mode, which does the same thing.
