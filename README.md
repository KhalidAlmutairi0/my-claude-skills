# my-claude-skills

A collection of Claude Code skills tuned for my workflows: RFP deck review, pre-commit checks, PR description writing, and Next.js API route debugging.

## Install

Install a single skill:

```bash
npx skills add https://github.com/<YOUR_GITHUB_USERNAME>/my-claude-skills --skill rfp-deck-review
```

Or clone all skills manually:

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/my-claude-skills.git
cp -r my-claude-skills/skills/* ~/.claude/skills/
```

After installing, restart Claude Code so the harness picks up the new skills.

## Skills

| Skill | Invoke | What it does |
|---|---|---|
| [`rfp-deck-review`](skills/rfp-deck-review/SKILL.md) | `/rfp-deck-review` | Pre-ship QA on a generated RFP deck — phase alignment, source attribution, language, confidence map |
| [`pre-commit-check`](skills/pre-commit-check/SKILL.md) | `/pre-commit-check` | Lint + typecheck + tests on the current diff, with a ready / not-ready verdict |
| [`pr-description`](skills/pr-description/SKILL.md) | `/pr-description` | Reads `git diff main...HEAD` and drafts a PR title + structured body |
| [`debug-api-route`](skills/debug-api-route/SKILL.md) | `/debug-api-route` | Reproduce → isolate layer → name root cause → fix, for Next.js App Router APIs |

## Repo layout

```
my-claude-skills/
├── README.md
└── skills/
    ├── rfp-deck-review/
    │   └── SKILL.md
    ├── pre-commit-check/
    │   └── SKILL.md
    ├── pr-description/
    │   └── SKILL.md
    └── debug-api-route/
        └── SKILL.md
```

Each skill is a folder containing a `SKILL.md` with YAML frontmatter (`name`, `description`) followed by the skill's instructions. This is the standard layout that `npx skills add` and most community skill installers expect.

## Add a new skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Add frontmatter:
   ```yaml
   ---
   name: skill-name
   description: One-line trigger description — what the skill does and when Claude should invoke it.
   ---
   ```
3. Write the skill body: when to invoke, inputs, steps, output format, rules.
4. Commit and push.

## License

MIT
