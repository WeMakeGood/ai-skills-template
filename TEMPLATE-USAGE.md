# Using this template

This is a GitHub template repository for new Make Good skills. Each Make Good skill is its own repo, distributed as a ZIP via GitHub releases and aggregated into a single Claude Code plugin (`makegood-skills`).

## Creating a new skill repo

```
gh repo create WeMakeGood/<skill-name> --template WeMakeGood/ai-skills-template --public --clone
cd <skill-name>
```

## Files to fill in

After cloning, replace the placeholders in these files:

- **`SKILL.md`** — the actual skill. Replace the entire file with real content. The frontmatter `name:` must match the repo name; the `description:` is what Claude Code reads to decide whether to activate the skill.
- **`README.md`** — replace every `{PLACEHOLDER}` with skill-specific text. Update the Installation section's repo URL.
- **`CHANGELOG.md`** — replace `{skill-name}` in the comparison link. Add a real `[1.0.0]` (or whatever first version) section when ready to release.
- **`examples/README.md`** — describe what examples will or do live in this folder.

## Files that stay as-is

These are byte-identical across all skills and should not be edited unless you're updating the canonical template:

- `.gitignore`
- `.github/workflows/release.yml`
- `LICENSE`
- `CLAUDE.md` — instructions for Claude Code when editing the skill (not when invoking it)

## Cutting a release

```
git tag v1.0.0
git push origin v1.0.0
```

The release workflow will:
1. Build a ZIP named `<skill-name>-1.0.0.zip` containing the skill folder
2. Extract release notes from the matching `## [1.0.0]` section in `CHANGELOG.md`
3. Create a GitHub release with the ZIP attached

Users install by downloading the ZIP and unzipping into `~/.claude/skills/`.

## Optional folders to add

If the skill needs them, create at the repo root:

- `references/` — documentation the skill consults at runtime
- `scripts/` — utility scripts (Python or shell)
- `templates/` — files the skill copies into output

These are picked up automatically by the release workflow's rsync.
