---
name: review-babysit
description: Use when asked to request a code review on a GitHub pull request, babysit a PR, address cubic (cubic-dev-ai) review comments, or loop on feedback until clean.
---

# cubic Review Babysit

Drive a GitHub PR to zero actionable cubic feedback: wait for the automatic
review, address every comment in the PR's worktree, push, wait again, repeat.
Manual `@cubic-dev-ai` comments are a last resort, not part of the loop.

The reviewer is the `cubic-dev-ai` GitHub App, which posts as
`cubic-dev-ai[bot]`. Docs: https://docs.cubic.dev.

## 1. Review triggers (automatic by default; manual when incremental is off)

Manual trigger commands — last resort when automatic review is on (section
7A), required every cycle when `reviews.incremental_commits` is off (section
7B):

```bash
gh pr comment <PR> --body "@cubic-dev-ai review this PR"      # full review
gh pr comment <PR> --body "@cubic-dev-ai incremental review"  # since last completed review
# equivalent: "@cubic-dev-ai review changes since the last review"
```

- A new PR is reviewed automatically within minutes, and later pushes are
  re-reviewed automatically while `reviews.incremental_commits` is on (default
  `true`). Do not trigger a review for commits you pushed — wait for the
  automatic one.
- **NEVER post `@cubic-dev-ai incremental review` after your own push while
  automatic review is on.** The push already queued an automatic incremental
  run covering those exact commits. A manual incremental posted on top either
  races it or lands when HEAD already equals the last reviewed commit, and
  cubic replies `There are no new changes to review since the last completed
  review.` — exactly the wasted comment in the screenshot. If you see that
  reply, you triggered unnecessarily: do not retry, just wait for the next
  push's automatic run.
- **One run per PR at a time.** If you post any `@cubic-dev-ai` comment while
  a run is still `in_progress`/`queued`, cubic replies `A review is already in
  progress. Try again after it finishes.` and starts nothing. Before even
  considering a last-resort manual trigger (section 7), poll the HEAD check
  runs (section 2): if any cubic check has `status` `queued` or `in_progress`,
  wait — do not comment. If you already got this reply, do not retry on a
  timer: poll until that check is `completed`, then re-evaluate against the
  last-resort criteria. Most sightings of this reply mean the push-triggered
  automatic run was still working, not a stuck review.
- `@cubic-dev-ai` on its own means a full review; `@cubic` works as a tag too.
  GitHub's @ mention autocomplete will not list it (Apps are excluded), so
  type the mention by hand — which is what `gh pr comment` does for you.
- Incremental covers only the changes since cubic's last completed review. If
  cubic cannot establish a safe range (force-push with renames or binary
  changes, no completed baseline) it explains why and does NOT fall back to a
  full review — ask for `review this PR` explicitly.
- Automatic review is skipped when the PR is a draft
  (`reviews.check_drafts: false` by default), reviews are disabled for the
  repo (`reviews.enabled: false`), or the PR matches an ignore pattern
  (`reviews.ignore.head_branches` / `reviews.ignore.base_branches` /
  `reviews.ignore.pr_labels` / `reviews.ignore.pr_titles` /
  `reviews.ignore.max_changed_lines` in `cubic.yaml` or the dashboard). A manual
  request still reviews all of those; only file ignores
  (`reviews.ignore.files`) also apply to manual reviews.
- `reviews.incremental_commits` (default `true`) re-reviews new pushes to open
  PRs. With it off, trigger every cycle yourself — except cubic still reviews
  its own fix pushes while auto-fix is on (those count reviewed lines), and
  manual `incremental review` works with either value.
- Extra guidance in the same comment applies to that run only:
  `@cubic-dev-ai rerun and focus on auth edge cases`,
  `@cubic-dev-ai review this and use <docs-url>`. Durable guidance belongs in
  `cubic.yaml` (`reviews.custom_instructions`, `reviews.custom_rules`) or the
  dashboard, not in a babysit comment.
