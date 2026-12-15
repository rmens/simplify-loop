---
name: simplify-loop
description: "Simplify a pull request (or the combined result of a set of merged PRs) until nothing is left: run /simplify, have codex check whether it AGREEs, then have codex do its own simplify pass and judge each proposal yourself, round after round, until codex agrees and has no proposals left. High-level first: can the problem be solved smarter or smaller? Optionally marks the PR ready and follows up CodeRabbit. Use when the user asks for a simplify loop, asks to /simplify a PR and have codex check whether it agrees, or wants a PR simplified until nothing is left."
user-invocable: true
argument-hint: "<PR link(s) | owner/repo#n | merged PRs since <date> on owner/repo> [ready] [coderabbit] [extra focus]"
---

# Simplify loop

The request this skill implements:

> Run /simplify on this PR, then ask codex whether it agrees. If it does,
> send codex out to simplify your work, and judge whether you agree with it.
> Until nothing is left. Look high-level at the problem the PR tries to
> solve and whether that can be done smarter.

Two codex rounds alternate. In round A codex checks your work and answers
`AGREE` or `DISAGREE`. In round B codex simplifies the current state itself
and ends with `FINDINGS: <n>`. You judge both. The loop is done when codex
agrees and has no proposals left on the same commit.

## Arguments

- One or more PRs: a URL, `#n` (repo from the current directory) or
  `owner/repo#n`. Several PRs run in parallel, each in its own worktree.
- A set of merged PRs ("the PRs of today and yesterday", "#750 to #771").
  See [Combined PRs](#combined-prs).
- `ready`, or a request to take the PR out of draft: mark it ready at the
  end, if it is still a draft.
- `coderabbit`, or a request to follow up CodeRabbit: step 5.
- Anything else is extra focus. It goes into /simplify and into the header
  of every codex prompt.

## Step 0: Set up

1. `gh pr view <url> --json number,title,body,author,baseRefName,headRefName,headRefOid,headRepository,headRepositoryOwner,isDraft,maintainerCanModify,closingIssuesReferences`.
   Read the linked issue if there is one, else the PR body and the request.
   Write down the problem the PR solves in a few lines. Every prompt starts
   from that problem, not from the diff.
2. If the branch is checked out in another worktree or shows up in a recent
   session, check whether someone is still working on it. If so, stop and
   ask.
3. Make a new worktree in your own scratchpad from the exact PR head:
   `git fetch origin pull/<n>/head:simplify-<n> && git worktree add <scratchpad>/wt-<n> simplify-<n>`,
   then check that `HEAD` equals `headRefOid`. Never write in the user's
   checkout and never reuse a worktree another session made.
4. Diff against `origin/<baseRefName>...HEAD`, never a local branch.
5. Run the project's own gates once (Makefile, package scripts, CI
   workflow) and record the baseline. Report a red baseline, do not fix it
   silently.

## Step 1: Your simplify pass

Invoke the `simplify` skill and name the target explicitly:

```
Target: git diff origin/<base>...HEAD in <worktree> (PR <repo>#<n>).
Problem it solves: <...>. Look high-level first: is this the smartest,
smallest way to solve that problem? Then reuse, simplification,
efficiency. <extra focus>
```

Without the skill, launch four read-only agents in one message (reuse,
simplification, efficiency, altitude) and apply the result yourself.

Apply what holds, and write down one reason for each finding you skip.

- Evidence fits the claim. A behaviour fix gets a test that fails on the old
  code and passes on the new. Before removing a test as a duplicate, check
  that the remaining tests still catch the mutation it guarded. Data or
  copy changes need no new test.
- Before adding a guard, look for an existing check that already covers the
  case. Count net lines (production and tests) and extra database queries
  against the PR head.
- Readability and the file's own conventions beat a saved line.
- Gates, then commit. Conventional message, author is the user, no AI
  attribution.

## Step 2: Round A

