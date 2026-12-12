# ToolTag Skills

A collection of Agent Skills for ToolTag tools and services. Each skill packages one
capability, lives in its own directory under `skills/`, and installs independently with the
[`skills`](https://skills.sh) CLI. `tooltag-cli` is the first entry; more will follow.

## Skills

| Skill | What it does |
| --- | --- |
| [`tooltag-cli`](skills/tooltag-cli/SKILL.md) | Teaches an agent to use the `tooltag` CLI for local JSON, diff, codec, hash, and timestamp work, plus opening data in ToolTag web tools. Checks that the CLI is installed and installs it when it is missing. |

Each row installs on its own: pass `--skill <name>` to pick one, or omit it to choose
interactively.

## Install

Requirements: Node.js >= 22.20 for the `skills` CLI itself; the `tooltag` CLI it installs
needs Node.js >= 18. macOS, Linux, and Windows are supported: the skill uses `install.sh` on
POSIX shells and `install.ps1` on PowerShell.

Preview the skills in this repository:

```bash
npx skills add tooltagcn/tooltag-skills --list
```

Install `tooltag-cli` globally for OpenCode:

```bash
npx skills add tooltagcn/tooltag-skills --skill tooltag-cli -g -a opencode
```

Variants:

```bash
# Project scope: committed with the project, shared with the team
npx skills add tooltagcn/tooltag-skills --skill tooltag-cli -a opencode

# Several agents at once
npx skills add tooltagcn/tooltag-skills --skill tooltag-cli -g -a opencode -a claude-code

# Copy files instead of symlinking
npx skills add tooltagcn/tooltag-skills --skill tooltag-cli -g -a opencode --copy
```

The CLI records installs in `skills-lock.json`. Update with `npx skills update`, remove with
`npx skills remove`.

## Install from a local checkout

```bash
npx skills add ./tooltag-skills --skill tooltag-cli -g -a opencode
```

## Layout

```text
skills/
└── tooltag-cli/
    └── SKILL.md
```

Keep `SKILL.md` at `skills/<name>/SKILL.md`: a root-level `SKILL.md` shadows everything
below it during discovery. Rules for adding a skill are in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