- Past ~50,000 reviewable changed lines cubic cannot review the PR at all and
  replies with the line count and the largest files. No trigger gets past that:
  ignore generated/fixture files or split the PR. Docs detail: blank/absent
  `reviews.ignore.max_changed_lines` means the 50,000 default; values up to
  2,147,483,647 are stored but the effective ceiling stays 50,000. File
  patterns ending in `/` behave as `dir/**`, are relative to the repo root,
  do not match dotfiles unless explicit, and `linguist-generated=true` files
  in `.gitattributes` are skipped entirely.
- `@cubic-dev-ai ultrareview` is a deeper multi-pass review (usually ~9
  minutes; settings page describes it as a deep ~30-minute pass) billed at 3x
  the reviewed-line rate. Mode must be Manual (default) or Automatic
  (`reviews.ultrareview`); Automatic adds file rules and a risk policy but
  auto-triggers only fire on open/ready, never per push. Save it for the final
  high-risk pass, not every cycle.
- **Never ask cubic to fix anything.** "Fix with cubic" or
  `@cubic-dev-ai fix this` makes cubic push its own commits to the PR branch
  (or open a fix PR). This skill does the fixing, in the worktree, with tests.
- Budget: usage is metered in reviewed lines per billing period. Read section 6
  before putting full reviews in a loop. cubic posts its own nudge once it
  notices the pattern — *"You've manually re-run cubic several times on this
  PR. Each manual re-review checks the full PR again and counts toward your
  usage quota. To preserve your usage limits, we recommend letting cubic
  automatically review new commits."* Treat that comment as a hard stop
  against further triggers: let the automatic incremental review land, and use
  the CLI (section 4, unmetered) for any remaining rechecking.

## 2. Poll for feedback (check run first, reviews second)

The cubic **check run on HEAD is the source of truth** for every push — not
the reviews list:

```bash
HEAD=$(gh pr view <PR> --json headRefOid -q .headRefOid)
gh api repos/{owner}/{repo}/commits/$HEAD/check-runs \
  --jq '.check_runs[] | select(.name | test("cubic"))
        | {name, status, conclusion, started: .started_at,
           completed: .completed_at, title: .output.title,
           summary: .output.summary}'
```

- A completed `success` check with a summary like `0 issues found across
  2 files (changes from recent commits)` **is the clean incremental verdict.**
  cubic posts NO new summary review and NO new inline comments in that case
  (verified on `tpaulshippy/app-builder#38` and `#36`: fix pushes got a
  passing check, zero new reviews). Do not keep waiting for a review whose
  `commit_id` equals HEAD — it will never come. Do not post a manual trigger
  to "confirm" it — that is what produces the `There are no new changes to
  review` reply.
- A `status` of `queued` or `in_progress` means the push-triggered run is
  still working — wait and re-poll every 30–60s. Posting any `@cubic-dev-ai`
  comment in this state is what produces the `A review is already in progress`
  reply. Only judge stalled runs after ~10 minutes with no status change
  (normal runs finish in minutes, `ultrareview` ~30 min): then use the
  **Cancel AI review** button in the Checks UI and re-evaluate, rather than
  stacking another comment.
- A summary like `Found 5 issues across 2 files` means findings were posted —
  only then read the newest cubic review and the inline comments:

```bash
# newest cubic review: verdict, commit, full summary body
gh api repos/{owner}/{repo}/pulls/<PR>/reviews \
  --jq '[.[] | select(.user.login == "cubic-dev-ai[bot]")] | last
        | {state, commit: .commit_id[0:7], submitted: .submitted_at,
           headline: (.body | split("\n")[0]), body}'

# inline comments (path/line/context) and the PR conversation
gh api repos/{owner}/{repo}/pulls/<PR>/comments \
  --jq '[.[] | {user: .user.login, created: .created_at, path, line, body: .body[0:800]}]'
gh api repos/{owner}/{repo}/issues/<PR>/comments \
  --jq '[.[] | {user: .user.login, created: .created_at, body: .body[0:300]}]'
```

The summary body embeds a ready-made work list inside a `<details>` block
titled "Prompt for AI agents (unresolved issues)":

````bash
gh api repos/{owner}/{repo}/pulls/<PR>/reviews \
  --jq '[.[] | select(.user.login == "cubic-dev-ai[bot]")] | last
        | .body | split("```text")[1] | split("```")[0]'
````

