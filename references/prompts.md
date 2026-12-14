# Codex prompts for the simplify loop

Fill in the `<...>` parts. Codex remembers nothing between rounds, so every
prompt repeats the header with the current settled decisions.

## Header

```
Repo: this directory (<PR owner/repo#n | combined PRs, see below>, <stack>).
Do NOT modify tracked files, do NOT commit or push. Scratch files only under
<scratch dir>. Checks: <gates, env vars, what not to run (generated code,
DB resets)>.

Problem: <a few lines, from the issue or PR body, not from the diff>.
Target: `git diff origin/<base>...HEAD` (HEAD <sha>).
Extra focus: <from the user, or omit>.

Rules:
- Scope is what the target introduced, plus small, clearly useful cleanups
  in a function or file it already edits. Larger work on older code is a
  follow-up, not a finding.
- Stay within the stated rules of the system; do not invent edge cases
  beyond them.
- Verify every claim against the code (file:line). Prove code changes in a
  scratch copy with the checks above.
- Readability and the file's conventions beat a saved line. No style churn.

Settled decisions (only reopen with a concrete new argument):
- <decision>: <reason>
```

## Round A

```
<header>

Applied on top of the PR:
- A1 <commit>: <what and why>
Skipped on purpose:
- S1 <finding>: <reason>
<From round 2: "Your round-<k> proposals were applied in <commits>, with
these deviations: (a) ... because ...">

Question: do you AGREE with this result, looking high-level at what the
target tries to solve and whether that can be done smarter or smaller?
Judge every skip and deviation too.

First line exactly `AGREE` or `DISAGREE`. Then numbered points: the claim,
CONFIRMED or REFUTED with file:line, and any change you propose with its
net LoC.
```

## Round B

```
<header>

Do your own simplify pass over the target as it stands now. High-level
first: is this the smartest, smallest way to solve the problem? Then reuse
(existing helpers, stdlib, platform features), simplification, efficiency,
comments that describe the diff instead of the code, and test size.

Every proposal: file:line, the change as a snippet, net LoC, whether
behaviour changes, and the evidence (a test run, a surviving mutation, a
measurement). Only proposals you would defend.

Last line exactly `FINDINGS: <n>`, counting the proposals you recommend
applying (0 if nothing is left).
```

## Combined round

```
<header>

Your last proposals were applied in <commits>, with these deviations:
(a) ...

(1) Do you AGREE with how they were applied, including the deviations?
(2) One more simplify pass over the whole target (now +<a>/-<b> over <n>
files): reuse, simplification, efficiency, altitude, test size.

Answer `VERDICT: AGREE` or `VERDICT: DISAGREE`, then `NOTHING LEFT` or a
ranked list of proposals (file:line, exact change, why, LoC, evidence).
```

## Combined PRs

In the header, replace the Problem and Target lines with:

```
Target: the combined result of PRs <#a ... #z>, merged between BASE <sha>
and LAST <sha>, plus my commits on top: `git diff <BASE>..HEAD`
(my part only: `git diff <LAST>..HEAD`).
Problem: what those PRs tried to solve together: <a few lines>. Look above
all at the big picture: could the whole set be solved smarter, with less
code or fewer concepts?
```

## Text fact-check

For a rewritten PR body or a reply that argues a review finding away. Run
it separately, in parallel with other work.

```
Repo: this directory. Do NOT modify anything.
Check this text against `git diff origin/<base>...HEAD`: <path>.
For every sentence: CONFIRMED or REFUTED with file:line. Flag overstatements
and anything the diff does not show, and give the corrected sentence.
Keep the existing voice: plain English, no bold, no added hedging.
```
