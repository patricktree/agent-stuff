# agent-stuff

Universal configuration for AI coding agents — one source of truth for instructions, skills, and prompt templates, distributed to every agent tool.

## Problem

Multiple AI coding agents (Claude Code, Codex, pi, GitHub Copilot) each look for instructions, skills, and prompt templates in their own directory under `~/` (`.claude/`, `.codex/`, `.pi/`, `.github/`). Maintaining identical configuration across all of them by hand is tedious and error-prone.

## Solution

This repo is the **single source of truth** for universal (platform-agnostic) agent instructions, skills, and prompt templates. Device-specific content lives in separate repos (e.g. `agent-stuff-device-macbook`, `agent-stuff-device-rpi`) and are passed to the sync script as arguments.

The `~/.agents/` directory is the **central hub** on each machine — also a git repo to back up what's actually installed.

### Directory structure after sync

```text
~/
├── workspace/
│   ├── agent-stuff/                  # ← this repo (universal)
│   │   ├── AGENTS.template.md        # shared agent instructions (source of truth)
│   │   ├── sync-with-agents.sh       # accepts device-specific repos as arguments
│   │   ├── skills/
│   │   │   ├── universal-skill-1/
│   │   │   │   └── SKILL.md
│   │   │   └── universal-skill-2/
│   │   │       └── SKILL.md
│   │   └── prompts/                  # canonical prompt templates (1-based args)
│   │       ├── explore.md
│   │       ├── read-deep.md
│   │       └── ...
│   │
│   └── agent-stuff-device-macbook/   # device-specific repo (macOS)
│       ├── AGENTS.template.md        # optional platform-specific additions
│       ├── skills/
│       │   └── macos-only-skill/
│       │       └── SKILL.md
│       └── prompts/                  # optional device-specific templates
│           └── ...
│
├── .agents/                          # central hub (git repo for backup)
│   ├── AGENTS.md                     # copied from template(s)
│   ├── .skill-lock.json              # skills CLI lock: source repo and commit of every skill
│   └── skills/                       # merged reusable skills only, all real directories
│       ├── third-party-skill/        # installed independently via the skills CLI
│       │   └── SKILL.md
│       ├── universal-skill-1/        # installed via the skills CLI from patricktree/agent-stuff
│       ├── universal-skill-2/
│       └── macos-only-skill/         # installed via the skills CLI from patricktree/agent-stuff-device-macbook
│
├── .claude/
│   ├── CLAUDE.md                     # copied from template(s)
│   └── skills/                       # real dir: individual skill symlinks + prompt template skills
│       ├── .sync-managed-prompts     # manifest of managed prompt template skills
│       ├── universal-skill-1 ------> ~/.agents/skills/universal-skill-1
│       ├── universal-skill-2 ------> ~/.agents/skills/universal-skill-2
│       ├── macos-only-skill -------> ~/.agents/skills/macos-only-skill
│       ├── explore/                  # prompt template → skill (created by sync)
│       │   └── SKILL.md             #   disable-model-invocation: true, 0-based args
│       └── rams/
│           └── SKILL.md
│
├── .codex/
│   ├── AGENTS.md                     # copied from template(s)
│   └── skills/                       # regular skill symlinks + prompt adapters
│       └── explore/
│           ├── SKILL.md
│           └── agents/openai.yaml    # allow_implicit_invocation: false
│
├── .copilot/
│   └── skills/                       # personal prompt adapters
│       └── explore/
│           └── SKILL.md              # disable-model-invocation: true
│
├── .github/
│   ├── AGENTS.md                     # copied from template(s)
│   └── skills/                       # regular skill symlinks + prompt adapters
│       ├── universal-skill-1 ------> ~/.agents/skills/universal-skill-1
│       └── explore/
│           └── SKILL.md              # disable-model-invocation: true
│
├── .gemini/
│   ├── AGENTS.md
│   └── commands/                     # strict manual-only prompt adapters
│       ├── .sync-managed-prompts
│       └── explore.toml
│
└── .pi/
    └── agent/
        ├── AGENTS.md                 # copied from template(s)
        └── prompts/                  # copied from prompts/ (as-is, 1-based)
            ├── .sync-managed-prompts
            ├── explore.md
            └── ...
```

## How it works

### Skills: installed into a central hub, linked into each agent

