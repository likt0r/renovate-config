# renovate-config

Shared Renovate presets for personal repositories.

## Presets

### `github>likt0r/renovate-config` (`default.json`)

Base preset extending `config:recommended` with:

- **Exact version pinning** (`rangeStrategy: "pin"`) and **Docker digest pinning** (`docker:pinDigests`, picks up base-image patch & OS security rebuilds)
- **3-day release cooldown** (`minimumReleaseAge: "3 days"`) with `internalChecksFilter: "strict"`
- **3-day cooldown enforced on vulnerability alerts** (`vulnerabilityAlerts.enabled: true`, `vulnerabilityAlerts.minimumReleaseAge: "3 days"`)
- **Lockfile maintenance enabled** (`lockFileMaintenance.enabled: true`)
- **Conventional commit messages always on** (`:semanticCommits`). Renovate would otherwise guess from the repo's recent commits and fall back to plain titles like "Update dependency x", which release-please ignores
- **`fix(deps)` commit type for runtime and Docker updates** (`dependencies`, `optionalDependencies`, `dockerfile`, `docker-compose`), triggering `release-please` patch releases while `devDependencies` remain `chore`
- **Automerge of non-major updates after green CI** (`minor`, `patch`, `pin`, `pinDigest`, `digest`, `lockFileMaintenance`). Renovate merges the PR itself (`platformAutomerge: false`, `automergeStrategy: "squash"`) once every check on it has passed, so repos need no required checks. Major updates stay manual. A repo using this preset must run its CI on Renovate branches (on `pull_request` or on push to every branch); Renovate never merges a PR whose checks failed.

### `github>likt0r/renovate-config:npm` (`npm.json`)

npm-specific preset adding:

- Exact version pinning (`rangeStrategy: "pin"`) and 3-day release cooldown (`minimumReleaseAge: "3 days"`) scoped to `matchManagers: ["npm"]`
- npm lockfile deduplication (`postUpdateOptions: ["npmDedupe"]`)

## Usage

Place `github>likt0r/renovate-config` after framework presets in `extends` so its pinning and cooldown rules override preset defaults:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>nuxt/renovate-config-nuxt",
    "github>likt0r/renovate-config",
    "github>likt0r/renovate-config:npm"
  ]
}
```
