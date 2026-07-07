# Actualizing Token Optimization: AGENTS.md, CLAUDE.md & Friends Across Five Tools

## Recap: the three layers

| Layer | What it governs | Who touches it |
|---|---|---|
| 1. Platform mechanics | Caching, model routing, tool/skill design, subagent isolation | Set once, mostly config |
| 2. Agent operation | Compaction cadence, plan-before-code, batching, session hygiene | Behavioral, every session |
| 3. Codebase architecture | SRP, coupling, avoiding Bloaters | Property of the code itself |

Config files are where Layers 1 and 2 actually get written down and enforced consistently instead of relying on a developer remembering to do the right thing every session. Layer 3 can't be enforced by a markdown file — that's a lint/CI job — but the *rule* for it belongs in these files so agents write compliant code by default instead of perpetuating Bloaters.

## The Coding Agents landscape, in one table

| Tool | Native file(s) | Discovery / precedence | Progressive disclosure | Per-subagent model routing | Plan gate |
|---|---|---|---|---|---|
| **Claude Code** | `CLAUDE.md` (richer, preferred); also reads `AGENTS.md` as of spring 2026 | Project root + parents; user-level `~/.claude/CLAUDE.md` | Skills in `~/.claude/skills/` or `.claude/skills/` | Yes, per subagent definition | Plan mode |
| **Codex CLI** | `AGENTS.md` (native, OpenAI-originated) | `AGENTS.override.md` > `AGENTS.md` > configurable fallback names; walks project root → cwd, concatenates one file per directory | `[[skills.config]]` per-skill enable/disable | Yes — `~/.codex/agents/*.toml` or `.codex/agents/*.toml`, each with its own model/reasoning effort/sandbox | `plan_mode_reasoning_effort` config key |
| **Antigravity CLI (Gemini)** | `GEMINI.md` (Antigravity-only) + `AGENTS.md` (cross-tool, added v1.20.3) | Global `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`; project-level of both, plus `.agent/rules/` | Skills in `~/.gemini/config/skills/` | Yes — YAML agents in `.antigravity/agents/` or `~/.config/antigravity/agents/` | Native Implementation Plan artifact |
| **Devin CLI** | `AGENTS.md` (recommended) / `AGENT.md` / `CLAUDE.md` (compatible) / `.windsurfrules` (legacy) | Project root + subdirectories, **lazily loaded** only when the agent touches files there; global `~/.config/devin/AGENTS.md`; also reads `~/.claude/CLAUDE.md` globally if present | Devin's own docs: prefer Skills over Rules explicitly | Not per-subagent, but Playbooks can chain (`--child-playbook-id`) | Playbooks act as a procedure gate |
| **Cursor** | `.cursor/rules/*.mdc` (current format) + `AGENTS.md` (root & subdirectories, read as fallback); legacy single-file `.cursorrules` still works but is deprecated | Precedence: Team Rules → Project Rules → User Rules, merged, earlier wins on conflict. `.mdc` frontmatter (`alwaysApply`, `globs`, `description`) controls four activation modes: always / auto-attached / agent-decided / manual `@mention` | Skills in `.cursor/skills/`; can also load Claude's Skills/plugins directly (treated as agent-decided) | Yes — subagents in `.cursor/agents/*.md`, isolated context, can run in parallel (Cursor 2.4+) | No dedicated plan-mode artifact; enforcement instead via Hooks (block risky ops before they run) |

Three details worth flagging because they're easy to get wrong: Claude Code only gained `AGENTS.md` support in spring 2026 and still treats `CLAUDE.md` as the richer format for anything Claude-specific — don't assume parity. On any machine running both Google's Gemini CLI and Antigravity CLI, both currently write to the same `~/.gemini/GEMINI.md` path, which silently pollutes one tool's context with the other's rules unless you separate them deliberately. And Cursor is the only tool here where the *scoped* rule (glob-matched or agent-decided) is the primary mechanism rather than an optional extra layered on top of one flat file — treating `.cursor/rules/` like a second `CLAUDE.md` and writing one giant always-apply rule defeats the entire point of the format.

## Mapping layers to mechanics, per tool

