# Dotfiles Installer

## Keeping main.rs in sync

This repo is a dotfiles installer. Files under `payload/`, `agent-instructions/`, and `agent-skills/` are installed to
the home directory via symlinks registered in `src/main.rs`. When you add, remove, rename, or move an installed source
file, you must update `src/main.rs` to match — otherwise the file won't actually be installed. Look at existing entries
in `main.rs` for the pattern.

## Migrating features in main.rs

Previous versions of this tool have been used to install symlinks, directories, etc. on real systems. When modifying
`src/main.rs`, always account for the old installation state that may exist on machines that ran a previous version.

Examples:

- **Moving a symlink destination** (PayloadSymlink or RawSymlink destination changes from Y to X): add a
  `DeleteSymlink::new("Y")` to clean up the old path.
- **Removing a symlink feature entirely**: replace it with a `DeleteSymlink::new(...)` for the old destination so it
  gets cleaned up.
- **Moving installed destinations between directories**: both add the new symlink at the new destination _and_ add a
  `DeleteSymlink` for the old destination. See the `delete-claude-agent-*` entries in `add_claude_features` for a real
  example of this pattern.
- **Moving only the repository source path**: keep the installed destination the same and update the `PayloadSymlink`
  source. The installer will repoint old repo-owned symlinks during the next install.
- **Replacing a symlinked config blob with in-place managed state**: teach the new feature how to recognize and migrate
  the old installer-owned symlink. Do not assume every former symlink should be deleted outright; some migrations, like
  `~/.claude/settings.json`, need to replace the symlink with a regular user-owned file and then manage only a subset of
  its contents.

The general rule: never assume a clean slate. If a path was previously installed, emit a removal feature for it.

## Agent Skills

Shared agent skills live in `agent-skills/`. When the user asks to view, modify, or discuss a skill, look there — not in
`~/.claude/skills/`, `~/.codex/skills/`, `~/.config/muse/skills/`, `~/.config/opencode/skills/`,
`~/.config/goose/skills/`, `~/.pi/agent/skills/`, `~/.omp/agent/skills/`, `~/.qwen/skills/`, `~/.gemini/config/skills/`,
or the old `payload/dot_claude/skills/` path.

Every skill is installed for all nine harnesses (Claude Code, Codex, Muse Code, OpenCode, Goose, Pi, Oh My Pi, Qwen
Code, Antigravity). When adding, renaming, or removing a skill, update the explicit Claude and Codex entries in
`src/main.rs` _and_ the `SHARED_AGENT_SKILLS` list that drives the Muse, OpenCode, Goose, Pi, omp, Qwen Code, and
Antigravity entries; the integration test that compares the installed sets will otherwise fail.

## Agent Instructions

Shared installed agent instructions live in `agent-instructions/`. When changing the shared agent instruction blob that
gets installed as `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`,
`~/.config/goose/AGENTS.md`, `~/.pi/agent/AGENTS.md`, `~/.omp/agent/AGENTS.md`, `~/.qwen/QWEN.md`, and
`~/.gemini/config/AGENTS.md`, edit `agent-instructions/AGENTS.md`, not the old `payload/dot_claude/CLAUDE.md` path. The
Goose one is a copy in a managed block, not a symlink (see `SPEC.md`), so it changes only when install runs again.

## Lore

The ./lore directory contains historical information about the project. Only use it for historical digging or when
requested. Current project behavior does not use or depend on it, and routine maintenance does not touch it.

## SPEC.md

Agents must conform to `SPEC.md`. If implementation and `SPEC.md` disagree, treat that as a bug or explicitly update
`SPEC.md` in the same change.

## Choosing `feat` vs `docs` for commit types

This repo is an installer — its product is the set of files it installs. Changes to installed artifacts (configs,
skills, shell scripts, etc.) are changes to what gets installed, even when those files happen to be markdown or prose.
Use `feat` or `fix` for those, not `docs`.

`docs` is for documentation _about this project itself_: the README, AGENTS.md/CLAUDE.md, code comments in `src/`, and
similar.

Skills (`agent-skills/`) are a common source of confusion because they look like documentation, but they are installed
artifacts — part of the product. Adding, removing, or changing a skill's behavior is `feat` (or `fix`).

## Commit messages and PR titles

All commit messages and PR titles must use Conventional Commit format: `<type>: <short summary>`

Allowed types: `feat`, `fix`, `docs`, `perf`, `refactor`, `style`, `test`, `chore`, `ci`, `revert`.

Append `!` after the type for breaking changes (e.g. `feat!: remove legacy endpoint`). Scope is optional.

Rules:

