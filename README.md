# renovate-config

Shared Renovate preset with four lanes (at most one open PR per lane) and a 3-day release cooldown:

- **`renovate/patch-minor` (daily, automerge):** all patch, minor, digest, and pin updates grouped into one PR; merges itself once CI checks pass.
- **`renovate/lock-file-maintenance` (Mondays, automerge):** weekly lockfile refresh.
- **`renovate/major-weekly` (Mondays, human review):** all major updates and git submodules together.
- **`renovate/node` (Mondays, human review):** `.nvmrc`, `Dockerfile` `FROM node:`, and `@types/node` in one PR (leaving `engines.node` `>=` floors untouched).

## Usage

Add a 4-line `renovate.json` to any repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dalmaer/renovate-config"]
}
```

### Optional per-repo overrides

Set a local timezone (defaults to UTC) or ignore internal workspace packages in monorepos:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dalmaer/renovate-config"],
  "timezone": "America/Denver",
  "packageRules": [
    {
      "matchPackageNames": ["@my-scope/**"],
      "enabled": false
    }
  ]
}
```

## Exact apps: lockfile repair

Exact apps link their `@exact/*` packages with `file:` paths into a pinned Exact checkout outside the repository, which Renovate's clean clone doesn't have. So Renovate can't refresh `bun.lock` or `package-lock.json`: it leaves them stale, empties their `@exact` entries, or fails `renovate/artifacts`.

`.github/workflows/exact-lockfile.yml` is a reusable workflow that fixes this on each Renovate PR. It checks out Exact at the commit in the app's `exact.json`, at the path `package.json`'s links expect, refreshes the lockfiles, and commits them to the PR. It runs again after every rebase and commits only when something changed. The comment at the top of the file shows the caller to add to an app. An app that isn't at the repository root passes `app-dir` (its folder) and, for any other `package-lock.json` to keep current such as a website's, `npm-dirs`. The preset lists the Actions bot in `gitIgnoredAuthors`, so Renovate keeps rebasing and automerging a branch the workflow has committed to.

An app that adds the caller also extends `github>dalmaer/renovate-config:exact` after the default preset. `exact.json` turns off Renovate's own lockfile update (`skipArtifactsUpdate`) and its standalone weekly lock-file refresh, so Renovate doesn't fail `renovate/artifacts` on a lockfile the workflow will write:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dalmaer/renovate-config", "github>dalmaer/renovate-config:exact"]
}
```

`ignorePaths` also skips `**/vendor/**`: vendored code (such as ledger-look) is refreshed only by its own sync script. A repository that sets its own `ignorePaths` replaces this list, so it should repeat these entries.
