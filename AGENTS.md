# AGENTS.md

Composite GitHub Actions for Lunar, used as `earthly/lunar-actions/<action>@main`. The CI/CD Tracer action is in [earthly/lunar-ci-tracer](https://github.com/earthly/lunar-ci-tracer), not here.

## Commands

- There is no build, package manifest or linter config. `sync-config` and `sync-manifest` are YAML with inline bash; `install` and `record-release` each run a script next to their `action.yml`.
- Test the scripts locally: `install/test.sh` and `record-release/test.sh`. They need no network or Hub, and CI runs both.
- Lint the scripts, as CI does: `shellcheck install/*.sh record-release/*.sh`.
- Test: the `tests` job in [.github/workflows/ci.yml](.github/workflows/ci.yml) runs `./sync-config` against the fixtures in `tests/sync-config/`. It runs only on a GitHub runner, on pushes and pull requests to `main`. Read the result with `gh pr checks <pr>`.
- Syntax-check the fixtures (not the actions) locally: `(for f in tests/sync-config/bin/curl tests/sync-config/lunar; do bash -n "$f" || exit 1; done)`.
- Optional, if installed: `actionlint .github/workflows/ci.yml`. It checks the workflow file only, not the `action.yml` files.

## Done means

- `sync-config` input added or changed: `sync-config/action.yml` and the Inputs table in [README.md](README.md) agree, and `tests` is green.
- Arguments or environment that `sync-config` passes by default changed: `tests/sync-config/lunar` and the CI step's `with:` match the new call.
- `lunar-version` changed in CI: the release URL in `tests/sync-config/bin/curl` matches it.
- Change to how `sync-config` installs or calls the Lunar CLI: also a run of a real config repo's sync workflow pointed at your branch, linked in the PR. That needs a Hub token; if you don't have one, ask the requester to run it.
- New `sync-config` behaviour: a CI step in `ci.yml` exercises it against the fixtures in `tests/sync-config/`.
- `install` or `record-release` input added or changed: its `action.yml`, its script and its Inputs table in [README.md](README.md) agree, and its `test.sh` covers the change.

## Conventions

- PR titles include the Linear ticket, as in `[ENG-xxxx] <summary>`; Lunar's `ticket-present` check fails a PR without one.
- `lunar.yml` is this repo's own Lunar component metadata and carries the `soc2` tag.

## Ask first / never

- In `run:` blocks, read inputs from the step's `env:` as `"$VAR"`, not `${{ inputs.* }}` ([GitHub: use an intermediate environment variable](https://docs.github.com/en/actions/reference/security/secure-use#use-an-intermediate-environment-variable)); add flags to the `ARGS` array.
- `sync-manifest/` is a separate copy, not a wrapper, and still has users (pantalasa/lunar). Ask before changing it; by default change `sync-config/` only.
- Ask before renaming or removing an input or changing its default or the action's default behaviour; consumers pin `@main` or a SHA.
- Never put a real token in a workflow file. Use a repository secret ([GitHub: use secrets](https://docs.github.com/en/actions/reference/security/secure-use#use-secrets-for-sensitive-information)).
