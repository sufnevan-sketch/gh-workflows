# gh-workflows

Reusable GitHub Actions for one operator's repos: Claude reviews every PR as a red/green check, Codex gives a second review on code branches, CI auto-fix fixes findings (blocking ones on a red review, one pass over non-blocking ones in a short window before merge), and a gate workflow squash-merges. The session that opened the PR moves on. Public so that private repos under any owner can call it; it holds no secrets and no client data.

Each repo keeps only thin stubs under `.github/workflows/` that call the workflows here. Change a workflow here, every repo runs the new version on its next PR. No copies, no drift.

## Layout

| Path | What |
|---|---|
| `.github/workflows/ci.yml` | reusable: `branch-name` (enforces `<type>/<short-description>`) + `verify` (optional toolchain, then the repo's one verify command) |
| `.github/workflows/claude-review.yml` | reusable: Claude reviews, posts inline findings, submits `AUTO-REVIEW: PASS` or `CHANGES REQUESTED`; a gate step turns that into the job's exit code |
| `.github/workflows/codex-review.yml` | reusable: Codex second review on `feat/ fix/ refactor/ perf/ build/` branches or PRs labeled `codex-review` / `risk:high`. Default `mode: cloud` = Codex cloud code review from the ChatGPT plan (the job comments `@codex review` and exits; when the bot answers, `codex-route.yml` dispatches the verdict run, red on any P0/P1 finding; `wait: true` is the old one-runner polling). A docs-only diff passes without asking Codex unless labeled. `mode: action` = `openai/codex-action@v1` with an API key. Either way: `CODEX-REVIEW: PASS` or `CHANGES REQUESTED`, red/green |
| `.github/workflows/auto-merge.yml` | reusable: squash-merges when every check on the head SHA is green, required checks present, Codex present where the branch rule applies; refuses (human merge) any PR touching `.github/workflows/**`, `.github/gh-workflows.json` or `.github/gh-workflows.lock`; outputs the PRs it merged |
| `.github/workflows/review-ledger.yml` | reusable: after a merge, files the PR's non-blocking findings (Codex P2/P3, Claude MEDIUM/LOW) as one `review-ledger` issue. Called by the auto-merge stub's `ledger` job |
| `.github/workflows/ledger-expiry.yml` | reusable, **not wired into the stub** (expiry is off): daily, would mark `review-ledger` issues `stale` at 14 days and close them as not planned at 30 (`actions/stale`). Called by the auto-merge stub's `expiry` job |
| `.github/workflows/ledger-fix.yml` | reusable, opt-in: label a `review-ledger` issue `auto-fix` and Claude opens one small PR per finding (`fix/ledger-<n>-<k>`, `Refs #<n> (ledger items <k>)`; same-file findings share one), at most `max-prs` (5) per run; needs `AUTOFIX_PAT` |
| `.github/workflows/claude.yml` | reusable: `@claude` mention handler |
| `.github/workflows/auto-fix.yml` | reusable, opt-in (`-WithAutoFix`): CI fixes review findings so the session that opened the PR can move on. Red review (with a CHANGES REQUESTED verdict) or red `ci / *`: fixes, max 3 rounds. Green with open non-blocking threads: one pass (fix / drop / defer) inside the gate's fix window. Needs `AUTOFIX_PAT` |
| `.github/workflows/self-check.yml` | this repo's CI: actionlint on workflows and stubs, stub references resolve, script bodies parse |
| `.github/workflows/codex-route.yml` | reusable: when Codex answers (its review, or its `Reviewed commit` comment on a clean pass) and the reviewed SHA is still the head, dispatches the caller's codex-review workflow with `pr` + `verdict-sha`. Stub `codex-route.yml` filters to the Codex bot at job level, so other reviews and comments make skipped runs that cost no minutes |
| `.github/workflows/self-review.yml` | this repo dogfoods `claude-review` + `codex-review` on its own PRs |
| `.github/workflows/self-gate.yml` | this repo's own gate: merges green PRs that touch nothing under `.github/workflows/**` |
| `stubs/*.yml` | what a calling repo gets: triggers + `uses:` + inputs, nothing else |
| `stubs/review-context.md` | starter for the per-repo file **Claude** reads |
| `stubs/pull_request_template.md` | PR body written for a reader who does not read code |
| `.github/workflows/token-canary.yml` | reusable: weekly test of the calling repo's `CLAUDE_CODE_OAUTH_TOKEN`, `AUTOFIX_PAT` and `CODEX_TRIGGER_PAT`. A rejected or soon-to-expire token opens ONE issue labelled `token-canary` (updated in place, no repeat comments, closed automatically when every tested token works). A secret the repo does not set is skipped. The job stays green, so the issue is the only alert |
| `.github/workflows/self-canary.yml` | this repo's own weekly token check, a local call of `token-canary.yml` |
| `install.ps1` | copies the stubs into a repo, fills the ci inputs, warns if the repo has no `AGENTS.md` |
| `sync.ps1` | syncs the stubs into every opted-in repo under the given owners: one PR per repo, merged when `ci / *` is green (see Stub sync) |
| `ledger-stats.ps1` | read-only report: per-finding fix rates by severity tier from `review-outcomes` comments and ledger checkboxes, plus the thresholds below |
| `set-secrets.ps1` | pushes named secrets from a gitignored env file to the repo with `gh secret set --body`; values never printed |

## Install into a repo

```powershell
pwsh install.ps1 -Repo <repo-root> -Setup none|node-pnpm|node-npm|python -Verify "<one command>"
```

Then in the repo:

1. Fill `.github/review-context.md`: one paragraph of what the repo is, its stack, and the contracts a reviewer must hold the diff against. Claude reads it from the **base** branch, so a PR cannot rewrite its own reviewer's instructions. **Codex does not read it in cloud mode** — only `mode: action` does — it reads the repo-root `AGENTS.md` (keep it short; the documented limit is 32 KiB, `project_doc_max_bytes`). A repo with no `AGENTS.md` gets a `CODEX-REVIEW: PASS` that means "Codex found nothing", not "Codex checked our rules" (verified 2026-09-17 on `camedu-io/district-intel` and `crm`, which had neither), so `install.ps1` warns when it is absent. It does not write one: `AGENTS.md` is the repo's own file, describing rules that exist whether or not this CI is installed, and in many repos `CLAUDE.md` includes it. A CI installer authoring it would push review wording into every agent session that reads it.

   The one exception is review scope. Codex's GitHub review reads a `## Code Review Rules` section in `AGENTS.md` and nothing else of ours, so without this section it asks for missing features and the PR churns (gosuperlab/superlab#157, 2026-10-21: Codex P2s asking to wire unused intake fields got built in the PR, and each feature-shaped round added code for the next review to fail on). Put this section near the top of `AGENTS.md`:

   ```markdown
   ## Code Review Rules

   - Review only what this PR changes. Report bugs in the code it ships: wrong behavior, broken edge cases, security or data-loss risks, and license or terms-of-service violations in content it renders.
   - Do not report missing features: data stored but not used yet, inputs not wired through, new fields or options. These are follow-ups unless the PR description names them.
   - Do not report pre-existing problems the diff does not touch or make worse.
   ```

   The Claude review and Codex `mode: action` prompts carry the same rule, and the default `@codex review for ...` trigger comment repeats it as a one-off focus.
2. Secrets, before the PR. Values live once in a gitignored env file (default `EVAN_WORKSPACE/.env`, line `CLAUDE_CODE_OAUTH_TOKEN=`); the helper pushes them by name with `gh secret set --body` and never prints them:

```powershell
pwsh set-secrets.ps1 -Repo <owner>/<repo>            # -Names CLAUDE_CODE_OAUTH_TOKEN,AUTOFIX_PAT with auto-fix; add OPENAI_API_KEY only for codex mode: action
gh secret list --repo <owner>/<repo>
```

   `CLAUDE_CODE_OAUTH_TOKEN` comes from `claude setup-token` (interactive, run it yourself). A fine-grained PAT covers one owner, so `AUTOFIX_PAT` usually differs per owner: the helper reads `AUTOFIX_PAT_<OWNER>` (owner upper-cased, `-` -> `_`, e.g. `AUTOFIX_PAT_SUFNEVAN_SKETCH`) before plain `AUTOFIX_PAT`, and still sets the repo secret as `AUTOFIX_PAT`; an empty owner line is reported missing, never replaced by another owner's token. Any other line name works with `-Names AUTOFIX_PAT=<ENV_LINE>` (e.g. `AUTOFIX_PAT=AUTOFIX_PAT_CAM`). Do not run `gh secret set` interactively from a non-TTY tool: it stores an empty value silently.
3. The **Claude Code GitHub App** must cover the repo, or `claude / claude-review` fails after ~30s with `Claude Code is not installed on this repository`. The OAuth token authenticates you; the App is what grants the action a token for THIS repo, and the two are independent. An install scoped to "selected repositories" silently excludes every new repo. Check it before the PR:

   ```bash
   gh api orgs/<org>/installations --jq '.installations[] | select(.app_slug=="claude") | .repository_selection'
   ```

   `all` is fine. `selected` means someone must add the repo at `github.com/organizations/<org>/settings/installations` → Claude → Repository access (a user account uses `github.com/settings/installations`). Verified 2026-09-17: three `camedu-io` repos had both secrets set and still failed this way until the install was widened to all.
4. Codex (cloud mode, the default, no API key): in chatgpt.com → Codex → Settings → Code review, the GitHub connector must be installed for the repo's owner and the repo must appear in the list; keep personal **Auto review OFF** so Codex reviews only the PRs this workflow asks about (`@codex review`), never business PRs. The ask must come from a human account connected to Codex: Codex ignores mentions by `github-actions[bot]` (verified 2026-09-17), so the secret `CODEX_TRIGGER_PAT` is required: a GitHub PAT of the connected user with permission to comment on the repo (fine-grained: Pull requests read/write + Issues read/write + **Actions read/write** on the chosen repos, or classic `repo`; Actions is for `codex-route.yml`'s dispatch). One PAT can cover every installed repo; push it with `set-secrets.ps1 -Names CLAUDE_CODE_OAUTH_TOKEN,CODEX_TRIGGER_PAT`. Codex reads the repo's `AGENTS.md`, so repo contracts for Codex go there. `OPENAI_API_KEY` is needed only with `mode: action`.
5. Commit `.github/` on a `docs/` branch and open the PR. The gate never auto-merges a PR that touches `.github/workflows/**`, so merge this one by hand; it is the smoke test for `ci / verify` and `claude / claude-review`. A second PR on a `fix/` branch exercises Codex and the gate.