It reads as `<file name="..."><violation number="1" location="path:line">P2:
text</violation></file>`. Treat that block as the authoritative work list; the
inline comments carry the same findings plus code context.

- cubic posts a summary review plus inline comments only when a run has
  findings worth reporting. A clean incremental run is check-only: no new
  review, no new comments. So read `last` for the verdict only when the HEAD
  check says issues were found. Verdict headlines look like `N issues found
  across M files`, `0 issues found`, or `All reported issues were
  addressed`. The `(changes from recent commits)` marker for incremental runs
  appears in the check-run summary; a 1–5 merge-confidence score is added only
  when merge confidence is enabled (disabled by default) — it updates as
  issues are addressed and is removed when all are addressed.
- **Staleness:** a review whose `commit_id` is older than HEAD is superseded —
  but a superseded review plus a passing cubic check on HEAD means the new
  code is clean, not that a review is missing. Judge pushes by the HEAD check
  run (section above), not by waiting for a review on HEAD. Do not post a
  manual trigger to "freshen" a stale review while automatic review is on;
  polling the check is the freshen step.
- GitHub re-anchors still-valid old comments onto HEAD after a push (same
  `created_at`, same cubic `review-run` id, `isOutdated: false`). A familiar
  comment showing HEAD's SHA is NOT a new finding on your new commits — check
  `created_at` and the `<!-- cubic:review-run=... -->` marker before treating
  anything as new. Truly new findings arrive with a new `review-run` id and a
  `Found N issues` check summary.
- Unresolved threads are the real backlog. cubic auto-resolves threads it
  detects as addressed (`reviews.resolve_threads_when_addressed`, default on)
  and incremental reviews post only new issues instead of repeating old ones:

```bash
gh api graphql -f query='
  query($owner:String!,$repo:String!,$pr:Int!){
    repository(owner:$owner,name:$repo){
      pullRequest(number:$pr){
        reviewThreads(first:100){
          nodes{ isResolved isOutdated
            comments(first:1){ nodes{ path line author{login} body } } } } } } }' \
  -F owner={owner} -F repo={repo} -F pr=<PR> \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[]
        | select(.isResolved == false)
        | select(.comments.nodes[0].author.login | test("^cubic"))
        | {path: .comments.nodes[0].path, line: .comments.nodes[0].line,
           outdated: .isOutdated, body: .comments.nodes[0].body[0:400]}'
```

- The GraphQL author login is `cubic-dev-ai`, while REST (`reviews`,
  `pulls/comments`) reports `cubic-dev-ai[bot]`. Match `^cubic` rather than one
  exact string.
- Inline comment bodies open with a hidden
  `<!-- metadata:{"confidence":N} -->` line (observed in the wild, not
  documented — do not cite a scale) before the
  `P0:`/`P1:`-prefixed finding. Strip it before quoting a comment back.
- To stop an in-flight run, use the **Cancel AI review** button in the Checks
  UI. Canceled and failed runs consume no reviewed lines.

## 3. Address each comment

- Work ONLY in the PR's separate worktree/branch, never on main.
- Fix the code and add/extend regression tests for every actionable item.
- Reject with reasons in-thread (`POST /repos/{owner}/{repo}/pulls/<PR>/comments/<id>/replies`):
  name the precedent or the incommensurable trade-off. Feedback addressed to
  cubic can become a persistent learning, so state the rule, not just the
  outcome — "done" or "thanks" is discarded. Every rejected item stays open,
  so reply and then resolve the thread yourself.
- Priorities run P0 (highest) to P3. By default every open issue blocks
  auto-approval; only when `Allow open issues` is configured do lower
  priorities become non-blocking (selecting a priority includes every lower
  one). So read P3 as advisory only under such a policy — otherwise push back
  on it explicitly rather than silently leaving it unaddressed.
- Run the affected test files plus lint; run the repo's migration/model
  consistency check if models changed. Commit, push, then reply to each thread
  summarizing the fix and the test that now covers it.

## 4. Local loop with the cubic CLI (unmetered — required when auto-incremental is off)

```bash
curl -fsSL https://cubic.dev/install | bash   # macOS/Linux; npx @cubic-dev-ai/cli install -g on Windows
cubic                                       # first run signs in via browser
```

