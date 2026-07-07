# AGENTS.md — Canonical Project Rules

<!--
  Single source of truth, read natively (or near-natively) by Claude Code,
  Codex CLI, Antigravity CLI, and Devin CLI.

  Keep this file lean: every line here loads into every agent's context,
  every session, regardless of task. Anything task-specific, infrequently
  needed, or only relevant to one tool belongs in a Skill, a Playbook, or
  a tool-specific override file (CLAUDE.md, GEMINI.md) — not here.
-->

## Stack

- [Language/framework — e.g. TypeScript, Next.js 15 App Router]
- [Database / ORM]
- [Package manager] — state it explicitly; agents default to whichever is
  most common in training data if you don't.

## Commands

Run these before considering any task complete:

```bash
[lint command]
[test command]
[typecheck command]
```

## Conventions

- One responsibility per function/class/file. If a file exceeds roughly
  [300] lines or a function exceeds roughly [40] lines, split it before
  adding more — don't append.
- Keep dependency fan-out low: depend on an interface/abstraction rather
  than a concrete deep chain, so a small change doesn't require pulling
  a wide dependency graph into context to verify.
- [Naming conventions, export style, etc.]
- Never modify files in [/legacy/ or other frozen paths].

## Skills

See `.claude/skills/`, `.codex/` skill config, `.gemini/config/skills/`
(or wherever each tool discovers them) for task-specific instructions —
deployment, migrations, code review, release notes. This file intentionally
does not duplicate skill content; it only points at where to find it.

## Guardrails

- Never force-push or rewrite shared git history without explicit
  confirmation.
- Never commit secrets, credentials, or `.env` files.
- Ask before running destructive database operations.
- Stop and report on the first build/test failure rather than attempting
  speculative fixes.