### Why the stubs name every secret instead of `secrets: inherit`

GitHub passes inherited secrets only to a reusable workflow **in the same organization or enterprise** as the caller. This repo lives under a user account, so a caller in any org inherits nothing and the job dies in 2 seconds with `Secret CLAUDE_CODE_OAUTH_TOKEN is required, but not provided while calling` — the repo's secrets are set and present; they are simply never handed over. Verified 2026-09-17 on `camedu-io/district-intel` PR #1, where `gh secret list` showed both secrets and a rerun failed identically.

So each stub passes what its callee declares, by name:

| Stub | Passes |
|---|---|
| `claude-review.yml`, `claude.yml` | `CLAUDE_CODE_OAUTH_TOKEN` |
| `codex-review.yml` | `CODEX_TRIGGER_PAT` (add `OPENAI_API_KEY` only with `mode: action`) |
| `auto-fix.yml` | `CLAUDE_CODE_OAUTH_TOKEN`, `AUTOFIX_PAT` |
| `token-canary.yml` | all three, to test them: `CLAUDE_CODE_OAUTH_TOKEN`, `AUTOFIX_PAT`, `CODEX_TRIGGER_PAT`. Mondays 15:23 UTC, or `gh workflow run token-canary`. The Claude test is one one-turn call per repo per week |
| `codex-route.yml` | `CODEX_TRIGGER_PAT` as `DISPATCH_TOKEN`. That PAT then needs **Actions read/write** on the repo as well: a run dispatched with `GITHUB_TOKEN` fires no `workflow_run`, so the gate and auto-fix would never re-run on the verdict (verified 2026-10-21 on gh-workflows #20). Without it the route falls back to `GITHUB_TOKEN` with a warning |
| `auto-merge.yml` | nothing — the callee declares no secrets, so it has no `secrets:` block at all |

Naming a secret the repo has not set is safe: it resolves empty, and a callee that declares it `required: false` runs anyway. Naming one the callee does not declare is a hard config error, which is why `auto-merge.yml` must stay bare. `self-review.yml` keeps `inherit` because it calls workflows in this same repo.

Per-repo variance is exactly: the ci stub's `setup` / `verify` (and `working-directory` for wrapper repos), `review-context.md` for Claude, and `AGENTS.md` for Codex cloud mode, both carrying the same contracts. Everything else is here.

## Stub sync

Stubs pin `@main`, so a change to a reusable workflow reaches every repo at once, but a change to a **stub** (a new input, a new stub, a removed one) used to mean re-running `install.ps1` repo by repo. `sync.ps1` does that for every repo that opted in: it renders the stubs for each repo's own config and opens one PR per repo that needs it, then merges the PRs whose `ci / *` checks pass.

**What it owns.** Only the stub files the renderer produces (`.github/workflows/<stub>.yml` for the stubs in `stubs/` at the rendered gh-workflows commit) plus any the repo's lock lists from an earlier render. It deletes an owned stub only when the lock lists it, it still matches its lock hash, and the new render no longer produces it. Every other workflow file, `review-context.md`, `pull_request_template.md` and `AGENTS.md` are never touched. Its writes go through the GitHub API to one standing branch per repo, `chore/gh-workflows-sync`.

**Two files per repo**, both under `.github/`:

- `gh-workflows.json`, the repo's choices. `ref` (`main` or an existing gh-workflows tag; default `main`), `setup`, `verify`, `working-directory`, `auto-fix` (bool), `stubs` (the stub set, for repos that deviate from the default, e.g. review-only), `merge` (`auto` or `manual`), `with` (per-stub inputs, keyed `<stub>.yml/<jobId>`, e.g. `{"auto-merge.yml/gate": {"delete-branch": false}}`), `secrets` (extra named secrets per stub job, e.g. `OPENAI_API_KEY` for codex `mode: action`), and `ledger-expiry` (bool). Every string is one line; unknown fields are an error, so the repo's sync fails rather than rendering half a config.
- `gh-workflows.lock`, written only by tooling: the gh-workflows commit the stubs were rendered from (the last commit touching `stubs/` at or before `ref`, so a docs-only commit is not a new render) and a sha256 per owned stub.

The gate refuses any PR that touches either file, like a workflow file, so both change only by a hand merge or by the sync's own merge. A config change is a PR you merge; the sync PR that renders it afterwards merges itself. The sync deletes `chore/gh-workflows-sync` after it merges the PR or closes it as superseded, and a branch still at the head of the newest sync PR, merged, counts as landed rather than as someone else's.

**Adoption.** A repo installed by the current `install.ps1` already has both files. A repo installed earlier has stubs but neither file: `pwsh install.ps1 -Repo <repo-root> -Adopt` infers the config from the installed stubs and writes the config and lock without changing a stub. Commit them on a `chore/` branch; the PR is a hand merge (the gate refuses it). A stub that does not match the render of the inferred config is locked at the rendered hash, so the first sync reports it as drift instead of overwriting it.

**When a sync PR waits for you** (outcome `held`; the reason is on the repo's output line, and also in the PR body under "Waits for a human merge because:" when the sync opened or updated the PR):

- `not adopted`: the repo has a config but no lock.
- `drift: <stub> differs from lock` / `missing` / `exists but is not in lock`: a stub was edited by hand. There is no "keep my edit" path; make it a config field or drop it.
- `merge: manual`: the config says so.
- `sync branch changed by someone else`: `chore/gh-workflows-sync` holds anything other than the sync's own render (judged by content, since every writer uses the same login), e.g. a commit pushed to it. A config change merged while its PR is open does not count: the branch is judged against the config at its own head, and the next run pushes the new render over it. Look at what changed: merge the PR by hand if you want it (the next run then treats the branch as landed), or delete the branch and the next run starts over.
- `closed by hand`: you closed the sync PR for this exact render; it stays closed until gh-workflows changes the render again.
- `CI red`: `ci / branch-name` or `ci / verify` failed on the pushed commit.

**Run it** from this checkout, with the machine's `gh` login (needs `repo` and `workflow` scope, and gh >= 2.48 for `--paginate --slurp`):

```powershell
pwsh -NoProfile -File sync.ps1 -Owners <owner>,<owner> -WhatIf   # report only, writes nothing
pwsh -NoProfile -File sync.ps1 -Owners <owner>,<owner>           # push, open PRs, merge the green ones
```

It fetches `origin` and runs from a detached `origin/main` in `.worktrees/sync-runner`, so neither this checkout's branch nor its working tree affects what is rendered; it refuses to run if that worktree has local changes. Pass 1 handles every repo; pass 2 waits once for all PRs that may merge themselves, polling every 20 s for at most `-WaitSeconds` (default 420, which keeps a run inside a 10-minute tool call), and squash-merges each PR whose two `ci / *` checks are green on the exact commit the sync pushed. A PR still running at the cap is left for the next run. Output is one line per repo, `<repo>  <outcome>  <reason>` with outcome `current`, `merged`, `pending`, `held` or `failed` (`-WhatIf` prints `would-push` / `would-merge` instead of acting and counts them as pending), then `SUMMARY merged=N current=N pending=N held=N failed=N`.

Exit codes: `0` nothing held or failed; `1` at least one repo held or failed; `2` the `gh` login failed (the run stops at once), every repo failed with the same message (printed once, at the top), or the runner worktree has local changes.

## Check names

A reusable job shows up as `<stub job id> / <job name>`. The stubs fix the ids, so the gate's defaults match:

| Check | From |
|---|---|
| `ci / branch-name`, `ci / verify` | `stubs/ci.yml` |
| `claude / claude-review` | `stubs/claude-review.yml` |
| `codex / codex-review` | `stubs/codex-review.yml`: the verdict. With `wait: false` it is posted by the dispatched verdict run (or at once for a docs-only diff), so between the ask and Codex's answer the PR has none, and the gate holds it as required-missing |
| `codex / codex-request`, `codex / codex-guard` | `stubs/codex-review.yml`: the ask (pull_request) and the verdict run's tip check (dispatch); both green or skipped, never the verdict |
| `route / route` | `stubs/codex-route.yml`, on Codex's review or comment only; not on the PR head |
| `gate / auto-merge` | `stubs/auto-merge.yml` (excluded from its own evaluation) |
| `ledger / review-ledger` | `stubs/auto-merge.yml`, after a merge only (never on an open PR's SHA) |
| `expiry / ledger-expiry` | only if you add the expiry job to a repo's auto-merge stub (off by default) |

Rename a stub job id and you must pass matching `required-checks` / `codex-check` inputs to the gate.

## Repo settings the gate needs, and the ones it cannot use

On a private repo on GitHub's free plan there is no branch protection and no rulesets (`gh api repos/<r>/branches/main/protection` returns 403 "Upgrade to GitHub Pro or make this repository public"). Consequences:

| Setting | Do |
|---|---|
| Required status checks | unavailable; `auto-merge.yml` is the required check, `required-checks` is the list |
| Allow auto-merge (`gh repo edit --enable-auto-merge`) | **leave off.** Without required checks, `gh pr merge --auto` merges the instant it is called, before CI runs. Never use `--auto` on these repos. |
| Squash merge | on (`merge-method` input) |
| Delete branch on merge | optional; the gate deletes the head branch itself (`delete-branch` input) |
| Actions → Workflow permissions | default read is fine; every workflow declares its own `permissions:` |
| Actions → Allowed actions (org policy) | must permit `sufnevan-sketch/gh-workflows`, `anthropics/claude-code-action`, `openai/codex-action`, and `rhysd/actionlint` (self-check only). An org that restricts to verified creators blocks the first call; the smoke-test PR shows it. |

If a repo moves to Pro or public: add branch protection on `main` with required checks `ci / verify`, `claude / claude-review` (and `codex / codex-review` if desired); then `--enable-auto-merge` plus `gh pr merge --auto --squash` becomes safe and the gate is redundant, not wrong.

## How the loop runs

```
push to PR branch
  ├─ CI (ci / branch-name, ci / verify)          ─┐
  ├─ Claude Code Review (claude / claude-review)  ┼─ each completion fires ─► auto-merge (gate / auto-merge)
  └─ Codex Review (codex / codex-review)         ─┘                          all checks on head SHA green
        only on feat/ fix/ refactor/ perf/ build/                            + required checks present
        or label codex-review / risk:high                                    + codex present when that rule applies
        each reviewer posts ONE review, first line                           + no human CHANGES_REQUESTED
        AUTO-REVIEW: | CODEX-REVIEW: PASS | CHANGES REQUESTED                + not draft / BLOCKED / wo/* / fork
        verdict → job green or red                                           + no .github/workflows/** in diff
   any red review ──► auto-fix (CI) fixes blocking ──► push ──► loop (≤3 rounds)
   green + open P2/P3, MEDIUM/LOW ──► gate holds (fix window) ──► auto-fix: one pass ──► push [review-fix]
                                                                              ──► squash merge, comment, branch deleted
                                                                              ──► ledger: non-blocking findings ──► one issue
```

### Non-blocking findings: fix window first, ledger for the rest

Only CRITICAL/HIGH (Claude) and P0/P1 (Codex) turn a review red. The rest (Codex P2/P3, Claude MEDIUM/LOW) used to merge seconds after it was posted (camedu-io/crm PR #19: three Codex P2s 31 s before the merge, fixed in follow-up #20 that nothing tracked). Drafts do not help: `claude-review` skips drafts. The design follows the research in `EVAN_WORKSPACE/docs/review-ledger-research/` (2026-10-20): findings raised at review time get fixed (Meta's Infer: over 70%), the same findings in a post-merge list mostly do not (near 0% from batch reports; Google's Fixit: 16%). So CI makes one fix pass in a short window before merge, and the ledger holds only what it deliberately leaves. The session that opened the PR does not watch or fix it; it moves on.

**1. Fix window (gate, `fix-window-minutes`, 15 in the stub, 0 = off).** When everything is green but non-blocking bot threads are still unresolved and not outdated, the gate posts one comment (`<!-- fix-window:until=... -->`, "⏳ Fix window ...") and holds the PR until auto-fix's pass is done, no such thread is open, or the last check's completion + 15 minutes has passed, whichever comes first. In that window `auto-fix.yml` (triggered by the last review to finish) makes **one pass** and decides per thread:

| Decision | How | Result |
|---|---|---|
| fix | push a commit (`[review-fix]` in the message); the thread goes outdated | `addressed` |
| drop | reply with the reason, then resolve the thread (command below) | `dropped` |
| defer | leave it open | `deferred`, listed in the ledger |

One fix round per PR: once a `[review-fix]` commit exists, neither the gate nor auto-fix holds or passes again, and the gate merges on green (the comment marker also allows only one window). A push during the window starts fresh checks; the new head's checks decide. `BLOCKED` at the start of the title holds the PR past the window, and `fix/ledger-*` PRs get no window.

No gate run waits out the window (a sleeping runner is billed on a private repo). A hold posts the marker and the run ends. Events that already start the gate close it: a push (its checks complete); auto-fix's **pass-done review**, a COMMENT review carrying `<!-- auto-fix:nonblocking-done -->` that auto-fix posts with `AUTOFIX_PAT` when its pass ends without a push (even failed or cancelled; a `GITHUB_TOKEN` event would start nothing, and every gate stub already listens to `pull_request_review`); any other review; a dispatch. Auto-fix also appends the marker to its claim comment, so the next gate run sees the pass as done even if the review could not be posted. For the deadline itself, every gate run also re-evaluates the other open PRs whose window has passed, so the next gate run anywhere in the repo merges them; with no event at all (`AUTOFIX_PAT` unset, auto-fix's runner lost), the PR waits rather than merging early: `gh workflow run auto-merge` after the deadline merges it. A repo with no active `auto-fix` workflow (input `auto-fix-workflow`, default `auto-fix`) gets no window. 15 minutes is an estimate of auto-fix's pass time; if a pass runs longer, a gate run after the deadline can merge first and the pass's push lands on a deleted branch (the items go to the ledger). Summary-only `Non-blocking:` items cannot be resolved, so they never hold the PR; they go straight to the ledger. Cost (estimate): about one extra short gate run per held PR (the one the pass-done review starts), billed as one rounded-up minute; before 2026-10-21 a held PR kept one or two gate jobs asleep up to 15 minutes each.

**2. Ledger (job `ledger`).** After every merge, **one issue per merged PR**, labeled `review-ledger`, listing:

1. unresolved, not-outdated inline threads opened by a reviewer bot (Codex P2/P3, Claude MEDIUM/LOW), and
2. list items in the latest `AUTO-REVIEW:` / `CODEX-REVIEW:` summary that sit under a `Non-blocking:` line or carry MEDIUM/LOW/P2/P3 (items marked `(inline` are skipped as duplicates).

Blocking severities are dropped (a later PASS cleared them); a PR merged by hand over a CHANGES REQUESTED verdict gets a warning line. Nothing deferred, no issue.

Closing it: **one small PR per finding**, whose body says `Refs #<issue> (ledger items <k>)`, k = the item's position among the ledger's checkboxes (findings in the same file share one PR, since separate branches would conflict). When such a PR merges, the `ledger` job ticks those boxes; the issue closes itself once every box is ticked or marked `(skipped: <reason>)`. `Closes #<issue>` still closes the whole ledger at once (tick the boxes you fixed, so the stats count them), and you can close it by hand. A PR that closes or refs a ledger **never files a ledger of its own**, which bounds the loop at one hop. Or add the label `auto-fix` (needs the `ledger-fix` stub and `AUTOFIX_PAT`): Claude checks each open item against the default branch, ticks FIXED ALREADY, marks SKIP items `(skipped: ...)`, and opens one `fix/ledger-<n>-<k>` PR per FIX item (at most `max-prs`, default 5, a guess; re-add the label for the rest), titled by what now works for the user. Each runs the normal reviews and gate. It skips items that already have an open PR or branch, and leaves `.github/workflows/` fixes to a human. Cost: each PR runs full CI plus both reviews (estimate: N findings, about N times the runs of one bundled PR). Why per finding: a one-finding diff gives Codex, which re-reviews the whole diff, little to re-flag, and a bad fix reverts alone (gosuperlab/superlab #162-171, 2026-10-21).

**3. Expiry: off.** Ledger issues stay open until fixed or closed by hand (Evan, 2026-10-20). `ledger-expiry.yml` is kept for later: it marks `stale` at 14 days from creation and closes as not planned about 16 days later (day 30-31; comments do not reset the clock; label `keep` exempts one; 30 days follows Sonar's "Clean as You Code"). To turn it on in a repo, add to its `auto-merge.yml` stub a `schedule: - cron: "17 9 * * *"` trigger and

```yaml
  expiry:
    if: github.event_name == 'schedule'
    uses: sufnevan-sketch/gh-workflows/.github/workflows/ledger-expiry.yml@main
```

**4. Outcomes and stats.** Every merged PR with non-blocking findings gets one `<!-- review-outcomes:v1 {...} -->` comment ("📋 Non-blocking review findings: N addressed by a push, N dropped, N deferred to #M"), one entry per finding with severity and reviewer. `pwsh ledger-stats.ps1 -Repos <owner/repo>,...` turns those and the ledger checkboxes into fix rates per tier. Act on (judgment, not published norms):

- LOW/P3 fixed share under 25% after 20 merged PRs: stop asking for LOW/P3 (reviewer prompt + `AGENTS.md`).
- More than 0.3 ledger issues per merged PR: tune the reviewers or use the window more.
- The same finding class dropped 3 times: add a line under "Do not report" in `.github/review-context.md` (Claude) and `AGENTS.md` (Codex).
- `auto-fix`: consider default-on once 8 of the first 10 fix PRs merged with no revert.

Triggers: gate merges reach the ledger through the gate's `merged-prs` output, because a merge made with `GITHUB_TOKEN` fires no `pull_request: closed`; hand merges come in on `pull_request: closed`; `gh workflow run auto-merge -f ledger-pr=<n>` backfills one PR. Idempotent per PR (markers `<!-- review-ledger:pr=N -->`, `<!-- review-outcomes:v1`).

Rollout: the reusable gate's window defaults to 0, so repos on an older stub keep merging on the first green and get no ledger. Recopy `stubs/auto-merge.yml` (or `install.ps1 -Force`) to opt in to the window, ledger and outcomes. The `claude-review` prompt changes (dedupe, at most 3 non-blocking findings, do-not-report list) reach every repo on its next PR.

Who reviews what is decided by the branch name (`<type>/<short-description>`):

| Branch type | Claude | Codex | Why |
|---|---|---|---|
| `feat/` `fix/` `refactor/` `perf/` `build/` | yes | yes | code work; two model families catch different bugs |
| `docs/` `chore/` `spike/`, area names, `wo/` | yes | only with label `codex-review` or `risk:high` | business, housekeeping, exploration; `wo/` has its own harness evaluator |
| anything else | `ci / branch-name` fails; rename the branch | | |

Why `workflow_run` and not `check_suite` for the gate: GitHub does not fire `check_suite` / `check_run` events for suites created by Actions (documented recursion guard). An earlier gate with that trigger fired 0 times in 15 runs; every merge came from a PAT-posted review. Here verdicts are posted with the default `GITHUB_TOKEN` and the chain is `workflow_run`, so the merge path needs no PAT. Only `auto-fix` needs one, because a push made with `GITHUB_TOKEN` does not re-trigger CI or the reviews.

### After opening a PR (Claude Code session)

Open it ready (never draft) and move on: CI reviews, `auto-fix.yml` fixes, the gate merges, the ledger keeps what is left. Start independent work in a new worktree from `origin/main`; work that needs the open PR branches from its head (a stacked PR) or waits for the merge. Look at a PR only when something asks for a human:

- `🤖 auto-fix stopped after 3 rounds` comment: the reviews are still red; fix by hand or close.
- `BLOCKED` title, a change under `.github/workflows/**` or to `.github/gh-workflows.json` / `.github/gh-workflows.lock`, or a fork PR: merge by hand.
- The gate did not merge: read the `gate / auto-merge` run log (every skip is `#<n>: <reason>, skip`); `gh workflow run auto-merge` re-evaluates every open PR.

```bash
gh pr checks <n>
gh api repos/<owner>/<repo>/pulls/<n>/reviews --jq '.[] | select(.body | test("^(AUTO|CODEX)-REVIEW")) | .body'
gh api repos/<owner>/<repo>/pulls/<n>/comments --jq '.[] | "\(.path):\(.line // .original_line) \(.body)"'
```

Fixing by hand follows the same rules as auto-fix: blocking findings: fix, run verify, push; non-blocking threads fix (`[review-fix]` in the message), drop (reply, then resolve), or defer (leave). Resolve a thread:

```bash
gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved path comments(first:1){nodes{body}}}}}}}' -F n=<n> -f o=<owner> -f r=<repo>
gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=<thread id>
```

### Holds

- `BLOCKED` at the start of the PR title or body: the gate skips it; merge by hand. Reserved for changes that cannot be undone after merge (the PR template's "How to undo" line says so).
- Draft PRs: not reviewed, not merged, until marked ready. Open PRs ready; the fix window, not a draft, is the time to fix non-blocking findings.
- Fix window: up to `fix-window-minutes` after the last check while non-blocking bot threads are open (see above).
- Any PR that changes `.github/workflows/**`, `.github/gh-workflows.json` or `.github/gh-workflows.lock`: human merge.
- Head branch under `skip-branch-prefixes` (`wo/`): the solo-harness `ship.ps1` waits on the same checks and merges these itself; the gate stays out to avoid a double-merge race.
- A human `CHANGES_REQUESTED` review blocks until that reviewer approves or dismisses.
- Kill switch: delete the repo's `auto-merge.yml` stub.

## Changing a workflow here

Branch (`fix/...` or `feat/...`), PR, let `self-check` and `self-review` run, then merge by hand: `gh pr merge <n> --squash --delete-branch`. `self-gate.yml` merges green PRs on its own only when they touch nothing under `.github/workflows/**` (README, installer, stubs, PR template); a PR that edits a workflow runs its own copy of the reviewers, so the gate will not take their word for it. Stubs pin `@main`, so the change is live for every repo on its next PR. If a change must roll out gradually, tag a release (`v1`) and install stubs with `-Ref v1`.

## Verdict log

- [2026-09-17] camedu-io/crm PR #5 (docs/ + label `codex-review`, smoke test 2) | every check green, Codex reviewed via the label path in 2m44s, and the gate still refused: `not green on b83a391 (failed: [codex / codex-review=cancelled])`. The PR was created with the label, so `opened` and `labeled` fired one second apart and the concurrency group cancelled the first codex run, leaving a dead check run on the SHA next to the green one | Lesson: the gate counted every check run on the head SHA, superseded ones included, so one cancelled run blocked the merge permanently. It now keeps only the newest run per check name, the way GitHub's own checks UI does.
- [2026-09-17] camedu-io/ai-os PR #2 (docs/, install) + PR #3 (fix/, smoke test 2) | install green first try with `setup: node-npm` + `working-directory: scripts/hours-sync` (51 tests, npm cache); PR #3 fixed a path assertion that only passed on Linux, and `gate / auto-merge` squash-merged it unattended | Lesson: `-WorkingDirectory` is the right shape for a repo whose only code sits in one subfolder; no verify.ps1 needed.
- [2026-09-17] camedu-io/district-intel PR #2 (fix/, smoke test 2) | `ci / *` green, Codex PASS, `claude / claude-review` PASS in 2m, `gate / auto-merge` squash-merged 11s after the last check completed, with no human action. First fully automatic merge on a camedu-io repo | Lesson: `claude / claude-review` needs the Claude Code GitHub App to cover the repo, separately from the OAuth token secret. An org install scoped to "selected repositories" fails every new repo with `Claude Code is not installed on this repository` after ~30s; now step 3 of the install.
- [2026-09-17] camedu-io/district-intel PR #2 (fix/, the trivial-edit smoke test) | `ci / *` green; `codex / codex-review` asked with the PAT and Codex reviewed the commit in 84s with no findings, then the wait step sat until its timeout | Lesson: a clean Codex cloud review posts NO review object, only an issue comment carrying `Reviewed commit: <sha10>`. Polling `pulls/N/reviews` alone only ever succeeds on a PR Codex had something to say about. The wait (and the idempotency check) now accept either shape.
- [2026-09-17] camedu-io/district-intel PR #1 (docs/, install itself) | `ci / branch-name` + `ci / verify` green on first run (196 pytest in 34s, via `pwsh scripts/verify.ps1` wrapping the dummy `SUPABASE_*` env the stub cannot inject); `codex / codex-review` correctly skipped for `docs/`; `claude / claude-review` failed in 2s on a set-and-present secret, twice, including after `gh run rerun` | Lesson: `secrets: inherit` is same-org-or-enterprise only. Every caller outside `sufnevan-sketch` inherits nothing. Stubs now pass each secret by name; `auto-merge.yml` stays bare because its callee declares none. First install under a different owner, which is what surfaced it.
- [2026-09-17] sufnevan-sketch/evan-workspace PR #3, round 2 with CODEX_TRIGGER_PAT set | Claude PASS 2m08s; Codex cloud review triggered by the PAT-authored `@codex review`, reviewed in 2m43s, one P2 (non-blocking), `CODEX-REVIEW: PASS`; `gate / auto-merge` squash-merged and deleted the branch with no human action. First fully automatic merge through the loop. | Lesson: the whole install is: stubs + review-context + verify command + two secrets (Claude token, Codex-connected user's PAT) + repo listed in Codex settings.
- [2026-09-17] sufnevan-sketch/evan-workspace PR #3 (fix/ branch) | `ci / *` green; `claude / claude-review` PASS in 3m56s with one real inline MEDIUM (BOM bytes uncounted), fixed in the next push; `gate / auto-merge` ran and correctly waited on Codex; `codex / codex-review` (cloud) got the bot reply "To use Codex here, create a Codex account and connect to github" | Lessons: (1) Codex ignores `@codex review` from `github-actions[bot]`; `CODEX_TRIGGER_PAT` is required, now fail-fast. (2) claude-code-action skips any PR that changes a workflow file; install PRs are hand-merge, now reported as a warning instead of "no verdict".

One line per install: `[YYYY-MM-DD] <repo> | <what happened on the smoke-test PRs> | <lesson, if any>`.

- [2026-10-20] camedu-io/crm PR #24 (chore/, review-ledger stubs pinned to `@feat/review-ledger`) | `gh workflow run auto-merge -f ledger-pr=19` filed #23 with the 5 unresolved bot threads (3 Codex P2, 2 Claude MEDIUM) and 2 LOWs from Claude's summary; a second dispatch logged `ledger already filed as #23, skip` | Lesson: non-blocking notes live in two places (inline threads and the PASS summary body, e.g. #16), so the ledger reads both; Claude repeats an inline MEDIUM across review rounds, which shows up as two threads until one is resolved.

- [2026-09-17] sufnevan-sketch/evan-workspace PR #2 (chore/ branch, install itself) | `ci / branch-name` + `ci / verify` green on first run (verify.ps1 output visible in CI), `codex / codex-review` correctly skipped for chore/, `claude / claude-review` failed in 2s: "Secret CLAUDE_CODE_OAUTH_TOKEN is required, but not provided" because no secret was set yet | Lesson: set both secrets BEFORE opening PR 1, or expect one `gh run rerun` after setting them. Reusable-workflow calls from a private repo to this public repo resolve with no extra settings.
- [2026-09-22] gosuperlab/website PR #119 (chore/, install itself) + PRs #120–#123 (wo/*, solo-harness) | install green first try with `setup: node-pnpm` + a new `scripts/verify.ps1` (pnpm verify + Playwright e2e under MOCK_EXTERNALS=1, 7m51s); the workflow-changing PR was correctly skipped by claude-review and hand-merged. Over the next 6 hours the harness shipped four wo/* PRs: `claude / claude-review` produced 9 CHANGES REQUESTED verdicts (all real: unscoped CHECK constraint, stuck `running` jobs, unchecked write errors, photo import wiping on re-claim, docs contradicting the repo) before each PASS, and the gate correctly left every wo/* PR to ship.ps1 | Lesson: the repo predated the template and had never been in the 2026-09-17 install batch; ship.ps1 needed two fixes to live with the template: read the verdict from the `AUTO-REVIEW:` PR review (not a comment), and wait for GitHub to register the pushed head before `gh pr checks` (it returned the previous head's red review for ~90 s). Codex review never fired: wo/* and chore/ are outside its branch types, so the second-reviewer path is still unexercised on this repo.