```bash
cubic review                          # uncommitted changes
cubic review -b                       # branch vs auto-detected base
cubic review --base main --prompt "focus on the auth changes"
cubic review --json | jq '.issues[]' # machine-readable; exits 1 when it finds issues
```

- When `reviews.incremental_commits` is off (quota-conservation mode, e.g.
  cubic warns you are near 100% of reviewed lines), this is the inner loop:
  fix in the worktree, run `cubic review` until clean, run tests/lint, then
  push and request ONE manual `incremental review`. CLI findings are cheap;
  GitHub reviews are metered — never skip the CLI pass when every line counts.
- Use it for the inner fix/recheck loop: it is fast, it loads the same
  `cubic.yaml`, custom agents and learnings as the GitHub review, and
  **CLI/local reviews do not draw from the reviewed-line pool**. The GitHub
  review uses a different model and pipeline, so it stays the final pass.
- `cubic review --json` also reports `repository_context` (settings, custom
  agents, learnings actually loaded) — worth checking when a finding looks
  like it ignored repo config.
- Optional stronger models: `cubic auth connect codex` or
  `cubic auth connect claude-code` reuses your ChatGPT/Claude subscription
  instead of cubic's included model. Headless and CI runs need a personal
  `CUBIC_API_KEY` (`cbk_...`) instead of the browser flow (CI key needs CLI
  v1.12+; headless `repository_context` needs v1.14+).

## 5. Keep CI checks green

Poll checks on every push — review feedback is not the only gate:

```bash
gh pr checks <PR>
```

- On any failure, fetch the failed job log and fix in the worktree:
  `gh run view <RUN_ID> --job <JOB_ID> --log-failed`, grepping past the
  runner preamble for `FAILED`, `ERROR`, or assertion lines.
- If the PR is behind main, has merge conflicts, or CI fails on merge-related
  causes: `git fetch origin && git merge origin/main` in the worktree,
  resolve, re-run affected suites + lint, push.
- Re-run the affected suites + lint locally, commit, push, and confirm
  `gh pr checks` goes green before asking for re-review.

## 6. Cost and limits

Metered in **reviewed lines**: changed lines cubic actually reviewed in
completed PR reviews. Only diff lines count — surrounding context it reads is
free, and generated files, binaries, vendored code and ignored paths are
discounted automatically.

| Plan | Reviewed lines per seat per billing period |
| --- | --- |
| Trial | 20,000 |
| Team | 40,000 |
| Pro | 80,000 |
| Max | 160,000 |

- Free plan: 20 AI reviews per month, shared across the repos of your GitHub
  org, resetting monthly on your own reset date (see Settings → Billing).
  Review comments show what remains.
- Public repos use a separate public fair-use pool for open-source work, not
  normal OSS maintenance. On paid plans, public PRs from workspace members
  count toward the team allowance; only external contributors use the separate
  public allowance. Unpaid public repos use the public fair-use pool instead of
  the free-plan review count. If an open-source project is
  blocked wrongly, email contact@cubic.dev with org, repo, and PR link.
- On paid plans every active seat adds to one team-wide pool. Check
  **Settings → Usage** for the reset date and a breakdown by review type and
  repository; the quota resets with the billing period, not a rolling window.
- Full reruns re-count the same lines; incremental reviews count only new
  changes; Ultrareviews count 3x; canceled, failed, and merge-before-finish
  runs count nothing. A manual request is never free: a repeated
  `review this PR` pays for the whole PR again, and cubic warns about this once
  it sees a manual re-review pattern on one PR.
- Every review is capped at 50,000 reviewable lines.
  `reviews.ignore.max_changed_lines` only lowers the automatic trigger, never
  the ceiling.
- Flex capacity buys 10,000 extra lines for $20, only when a review would
  otherwise pause, bounded by the monthly spend limit in
  **Settings → Billing** (breakdown in **Settings → Usage**).
- Cut usage instead: ignore generated/test/fixture files, turn off automatic
  incremental reviews, and use the CLI while iterating. Nonprofits and schools
  get 50% off — ask support.

## 7. Push, wait, and loop

### A. Automatic incremental on (default) — no re-request

