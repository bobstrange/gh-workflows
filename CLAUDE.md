# gh-workflows

Shared CI (reusable workflow) and git hooks (lefthook remote config) consumed by my
other repositories via the moving `v1` tag. Changes here propagate to every consumer,
so treat every edit as a cross-repo change.

## Release convention (required after every merged change)

1. Merge to `main` (CI must be green — this repo consumes its own lint workflow)
2. Run `make release` (defaults to a patch bump; `make release BUMP=minor` for new
   features, `BUMP=major` for breaking changes). The script tags `v1.x.y`, force-moves
   the major tag to it, and pushes both — never move `v1` by hand

A merged change that is not tagged reaches nobody: consumers only follow `v1`.
Breaking changes (removing a linter, renaming the job, changing required inputs) go to
`v2.0.0` — consumers stay on `v1` until they opt in. Before one, enumerate the blast
radius (CI callers and lefthook remotes both reference this repo by name):

```sh
gh search code --owner bobstrange "bobstrange/gh-workflows" \
  --json repository --jq '[.[].repository.nameWithOwner] | unique | .[]'
```

## Consumer contract (do not break within v1)

- Workflow paths `.github/workflows/lint.yml` and `dependabot-auto-merge.yml`, callable
  with **zero required inputs**. New inputs stay optional and default to the current
  behavior, so the zero-input call never changes meaning
- Job name `lint` (consumers' required-status-check rulesets reference it as
  `lint / lint`)
- Repo-local pins (`package.json` + **npm** lockfile) win over the inline fallback
  pins; pnpm/yarn repos silently get the fallbacks. Exception: CI's markdownlint and
  actionlint are marketplace actions, so their versions follow the pinned action (the
  markdownlint hook does prefer a repo-local `markdownlint-cli2`)
- Consumer configs win over the built-in fallbacks: yamllint / markdownlint fall back
  to a relaxed 120-column config only when the repo has none
- A consumer with its own `.secretlintrc.json` must also pin `secretlint` and every
  referenced rule in its `package.json` — the npx fallback has only secretlint's
  built-in rules
- Hook names in `lefthook/common.yml` keep their `common-` prefix (collision-safety
  with consumer configs); hooks are never stricter than CI (markdownlint / yamllint
  hooks stay inactive in repos without a config). Exception: `common-trailing-whitespace`
  checks every file type where CI only covers prettier's, because leftover conflict
  markers are worth blocking at commit time
- The `CLAUDE.md size` limit is set in `lint.yml` and mirrored in `common.yml`
- `uses:` refs are locked by `.github/workflows/actions.lock`, which also governs
  consumers' `lint.yml` runs — regenerate it with `gh actions-lock`, never hand-edit;
  checkout keeps `persist-credentials: false`

## Version pins

This repo's own `package.json` pins are Dependabot-managed and dogfood the
workflow's npm path. The **inline** fallback pins are not: prettier / secretlint /
yamllint in `lint.yml` (`env:` block) and prettier / secretlint / markdownlint-cli2
in `lefthook/common.yml` are mirrors. When Dependabot moves `package.json` or
`requirements.txt`, run `make sync-pins` on the bump branch to rewrite the mirrors
from the managed sources — the `pins` CI job stays red until they match.

`common-shellcheck`'s file selection must stay a subset of CI's action-shellcheck;
`scripts/test-shellcheck-selection.sh` gates that, goes red when the action's pin moves,
and says what to re-check.
