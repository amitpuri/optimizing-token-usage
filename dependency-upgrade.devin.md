---
name: "Dependency Upgrade"
description: "Identify outdated dependencies, upgrade them incrementally by risk group, and open one PR per group with passing tests."
---

## Procedure

1. Read the current dependency manifest (`package.json` / `requirements.txt`
   / `go.mod` / equivalent) to establish a baseline.
2. Identify outdated packages using the ecosystem's standard tool
   (`npm outdated`, `pip list --outdated`, `go list -u -m all`).
3. Group upgrades by risk: patch/minor versions together, each major
   version bump on its own.
4. Upgrade one group at a time — never all packages in a single commit.
5. Run the full test suite after each group; stop and report if any group
   introduces a failure rather than continuing to the next group.
6. Open one PR per package group, including a changelog/diff summary for
   anything bumped a major version.

## Specifications

- Package manager: [npm / pip / go modules / etc.]
- Test command: [test command]
- Do not upgrade [pinned/frozen packages — e.g. a security-patched fork]
  without explicit instruction.

## Advice

- A major-version bump with no resulting test failure is not
  automatically safe — check the package's changelog for breaking
  changes your test suite might not cover (removed CLI flags, changed
  defaults, dropped platform support).
- If a lockfile conflict appears, resolve it by re-running install, not
  by hand-editing the lockfile.
- Treat transitive dependency bumps (pulled in by a direct upgrade) as
  part of the same risk group, not a separate one.

## Success criteria

- Each PR upgrades exactly one risk group.
- Full test suite passes after each group's upgrade.
- No files outside the manifest, lockfile, and code needed for
  compatibility are changed.

## Guardrails

- Never upgrade a dependency pinned for a documented reason — check
  comments and CHANGELOG entries first.
- Open the PR and stop; do not merge. A human approves and merges.
- Stop and escalate if more than [N] packages in a group fail at once —
  don't attempt to fix unrelated failures to force a group through.
