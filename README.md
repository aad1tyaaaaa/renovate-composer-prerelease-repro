# Renovate: Composer `allowedVersions` drops prereleases inside the range

Minimal reproduction for [renovatebot/renovate discussion #48376](https://github.com/renovatebot/renovate/discussions/48376).

## Setup

- `composer.json` pins `twig/twig` to `4.0.0-alpha1`. The newest release on Packagist is `4.0.0-beta1`.
- `renovate.json` limits `twig/twig` with `"allowedVersions": "^4.0"`.

## Current behavior

Renovate proposes no update. It treats `4.0.0-beta1` as outside `^4.0`, because Composer versioning's `matches()` uses npm semver rules for prereleases.

## Expected behavior

Renovate proposes `4.0.0-beta1`. In Composer (composer/semver 3.6.0), `^4.0` is `>=4.0.0.0-dev <5.0.0.0-dev`, so `4.0.0-beta1` satisfies it. Without `allowedVersions`, Renovate already proposes `4.0.0-beta1`.

## Running it

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=lookup
```

- Renovate `main`: `0 flattened updates found`
- With the fix: `newVersion: "4.0.0-beta1"`
