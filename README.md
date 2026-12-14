# simplify-loop

Agent skill that simplifies a pull request until there is nothing left to
simplify.

It runs `/simplify` on the PR, starting from the problem the PR solves.
Codex then checks the result, and after that looks for further changes
itself. Each proposal is taken with evidence or rejected with a reason, and
the rounds repeat until codex agrees and has nothing left.

It also works on the combined result of a set of merged PRs. At the end it
can mark the PR ready for review and follow up CodeRabbit.

## Install

```bash
git clone https://github.com/rmens/simplify-loop ~/.claude/skills/simplify-loop
```

## Use

```
/simplify-loop https://github.com/owner/repo/pull/123
/simplify-loop owner/repo#123 ready coderabbit
/simplify-loop merged PRs of today and yesterday on owner/repo
/simplify-loop #123 focus on the retry logic
```

Requires `gh` (authenticated) and `codex`. Uses the `/simplify` skill when
it is there, else four parallel review agents.