- **After every push, do nothing but poll the cubic check on HEAD**
  (section 2). The push-triggered incremental costs only the new lines and
  the check starts within a minute, completing in a few minutes. A
  `completed/success` check is the verdict — a clean one posts no review at
  all, and that silence is the pass signal, not a missing review. Wait at
  least 5 minutes before even considering that automatic review "did not
  run". Posting any `@cubic-dev-ai` comment during this window is what
  produces the `A review is already in progress` or `There are no new changes
  to review` replies — never do it.
- **Check addressed footers before even considering a trigger.** Cubic
  auto-edits its inline comments to append `✅ Addressed in [<SHA>]`
  (`reviews.resolve_threads_when_addressed`, default on) without a new
  review or check-run — verified on `tpaulshippy/keep-cooking#66`, where
  all 55 comments gained the footer within ~2 min of the fix push while
  no cubic check existed on HEAD. Before any manual trigger, run:
  ```bash
  HEAD=$(gh pr view <PR> --json headRefOid -q .headRefOid | cut -c1-7)
  gh api repos/{owner}/{repo}/pulls/<PR>/comments --paginate \
    --jq --arg h "$HEAD" '[.[] | select(.user.login | test("^cubic"))
      | {path, addressed: (.body | test("✅ Addressed in.*"+$h))}]'
  ```
  plus the unresolved-thread GraphQL query in section 2. If every cubic
  thread is resolved and carries the HEAD footer, the fix is confirmed —
  do NOT post `incremental review` to "confirm" it (that re-scans dozens
  of files for metered lines). Run unmetered `cubic review` CLI (section 4)
  for new-code safety instead, and stop.
- **Manual trigger is a last resort, once per PR at most, not once per
  cycle.** Post `incremental review` only when ALL of these hold: (a) no
  cubic check run exists on HEAD after the wait, (b) no cubic check on HEAD
  is `queued`/`in_progress` (an in-flight run fails the test — wait for it),
  (c) you verified automatic review was actually skipped — PR is a draft, reviews disabled,
  branch/label/title/line ignore matched (section 1), or
  `reviews.incremental_commits` is off — (d) you pushed new commits since
  cubic's last completed review, AND (e) the footer check above still shows
  unresolved cubic threads or HEAD contains substantive logic cubic has not
  scanned. A completed check on HEAD — clean or not —
  means review ran: never trigger on top of it.
- Reserve a full `@cubic-dev-ai review this PR` for when the incremental
  baseline was lost (force-push with renames or binary changes, no completed
  review), the change grew a lot, or you want a whole-PR second opinion.
  Append `ultrareview` for that final high-risk pass. Once per PR, not once per
  cycle.
- Thread replies and new pushes do not wake cubic on their own. Replying
  without the tag is treated as discussion and does not authorize cubic to
  edit code. Push your fixes, then wait for the push-triggered incremental
  check when `reviews.incremental_commits` is on — otherwise post a new
  top-level comment with the tag. Judge a push by its HEAD check run
  (completed, `success`), never by waiting for a review on HEAD.

### B. Automatic incremental off (quota-conservation mode) — CLI first, then one manual incremental per cycle

- Use this when you disabled `reviews.incremental_commits` (e.g. cubic warns
  you are at ~92% of reviewed lines) or it is off in `cubic.yaml`/dashboard.
  Pushes start NO review — every cycle needs exactly one manual trigger.
- Loop per cycle: (1) fix in the worktree, (2) `cubic review` until clean
  plus tests/lint (section 4, unmetered), (3) commit and push, (4) post ONE
  top-level `gh pr comment <PR> --body "@cubic-dev-ai incremental review"`,
  (5) poll the HEAD check to `completed` (section 2) and address findings.
  Never post a second comment while the check is `queued`/`in_progress` — that
  is what produces `A review is already in progress`. Never use full
  `review this PR` here — it re-counts the whole PR against quota.
- Stop when the cubic check on HEAD is `completed/success` with `0 issues
  found` (or the newest review says `All reported issues were addressed`)
  and no unresolved cubic thread remains. Report the final state with the
  HEAD SHA and the check-run title/summary as evidence.
- Never merge unless explicitly asked.
