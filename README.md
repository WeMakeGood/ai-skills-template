# {SKILL_NAME}

A Claude Code skill that {ONE_LINE_DESCRIPTION}.

Maintained by [Make Good](https://wemakegood.org).

---

## What this skill does

{Two or three paragraphs describing what the skill does. Drawn from or expanded on the SKILL.md frontmatter description. Focus on the user-visible behavior and the kind of input it expects.}

## When Claude Code activates this skill

Claude Code will load this skill when you say things like:

- "{Example trigger 1}"
- "{Example trigger 2}"
- "{Example trigger 3}"

{Optional: a sentence about automatic activation if relevant.}

## What you'll need

- {Input 1}
- {Input 2}
- {Optional input or context}

## Installation

### Option 1: Install via the Make Good aggregator plugin (recommended)

If you're using Claude Code with plugin support, install all Make Good skills at once:

```
/plugin install makegood-skills@makegood-skills
```

### Option 2: Install this skill directly (ZIP)

1. Download the latest `{skill-name}-<version>.zip` from the [Releases page](https://github.com/WeMakeGood/{skill-name}/releases).
2. Unzip it into your Claude Code skills directory:
   ```
   unzip {skill-name}-<version>.zip -d ~/.claude/skills/
   ```
3. Restart Claude Code (or reload skills) so the new skill is registered.

### Option 3: Clone for development

```
git clone https://github.com/WeMakeGood/{skill-name}.git ~/.claude/skills/{skill-name}
```

## What you'll get

{Description of the skill's output. If structural, show a directory tree. If a process, describe the deliverables.}

## How it works

{Optional: a phase or step table if the skill has a notable structure. Remove this section if the skill is single-step.}

## What's in this repo

- `SKILL.md` — the skill itself, loaded by Claude Code when activated
- `references/` — supporting documentation the skill consults at runtime *(if applicable)*
- `scripts/` — utility scripts the skill runs *(if applicable)*
- `templates/` — runtime templates the skill copies into output *(if applicable)*
- `examples/` — representative example output

## Tips

- {Practical guidance for users 1}
- {Practical guidance for users 2}

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).

## About Make Good

[Make Good](https://wemakegood.org) is a consultancy that partners with mission-driven organizations through new terrain — scaling, technology adoption, leadership transitions, strategic evolution. We publish our skills openly because the methodology is meant to be portable.

For other skills in this collection, see the [Make Good skills index](https://github.com/WeMakeGood/makegood-skills).
