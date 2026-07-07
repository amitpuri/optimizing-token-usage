# GEMINI.md — Antigravity-Specific Overrides

<!--
  Cross-tool rules live in AGENTS.md. Keep this file to Antigravity-only
  behavior.

  Caution: Gemini CLI reads this same path (~/.gemini/GEMINI.md) at the
  global scope. If you also run Gemini CLI on this machine, keep the
  section header below intact so instructions don't leak between tools.
-->

<!-- ===== ANTIGRAVITY-ONLY ===== -->

## Antigravity behavior

- Always produce an Implementation Plan artifact before editing code on
  any non-trivial task; wait for approval before generating code.
- Default model: [gemini-3.5-flash] for day-to-day edits; enable thinking
  mode only for architectural or system-design requests.
- Design style: [clean and minimal / match existing UI conventions].

<!-- ===== GEMINI CLI (if also installed on this machine) ===== -->
<!-- Keep this section empty or minimal here — put Gemini-CLI-only
     preferences directly in Gemini CLI's own settings instead of this
     shared path, to avoid the two tools fighting over the same file. -->
