# renovate-config

My [Shareable Config Presets](https://docs.renovatebot.com/config-presets/).

## Usage

```json
{
  "extends": [
    "github>berquerant/renovate-config"
  ]
}
```

Because this preset enables `automerge: true`, consider pinning to a release tag when strict change control is required:

```json
{
  "extends": [
    "github>berquerant/renovate-config#v0.0.1"
  ]
}
```

## Key Policies (`default.json`)

This preset extends `config:recommended` and prioritizes low-noise weekend updates, supply-chain cooldowns, and minimal manual review for low-risk updates:

- **Schedule & concurrency**: Runs on `schedule:weekends` in `Asia/Tokyo` with `:noUnscheduledUpdates`, `:prHourlyLimitNone`, and `prConcurrentLimit: 20`.
- **Dashboard & noise reduction**: Disables the Dependency Dashboard (`:disableDependencyDashboard`) and changelog fetching (`fetchChangeLogs: "off"`).
- **Labels**: Adds the `renovate` label to all PRs (`:label(renovate)`) plus update-type labels (`digest`, `pin`, `patch`, `minor`, `major`).
- **Range & pinning**: Uses `rangeStrategy: "bump"` and `helpers:pinGitHubActionDigests` to pin GitHub Actions to commit SHAs.
- **Automerge**: Sets `platformAutomerge: true` and enables `automerge: true` for all `patch` updates and for `github-actions` `minor` updates.
- **Release age gate**: Enforces `minimumReleaseAge: "3 days"` with `minimumReleaseAgeBehaviour: "timestamp-required"` and `internalChecksFilter: "strict"`.

## Prerequisites & Caveats

- **GitHub automerge requirements**: To use `platformAutomerge: true` safely, enable **Allow auto-merge** in the consumer repository settings and configure required status checks via branch protection or rulesets.
- **Pending updates without timestamps**: Because `minimumReleaseAgeBehaviour: "timestamp-required"`, `internalChecksFilter: "strict"`, and `:disableDependencyDashboard` are combined, updates from datasources that do not expose a release timestamp remain pending without opening a PR or appearing on a dashboard. If a consumer repository relies on such datasources, override it locally:

  ```json
  {
    "extends": [
      "github>berquerant/renovate-config"
    ],
    "minimumReleaseAgeBehaviour": "timestamp-optional"
  }
  ```

- **Using with `actions.lock`**: `helpers:pinGitHubActionDigests` rewrites `uses:` lines in workflow files to commit SHAs, whereas GitHub workflow dependency lockfiles (`.github/workflows/actions.lock`) record commits separately alongside version tags. If a consumer repository uses `gh-actions-lock`, adjust or override `helpers:pinGitHubActionDigests` as needed.