### Claude Code
- **Layer 1** — Keep `CLAUDE.md` content stable across a project so it doesn't need reprocessing every session; put task-specific instructions in Skills (`~/.claude/skills/`) instead of inline in `CLAUDE.md`, so they only enter context when matched. Assign subagents by tier: Haiku for test/log/doc-retrieval work, Sonnet as default, Opus reserved for architecture calls. Cap reasoning spend with `/effort` or `MAX_THINKING_TOKENS`.
- **Layer 2** — Write explicit compaction guidance into `CLAUDE.md` (what to keep, what to drop) so `/compact` doesn't guess. Treat `/clear` as the default when switching to an unrelated task, not just `/compact`. Audit MCP servers regularly — an idle server still costs prefix tokens every turn.
- **Layer 3** — Keep the SRP/coupling/file-size rule in the shared `AGENTS.md`, which Claude Code now reads alongside `CLAUDE.md`.

### Codex CLI
- **Layer 1** — `AGENTS.md` is native; use the directory-walk concatenation deliberately — universal rules at the project root, narrower rules in nested `AGENTS.md` files closer to the code they govern (Codex concatenates root-down, so nested files *add* rather than replace). Give read-only/mapping subagents a cheaper model tier (OpenAI's own example pairs a `code_mapper` subagent with a mini-tier model and a read-only sandbox) and reserve the full model for the agent that edits code. Set `model_reasoning_effort` to `low`/`minimal` by default — `xhigh` costs 3–5x more tokens and should be reserved for genuinely hard problems.
- **Layer 2** — Tune `model_auto_compact_token_limit` rather than accepting the default. Use `codex exec` for scripted/CI runs to skip TUI overhead. Keep a lean `--profile` (cheap model, low effort, read-only sandbox) separate from your interactive daily-driver profile.
- **Layer 3** — Same `AGENTS.md` Conventions section, whether at repo root or nested per-package.

### Antigravity CLI
- **Layer 1** — Keep `GEMINI.md` to Antigravity-only overrides; put shared, cross-tool rules in `~/.gemini/AGENTS.md` to sidestep the Gemini CLI path conflict. Skills in `~/.gemini/config/skills/` follow the same load-on-match principle as Claude/Codex. Route lightweight or parallel subagents (e.g. a browser-testing subagent) to a faster model tier via their YAML `model` field, reserving your primary tier for the main coding loop.
- **Layer 2** — Antigravity's Implementation Plan artifact is a built-in plan gate — explicitly ask for a plan first on non-trivial tasks so exploration and editing don't happen uncontrolled in the same pass. Use `PreToolUse`-style hooks to hard-block expensive or risky operations (e.g. a forced push) rather than relying on the model to self-police.
- **Layer 3** — Duplicate the Conventions section into `AGENTS.md` (shared) or `GEMINI.md` only if Antigravity-specific phrasing is genuinely needed.

### Devin CLI
- **Layer 1** — Devin's own documentation is explicit here: prefer Skills over Rules/`AGENTS.md` wherever possible, because Skills load only when relevant while Rules and `AGENTS.md` load into *every* session regardless. Keep `AGENTS.md` deliberately small and use it mainly to point at which Skill applies to which scenario. Rules below the project root are lazily discovered — only pulled into context when the agent actually touches files in that directory — so scope project-specific detail to the narrowest directory that needs it.
- **Layer 2** — Turn recurring multi-step workflows into Playbooks (`.devin.md` files with Procedure / Specifications / Advice / success criteria / guardrails) instead of re-explaining the same task in prose every time. This is Devin's core use case for general software engineering, not just documentation — dependency upgrades, ticket-to-PR, database migrations, and repeated scaffolding all fit the same pattern; a docs-build check is one narrow instance of it, not the norm. Devin CLI's built-in duplicate-prompt detection (hashes your last 50 prompts) catches accidental re-runs before they burn ACUs twice. Use `--json` plus a dedicated `--profile service` for CI-style automation.
- **Layer 3** — Deliver the Conventions content via `AGENTS.md` (auto-read), or promote it into Devin's cloud-side Knowledge if you want it to persist without being re-read from a file each session.

### Cursor
- **Layer 1** — This is the one tool where scoped loading is the *native* primitive rather than an add-on: `.mdc` rules carry `globs` and `description` frontmatter, so a rule for `src/api/**` or `drizzle/**` only enters context when the agent is actually touching those files, instead of sitting in every session's prefix like a flat file would. Use numbered filename prefixes (`000-project.mdc`, `100-typescript.mdc`, `200-api-security.mdc`...) to control concatenation order — earlier rules win on conflict. Delegate isolated or parallel work to subagents in `.cursor/agents/*.md` (review, verify, test personas), and reserve Skills (`.cursor/skills/`) for on-demand procedures — Cursor can even load Skills straight from `~/.claude/skills/` if you're already maintaining those for Claude Code.
- **Layer 2** — There's no dedicated plan-mode artifact like Antigravity's; the equivalent operational control is Hooks, which can hard-block an expensive or destructive action (a force-push, a migration) before it runs rather than relying on the model to self-police. Team Rules → Project Rules → User Rules precedence means org-wide guardrails should live at the team level so individual projects can't silently loosen them.
- **Layer 3** — Cursor's own guidance is explicit: put the broad, human-readable operating model (architecture map, ownership, "do not touch" zones — i.e. your Layer 3 conventions) in `AGENTS.md`, and reserve `.cursor/rules/` for instructions you want actively applied while the agent is editing or reviewing code. Don't duplicate one into the other.

## Recommended repo layout

```
your-repo/
├── AGENTS.md                   # canonical, cross-tool: conventions, commands, guardrails
├── CLAUDE.md                   # Claude-Code-only additions (compaction guidance, subagent routing)
├── GEMINI.md                   # Antigravity-only overrides (kept thin)
├── .codex/agents/               # Codex subagent definitions (model/sandbox per role)
├── .antigravity/agents/          # Antigravity subagent YAML definitions
├── .claude/skills/               # Claude Code skills (progressive disclosure)
├── .cursor/
│   ├── rules/
│   │   ├── 000-project.mdc      # thin, always-apply, points back to AGENTS.md
│   │   └── 200-high-risk-paths.mdc  # scoped, glob-matched, loads only near risky code
│   ├── agents/                   # Cursor subagent personas (review/verify/test)
│   └── skills/                   # Cursor skills (or point at .claude/skills/)
└── playbooks/
    ├── dependency-upgrade.devin.md   # general SDLC: incremental dep upgrades, PR per risk group
    └── hugo-docs-check.devin.md      # narrower example: docs build + link check
```

`AGENTS.md` is the only file all five tools read natively or near-natively. Everything else exists purely to hold one tool's extra, tool-specific capability — none of it should restate what's already in `AGENTS.md`. That's the drift-prevention mechanism: one canonical file for shared rules, thin or scoped tool-specific files layered on top.

## Setup checklist

- [ ] Write `AGENTS.md` first: conventions, build/test/lint commands, guardrails, a pointer to your skills index. Keep it lean — strip anything that reads like an auto-generated architecture overview or README duplication; agents can already read the README and discover file-level detail themselves.
- [ ] Add `CLAUDE.md` with Claude-specific additions only, plus a one-line pointer to `AGENTS.md`.
- [ ] Add `GEMINI.md` with Antigravity-only overrides; confirm it isn't also being loaded by a separate Gemini CLI install on the same machine.
- [ ] Confirm Devin's `read_config_from` setting (`~/.config/devin/config.json`) has `agents_standard: true` so it's actually reading your `AGENTS.md`.
- [ ] Move any repeatable multi-step workflow into a Skill (Claude/Codex/Antigravity/Cursor) or a Playbook (Devin) instead of a paragraph in a Rules file.
- [ ] In Cursor specifically, split any always-apply rule that's grown past a screen or two into scoped `.mdc` rules with real `globs` — an always-apply rule that's really only relevant to `src/api/**` is paying the always-loaded tax for no reason.
- [ ] Set per-subagent model tiers in each tool's subagent config — not just the primary session model.
- [ ] Re-audit all five tools' config quarterly. The biggest silent cost driver in these files isn't any single bad line — it's accumulated, never-pruned instructions nobody remembers adding.

## Closing

All five tools converge on the same underlying idea even though the file names and mechanisms differ: keep the always-loaded rules small, push everything conditional into something that loads on demand (a Skill, a Playbook, a scoped rule, a nested rules file), and let each tool's native subagent/model-routing mechanism decide *which* model tier actually reads what. `AGENTS.md` gives you one place to define that discipline once; the tool-specific layers — `CLAUDE.md`, `GEMINI.md`, Cursor's `.mdc` rules, Devin's Playbooks — just let each tool's extra capability sit on top without forcing you to maintain five divergent copies of the same rules. Cursor is the one exception worth remembering: its scoped, glob-matched rule is the actual mechanism, not a bonus — used well, it does more of Layer 1's work automatically than any flat file can.
