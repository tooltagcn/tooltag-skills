# ToolTag Skills — agent guidelines

This repository collects agent skills for ToolTag. Skills are plain directories that the
[`skills`](https://skills.sh) CLI discovers and installs; there is no custom installer in
this repository.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Use lowercase, hyphen-separated names. The directory name and the frontmatter `name`
   must match.
3. Frontmatter contains only `name` and `description`. Do not add vendor-specific fields;
   the same file must load in OpenCode, Claude Code, Codex, and the other agents that the
   `skills` CLI supports.
4. Write the description as a trigger: what the skill does **and** when to use it, with the
   words a user is likely to type. Keep the body English.
5. Keep `SKILL.md` focused. For CLI-backed skills, document the command map and the
   install-check step, then defer to the tool's own machine-readable help
   (for example `tooltag help --json --lang en`) instead of duplicating full manuals.
6. Never commit a root-level `SKILL.md`; it shadows every skill under `skills/` during
   discovery.

## Optional files

A skill may add `references/`, `scripts/`, or `assets/` next to `SKILL.md`. Keep files under
the limits enforced by the `skills` CLI (2 MB per file, 25 MB extracted per skill).

## Verify before committing

```bash
# Discovery should list every skill in the repository
npx skills add ./ --list

# Then read the skill as an agent would and follow its own steps once
```

If a skill installs an external tool, run that skill's install check on a clean shell so the
"not installed" path is exercised too.

## Commit style

Conventional commits, matching the sibling `tooltag-cli` repository:

```text
feat(tooltag-cli): add JSON and hash recipes
docs(readme): document global install
chore: ignore lock files
```

Update the skill table in `README.md` whenever a skill is added or renamed.