Use the [round A template](references/prompts.md#round-a). Run codex (see
[Codex runs](#codex-runs)), then verify every claim yourself (read the
code, do the arithmetic, run the test) before acting on it.

- `DISAGREE` with evidence: apply it, or revert your own change if codex
  shows it was wrong. Gates, commit, round A again on the new commit.
- `DISAGREE` without new evidence (taste, an edge case outside the stated
  rules): send your reason back on the same commit as a settled decision.
  If it stays a real disagreement after that, ask the user.
- `AGREE`: round B.

## Step 3: Round B

Use the [round B template](references/prompts.md#round-b). Judge every
proposal yourself.

- Take what is smaller, clearer or more correct, with the evidence from
  step 1.
- Reject with a concrete reason: a convention used elsewhere in the file,
  signature churn for the same logic, older code that belongs in a
  follow-up, an invented edge case. Equal line count alone is no reason.
- Codex diffs can carry stray hunks from its own experiments. Apply by
  hand, never `git apply` a codex patch blindly.

Commit what you took and go back to step 2. If you rejected everything,
send the reasons back on the same commit instead. The loop is done when one
commit has an `AGREE` and no proposals left. Once rounds get small, one
prompt can ask both questions ([combined template](references/prompts.md#combined-round)).

## Keeping it finite

There is no round cap, and small or test-only rounds are no reason to stop: the
loop ends only on `AGREE` with no proposals left. These rules make it converge.

- Scope: what the PR introduced, plus small, clearly useful cleanups in a
  function or file the PR already edits. Larger work on older code becomes
  a follow-up PR or issue. State this in every prompt from round 1.
- Settled decisions go into every prompt, with "only reopen with a concrete
  new argument".
- No invented edge cases. A constructible but unrealistic case is a known
  limit, not a reason for code.
- When a second round lands in the same area, stop patching per finding.
  Name the general rule that covers the class, write it yourself, and ask
  codex to judge the rule.
- A round without new evidence ends the argument: decide, and report the
  disagreement and why you overruled it.

## Codex runs

```bash
P="$SCRATCH/codex-$N-a1"                 # one name per round
mkdir -p "$P-scratch"
git -C "$WT" rev-parse HEAD > "$P.head"; git -C "$WT" status --short > "$P.status"
codex exec --yolo -C "$WT" -o "$P-result.md" - < "$P.md" > "$P.log" 2>&1
```

- Start it with the Bash tool's background mode, so you get its exit status
  when it finishes. The prompt comes from the file on stdin, so codex does
  not wait for more input.
- Every prompt says: do not modify tracked files, do not commit or push,
  scratch files only under `$P-scratch`. `--yolo` lets codex run tests and
  mutations.
- About a minute after the start, check once that the log grew. If it did
  not, stop the run and find the cause. No `timeout` around a round; give
  one status line about once a minute.
- Afterwards compare `HEAD` and `git status --short` with the saved files.
- Empty `-o` file: read the log tail. A 403 about fast mode is fixed per
  run with `-c 'service_tier="default"'`.
- Independent checks (another PR, a text fact-check) run as separate
  parallel runs. Round B always waits for round A.

## Step 4: Publish

1. Final gates on the last commit. Check the author and message of every
   new commit: no AI trailers, because a squash copies them to main.
2. Push only when the request asked for a published result (ready,
   CodeRabbit follow-up, or "push") or the user said so. Otherwise keep it
   local and ask.
3. Push as a fast-forward to the PR's head repository and branch:
   `git push <head repo url> HEAD:<headRefName>`. If the head moved, fetch
   it, merge it in (no force push), and rerun the gates and round A on the
   result.
4. If other PRs are stacked on this branch, dry-run merge them and report
   conflicts.
5. If the PR text no longer matches the diff, rewrite the affected
   sentences in plain English, have codex fact-check them in a separate
   run, check the file is not empty, then `gh pr edit --body-file`. No
   review history in the body.
6. With `ready`: `gh pr ready <url>` if it is a draft.
7. Questions and decisions for the user go through AskUserQuestion, not
   into the PR text.

## Step 5: CodeRabbit

1. Wait for green CI, then for a CodeRabbit review of the head commit.
   Read the whole message, including collapsed details: "review skipped" or
   "rate limited" means the commit is not reviewed. Request
   `@coderabbitai full review` when needed.
2. For each finding, check in the code whether it holds. Fix real ones with
   the same rules, and run round A on any non-trivial fix before pushing.
   Reply inline to every finding, also the fixed ones (commit and how it
   was checked). Have codex fact-check replies that argue a finding away.
3. After a fix push, repeat until a full review of the head has no open
   findings, or report what is still open.
4. Never merge unless the user asks.

## Combined PRs

For "simplify the combined result of these merged PRs":

1. Resolve the dates in the user's timezone, list the merged PRs, and show
   the list. Pin two commits: `BASE` (the default branch just before the
   first PR) and `LAST` (the last merge).
2. Branch from `LAST` in a new worktree. Every round looks at
   `git diff BASE..HEAD` (the whole set with your changes); measure your
   cleanup with `LAST..HEAD`.
3. The main question is the big picture: could the set as a whole be solved
   smarter, with less code or fewer concepts?
4. Use the [combined PRs header](references/prompts.md#combined-prs) in
   the prompts.
5. At the end, ask whether to open a new PR. Skip the ready step.

## Report (in the user's language)

Per PR, short: verdict and final commit, net change (production and
tests), gates, CI and CodeRabbit state, pushed or local, rounds in one line
each, what was rejected on purpose and why, and open disagreements. Say
which codex claims you verified yourself.
