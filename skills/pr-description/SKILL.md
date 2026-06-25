---
name: pr-description
description: Read the current branch diff against main and draft a PR title and body. Use when the user says /pr-description, "write the PR description", or "draft a PR for this branch".
---

# PR Description Writer

Generate a PR title and body from the actual diff — not from chat history.

## When to invoke

User says any of: `/pr-description`, "write the PR description", "draft a PR", "PR body for this branch".

## Steps

### 1. Gather diff context (parallel)
- `git rev-parse --abbrev-ref HEAD` — current branch
- `git log main..HEAD --oneline` — all commits on this branch
- `git diff main...HEAD --stat` — files changed and size
- `git diff main...HEAD` — full diff (read selectively if huge)

### 2. Read, don't summarize commits
Commit messages are hints, not truth. Read the actual diff to understand:
- What behavior changed (not what files changed).
- What the user-visible impact is.
- Whether tests, migrations, or config changed.

### 3. Title — under 70 chars
- Imperative mood ("Add X", "Fix Y", "Refactor Z").
- Name the *what*, not the *why*.
- No ticket prefix unless the repo's other PRs use one (check `gh pr list` for style).

### 4. Body — this exact structure

```markdown
## Summary
- <1–3 bullets — what changed and why, user-facing impact first>

## Changes
- <file or area>: <what changed>
- <file or area>: <what changed>

## Test plan
- [ ] <concrete check the reviewer can run>
- [ ] <concrete check the reviewer can run>

## Notes
<optional — migrations, follow-ups, things reviewer should look at carefully>
```

### 5. Output
Print the title and body in a code block ready to paste. Don't run `gh pr create` unless the user explicitly asks.

## Rules

- Don't invent changes that aren't in the diff.
- Don't list every file — group by area.
- Don't add "🤖 Generated with..." footer unless the user asks.
- If the diff has unrelated changes (unstaged refactors mixed with the feature), flag it and ask whether to split.
- Match the repo's existing PR style — skim `gh pr list --limit 5` and adapt tone.
