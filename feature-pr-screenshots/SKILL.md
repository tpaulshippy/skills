---
name: feature-pr-screenshots
description: Use when implementing a feature end-to-end and shipping it as a GitHub PR with UI screenshots attached via gh pr edit --attach (as PR assets, never committed), then babysitting reviews and CI to green.
---

# Feature PR with Screenshots

1. `git fetch origin && git worktree add ../<branch> -b <branch> origin/main` — implement there with tests; run tests + lint.
2. Screenshot the happy path in light mode and dark mode (plus error
   state if relevant). Save to the session temp dir or an excluded folder
   depending on access, never in the repo. Never `git add` screenshots.
3. Attach to the pull request description with clear before/after labels:

```bash
gh pr create --title "<title>" --body "<what + how to verify>"
gh pr edit <PR> --attach '<before.png>#Before' --attach '<after.png>#After'
```

4. Load the `review-babysit` skill via the skill tool and follow it — do not stop after attaching. Done only when checks are green and zero cubic threads remain unresolved. Re-attach shots if the UI changes. Never merge unless asked.
