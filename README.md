# lunar-actions

Reusable GitHub Actions for [Lunar](https://docs.earthly.dev/) — Earthly's CI guardrails platform.

## Actions

For attaching the Lunar CI/CD Tracer to a CI job (formerly `lunar-actions/attach` and `earthly/lunar-ci-action`), use [`earthly/lunar-ci-tracer`](https://github.com/earthly/lunar-ci-tracer) — properly versioned, node20-based, and the action documented in the [GitHub Actions (Managed)](https://docs-lunar.earthly.dev/install/ci-tracer/github-actions-managed) install guide.

### `sync-config`

Tells Lunar Hub to pull the latest config (manifest + snippets) from your config repo. Run this on every push to `main` of the config repo.

```yaml
- uses: earthly/lunar-actions/sync-config@main
  with:
    manifest-url: github://my-org/my-config-repo@main
    hub-token: ${{ secrets.LUNAR_HUB_TOKEN }}
    hub-host: hub.example.com
    lunar-version: v1.1.2
    rerun-code-collectors: "true"  # optional
    rerun-catalogers: "false"       # optional
```

#### Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `manifest-url` | yes | — | Config repo URL, `github://<org>/<repo>@<branch>` |
| `hub-token` | yes | — | Lunar Hub API token |
| `hub-host` | yes | — | Lunar Hub hostname |
| `lunar-version` | yes | — | Lunar CLI version tag (see [lunar-dist](https://github.com/earthly/lunar-dist/tags)) |
| `hub-grpc-port` | no | `443` | gRPC port on the Hub |
| `hub-http-port` | no | `443` | HTTP port on the Hub |
| `rerun-code-collectors` | no | `false` | Rerun affected code collectors after pulling |
| `include-pr-commits` | no | `false` | When rerunning collectors, also process PR commits |
| `pr-max-age-days` | no | `5` | Ignore PR commits older than this when rerunning collectors |
| `rerun-catalogers` | no | `false` | Rerun global catalogers after pulling. Per-component catalogers (`component-repo` / `component-cron`) are unaffected and continue to run on their own hooks. **Requires lunar v1.1.2+.** |
| `log-level` | no | `debug` | Lunar log level |
| `lunar-binary-path` | no | `/usr/local/bin/lunar` | Filesystem path to install the Lunar CLI. Override on self-hosted runners that can't write to `/usr/local/bin`. |

These inputs map 1:1 to the equivalent flags on `lunar hub pull`. See the [CLI reference](https://docs.earthly.dev/lunar/lunar-cli) for behavior details.

### `sync-manifest` (deprecated)

Kept as an alias for `sync-config` so existing pinned references keep working. New workflows should use `sync-config`. Will be removed in a future release.

## Versioning

Pin to `@main` for the latest, or to a commit SHA if you want a stable reference. The repo has no release tags.
