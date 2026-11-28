# Skills

Public opencode skills collection.

## Skills

- `review-babysit` — Drive a GitHub PR to zero actionable [cubic](https://cubic.dev) feedback (`cubic-dev-ai[bot]`): request review, address every comment, re-request, repeat. See `review-babysit/SKILL.md`.
- `feature-pr-screenshots` — Implement a feature, open a PR, attach UI screenshots with `gh pr edit --attach` (as PR assets, never committed), then babysit to green via `review-babysit`. See `feature-pr-screenshots/SKILL.md`.

## Usage

opencode auto-loads `**/SKILL.md`. To use from another repo, add to `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["../skills"]
  }
}
```

Or copy the skill folder into `.opencode/skills/`.