1. **Skills → central hub, installed explicitly.**
   The sync script installs no skills. Every skill in `~/.agents/skills/`, custom or third-party, is installed by hand with the [skills CLI](https://github.com/vercel-labs/skills) from its GitHub repository, as a real directory pinned to a commit in `~/.agents/.skill-lock.json`. That lock file is therefore the list of global skills. A skill in this repo's `skills/` is not global until it is installed; projects that need it can vendor it instead (see [Using a skill globally or in projects](#using-a-skill-globally-or-in-projects)).

2. **Central hub → agent directories.**
   Each agent gets a **real** `skills/` directory containing **individual symlinks** to each skill in `~/.agents/skills/`. This avoids a directory-level symlink, keeping the central hub clean and allowing agent-specific additions (like Claude Code's prompt template skills) without polluting other agents.

### Prompt templates: generated through agent-specific adapters

Prompt templates are synced differently to each tool because of format differences:

**Pi** — Templates are **copied** as-is to `~/.pi/agent/prompts/`, preserving the canonical 1-based argument syntax.

**Claude Code** — Each template becomes a **skill directory** (`name/SKILL.md`) in `~/.claude/skills/`, alongside the regular skill symlinks. The sync script transforms each template:

| Transformation | Example |
| --- | --- |
| Wrap in `name/SKILL.md` directory structure | `explore.md` → `explore/SKILL.md` |
| Add `disable-model-invocation: true` to frontmatter | User-only invocation via `/name` |
| Shift positional args from 1-based to 0-based | `$1` → `$0`, `$2` → `$1` |
| Render Pi argument slices as instructions over `$ARGUMENTS` | `${@:2}` → arguments starting at position 2 |
| Replace `$@` with `$ARGUMENTS` | Pi alias → Claude Code equivalent |

**GitHub Copilot** — Each template becomes a user-invocable personal skill in `~/.copilot/skills/`, with a mirror in `~/.github/skills/` for the existing GitHub-agent setup. `disable-model-invocation: true` prevents automatic loading, while trailing command text supplies invocation context.

**Codex** — Each template becomes a skill in `~/.codex/skills/`. Its `agents/openai.yaml` sets `policy.allow_implicit_invocation: false`, so the prompt is available through an explicit `$name` mention without implicit matching.

**Gemini CLI** — Each template becomes a native TOML command in `~/.gemini/commands/`. This preserves strict manual-only behavior because Gemini does not honor skill invocation-policy fields.

A `.sync-managed-prompts` manifest in each target tracks which files or directories are managed, enabling stale cleanup when templates are removed from the source. An unmanaged skill or Gemini command with the same name causes the sync to stop instead of overwriting it.

### Instructions: copied with renaming

The instructions file (`AGENTS.template.md`) is **copied** (not symlinked) into each agent directory because some agents expect a specific filename (`CLAUDE.md` for Claude Code, `AGENTS.md` for the others). If a device-specific repo also has an `AGENTS.template.md`, its contents are appended.

## Usage

Run the sync script after changing `AGENTS.template.md` or prompt templates, and after installing or removing a global skill (it links the skills in `~/.agents/skills/` into each agent):

```sh
# Universal only
./sync-with-agents.sh

# Universal + device-specific
./sync-with-agents.sh ~/workspace/agent-stuff-device-macbook
```

The script is idempotent — safe to run repeatedly.

## Prompt template format

Prompt templates are Markdown files invoked explicitly in each agent. The canonical format **always** includes YAML frontmatter and uses **Pi's 1-based** positional argument syntax:

```markdown
---
description: Short description shown in autocomplete
---

Template body with $1 positional arguments and $@ for all args...
```

Supported argument syntax in canonical format: `$1`, `$2`, `$@` / `$ARGUMENTS`, `${@:N}`, `${@:N:L}`.

The sync script adapts invocation policy and arguments for each target. Prefer `$ARGUMENTS` when a prompt can consume the invocation as one value; positional syntax requires the generated Copilot, Codex, and Gemini adapters to explain how the model should parse the supplied input.

## Adding a skill

1. Create a new directory under `skills/` (here or in a device-specific repo) with a `SKILL.md` inside it.
2. Commit and push; the skills CLI installs from GitHub.
3. Install it globally or into projects, as described next.

## Using a skill globally or in projects

- **Globally** (this machine, every project): run `pnpm dlx skills add patricktree/<repo> --global --agent codex --skill <name>`, then `./sync-with-agents.sh` (with any device-specific repo arguments). `--agent codex` installs into the universal `~/.agents/skills/` only; the sync links it into every agent.
- **In a project** (every collaborator and cloud session working on it): in the project, run `pnpm dlx skills add patricktree/<repo> --agent claude-code codex --skill <name>` and commit `.agents/skills/`, `.claude/skills/`, and `skills-lock.json`.
- **Move a global skill into projects:** install it into each project, then run `pnpm dlx skills remove <name> --global` and the sync.
- **Ship a change:** after changing a skill and pushing, run `pnpm dlx skills update --global` for global installs, or `pnpm dlx skills update --project` in each project that vendors it.

## Adding a universal prompt template

1. Create a new `.md` file under `prompts/` with YAML frontmatter containing `description`.
2. Use 1-based positional args (`$1`, `$2`) in the canonical format.
3. Run `./sync-with-agents.sh` (with any device-specific repo arguments).

## Adding a device-specific prompt template

1. Create the prompt `.md` file in the device-specific repo.
2. Run `./sync-with-agents.sh ~/workspace/<device-repo>`.

## Adding a third-party skill

Same as for an own skill: install it [globally or in projects](#using-a-skill-globally-or-in-projects), with its `<owner>/<repo>` instead of `patricktree/<repo>`.

## Adding a third-party prompt template

Place the artifact directly in the target agent's prompt, command, or skills directory. Files and directories not listed in `.sync-managed-prompts` are left untouched by the sync script.