- The title describes _what_ the change does, focusing on the user-visible effect rather than implementation details. A
  bug fix that requires heavy refactoring is `fix`, not `refactor`. A new CLI flag is `feat`, not `chore`.
- The summary after the colon is lowercase, imperative mood, no trailing period.
- Keep the first line under 72 characters.

## Commit bodies and PR descriptions

The body/description covers the _why_ — context that cannot be inferred from the code or the title. Leave it empty only
when the title and diff really do say everything useful, such as a trivial one-line fix with no migration concern,
surprising constraint, or follow-up risk.

Write a body when there is non-obvious context a future reader would otherwise have to rediscover: why the change is
needed, what old state or upgrade path it preserves, why a boundary matters, what tradeoff was chosen, what is
intentionally omitted, or how a stacked PR depends on it. For large changes, a brief summary of _what_ is acceptable to
aid skimming, but the primary purpose is still the _why_.

Do not include "Generated with Claude Code" badges or similar attribution lines.

## Writing voice

Use the `scode-voice` skill when writing or editing any prose destined for files: documentation, READMEs, doc comments,
inline comments, commit messages, and PR descriptions. If the project's own AGENTS.md or CLAUDE.md specifies a different
voice or writing style, that takes precedence.

## Before finishing work

The following must all pass before creating a PR or claiming work is done:

- `dprint check`
- `cargo fmt --check`
- `cargo test`
- `cargo clippy -- -D warnings`
- when anything under `agent-skills/jjstack/` changed, its unit and end-to-end tests (see
  `agent-skills/jjstack/AGENTS.md`)
- when anything under `agent-skills/interactive-artifact/` changed, its unit and end-to-end tests (see
  `agent-skills/interactive-artifact/README.md`)

## Chores

Periodic maintenance for this repository. When asked to do the chores, work through every entry below and report which
ones produced a change, which were already current, and which could not be checked. Each chore that produces a change
gets its own PR.

NOTE: These are chores specific to this repository. They are separate from the generic dependency, dprint, and GitHub
Actions updates that the `scode-chores` skill runs, and that skill does not read this list.

### Keep model references current

Skills and shell aliases in this repo name specific models, and nothing updates those names when a provider ships a new
release. For each model line the repo names, find the newest release upstream and update every reference that is behind.
The lines are:

- GPT: sol, terra, luna, astra.
- Claude: haiku, sonnet, opus, fable.
- Muse: muse-spark.
- Gemini: neon, argon, hydrogen, flash.
- GLM: glm-flash.
- Grok: grok.

Search `agent-skills/` and `payload/` for the current names; `lore/` is history and is not updated. The places known to
carry model names are the `scode-model-routing` tables (`SKILL.md`, `inventory.md`, and the eval tables in its
`AGENTS.md`), the `scode-harness-shellout` harness files (the codex launch template and its list of current ids, the
claude alias list, the muse and opencode model ids, the agy model ids with their effort levels, and the grok model ids),
the agy and grok eval cases in `scode-harness-shellout/AGENTS.md`, the `scode-build-goal` review defaults in `SKILL.md`
and `SPEC.md`, the example run name in `scode-agent-delegation`, the eval table in `scode-galaxy-brain/AGENTS.md`, the
`scode-shepherd` worker and reviewer defaults (in `scripts/shepherd`, `SKILL.md`, `SPEC.md`, and the smoke run in
`AGENTS.md`) and its list of current ids in `SKILL.md`, and the codex launchers in `payload/shellrc`.

The work differs by family. GPT, Muse, Gemini, GLM, and Grok ids are passed to their CLIs literally, so a stale one
keeps launching the old model, and bumping the id is the fix. Claude models are named everywhere by their plain harness
alias (`haiku`, `sonnet`, `opus`, `fable`), which is also what gets passed at launch and already follows the newest
release. For Claude, confirm each alias still resolves to the newest release of its line (a hello-world through `claude
-p --output-format json` reports the concrete model under `modelUsage`). If an alias lags the newest release, report it
rather than pinning a versioned id in its place. Replace any versioned Claude name that has crept into a table or label
with the plain alias. The deliberate versioned names in `scode-model-routing` stay as they are: the full ids in its
launch paragraph, the former-label lists in its `SKILL.md` and `SPEC.md`, and the eval rows that exercise them. So do
the Claude ids in the agy harness file, because `agy` takes only versioned ids and has no plain alias.

Before switching a literal id, launch a hello-world through the CLI that will use it (for GPT, `codex exec` through the
configured provider; for Gemini, `agy` after checking `agy models`; for Grok, `grok` after checking `grok models`) and
confirm it answers on the new model; a model the local proxy does not serve yet stays on the old id until it does. A
version bump keeps the model's existing placements in the routing tables; recalibrating them is separate work.
