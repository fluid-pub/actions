# fluid-pub/actions

Reusable GitHub Actions workflows for **Fluid execution agents** and **probes**. Publish this repository to GitHub as **`fluid-pub/actions`**, then tag **`v1`** (and later `v2`, …) so consumers can pin:

```yaml
uses: fluid-pub/actions/.github/workflows/go-workload-release.yml@v1
```

## Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| [`go-workload-ci.yml`](.github/workflows/go-workload-ci.yml) | `workflow_call` | `go test`, `gofmt` check, linux amd64 smoke build |
| [`go-workload-release.yml`](.github/workflows/go-workload-release.yml) | `workflow_call` | Semver tag → GHCR image (`linux/amd64` + `linux/arm64`) + GitHub Release binaries |

Release contract (same as control plane):

- Git tag **without** `v` prefix, e.g. `0.1.20`, optional prerelease `0.1.20-rc.1`
- Tag must equal `var Version = "..."` in [`cmd/version.go`](../probes/core/version/version.go) next to `cmd/main.go`

## Consumer repository layout

Each **`agent-*`** / **`probe-*`** repo (public) should contain:

1. **Git submodule** `core/` → `fluid-pub/agent-core` or `fluid-pub/probe-core`
2. `go.mod` with `replace fluid/.../core => ./core` (the release workflow rewrites this for CI)
3. Root **`Dockerfile`** (from [`templates/Dockerfile.go-workload`](templates/Dockerfile.go-workload))
4. **`.dockerignore`** (from [`templates/dockerignore.go-workload`](templates/dockerignore.go-workload))
5. Thin callers under `.github/workflows/` (see [`templates/`](templates/))

Copy [`templates/consumer-release-on-semver-tag.yml`](templates/consumer-release-on-semver-tag.yml) and [`templates/consumer-ci.yml`](templates/consumer-ci.yml), then set `workload_kind`, `binary_name`, and `core_repository`.

## Release outputs

For tag `X.Y.Z` on repo `probe-confluence`:

| Output | Location |
|--------|----------|
| Container image | `ghcr.io/fluid-pub/probe-confluence:X.Y.Z` (+ `X.Y`, digest multi-arch) |
| Binary | GitHub Release asset `confluence-probe-linux-amd64` |
| Checksums | GitHub Release `SHA256SUMS.txt` |

Helm [`fluid-workload`](../charts/fluid-workload/) installs the GHCR image; bare-metal installs download assets from **GitHub Releases** (no `releases.fluid.pub`).

## Tag permissions (organization)

Public agent/probe repositories use a **repository ruleset** (Terraform: [`infrastructure/github`](../../infrastructure/github/)) so only members of the **`release-managers`** team can create semver tags. Everyone else can still open PRs on `develop`.

Add usernames via `release_manager_usernames` in a local `terraform.tfvars` (not committed).

## First-time operator checklist

1. Push this tree to `fluid-pub/actions` on GitHub.
2. Create tag **`v1`** on `actions` (moving tag policy: prefer new minor tags for breaking workflow changes).
3. `terraform apply` in `infrastructure/github` (repo + rulesets + public visibility).
4. Initialize `core` submodule in each workload repo; align `probe-core` / `agent-core` tags with workload tags when releasing.
5. Push semver tag on a workload repo only after `cmd/version.go` matches.

Monorepo templates live under [`code/probes/_template`](../probes/_template/) and [`code/agents/_template`](../agents/_template/) until each module is split to its own GitHub repository.
