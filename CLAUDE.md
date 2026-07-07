# CLAUDE.md — Claude Code Additions

<!--
  Shared conventions, commands, and guardrails live in AGENTS.md — Claude
  Code reads that file too. This file holds only what's specific to how
  Claude Code itself operates a session.
-->

See `AGENTS.md` for project conventions, commands, and guardrails.

## Compaction guidance

When compacting (`/compact`), preserve:

- Any failing test output and the diff that produced it
- Open TODOs and unresolved questions from the user
- The current task's acceptance criteria

Discard exploratory file reads that didn't lead to a change.

## Subagent routing

- Default subagent model: Haiku — for test runs, log triage, and doc
  lookups.
- Escalate to Sonnet only when the subagent's task requires code
  generation, not just retrieval or summarization.
- Reserve Opus for the primary session on architecture-level decisions.

## Session hygiene

- Before starting an unrelated task, prefer `/clear` over letting stale
  context linger through auto-compact.
- Flag any MCP server unused for two or more weeks for removal from this
  project's config — it still costs prefix tokens every turn even if
  nothing calls it.

## Effort

- Default to a lower `/effort` setting for routine edits; only raise it
  for multi-file refactors or architecture-level reasoning.
