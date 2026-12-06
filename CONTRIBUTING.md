# Contributing to mirops-compat

Thanks for keeping the matrix accurate — Mirops upgrade analysis uses it to tell whether each add-on supports the target Kubernetes version, so **every rule must trace to an official source.** Contributions of all kinds are welcome: bug reports, features, and docs.

By participating you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## The ecosystem

Mirops keeps a live mirror of your Kubernetes cluster — every workload, Service, volume and add-on, what
depends on what, and what is broken right now — so you know what a failure or a change would break
before it happens. It's a few repositories that work together:

| Repo | What it is |
| --- | --- |
| **mirops** | The operator. Keeps the live **ClusterMirror** — the cluster's dependency graph and what's at risk right now — and publishes it as a report; runs upgrade analysis when it's turned on. |
| **mirops-cli** | `mirops scan` — checks a change, a namespace's state or a Kubernetes upgrade against those reports, in CI. |
| **mirops-action** | The GitHub Action that installs the CLI and runs `mirops scan` in a workflow. |
| **mirops-headlamp-plugin** | The Headlamp plugin that shows the mirror and the upgrade analyses. |
| **helm-charts** | The Helm chart that installs the operator. |
| **mirops-compat** (this repo) | The community add-on ↔ Kubernetes compatibility matrix that upgrade analysis checks add-ons against. |

Only compatibility data lives here; how the operator uses it lives in **mirops**.

## Getting started

Prerequisites: `make` and Python 3 with `pip install -r requirements-dev.txt` (PyYAML and
`check-jsonschema`).

```bash
make validate    # schema-check every addons/*.yaml
make build       # merge them into dist/matrix.yaml
```

## Making a change

1. **Fork** and branch from **`main`**.
2. Edit (or add) `addons/<name>.yaml` — one file per add-on, which keeps PRs conflict-free:
   - `name` — kebab-case id; must match what the Mirops collector detects.
   - `source` — **required**. The official vendor support/compatibility table you took the ranges from.
   - `lastVerified` — `YYYY-MM` when you confirmed the ranges against `source`.
   - `rules` — `addonRange` (the add-on versions) → `k8sRange` (the Kubernetes versions they support).
     Ranges use blang/semver syntax (`>=1.30.0 <1.31.0`, `>=1.32.0 <=1.36.0`).
   - Mark any rule you **could not** confirm against `source` with `bestEffort: true`.
3. Run `make validate`.
4. Open a PR **against `main`** with a Conventional Commits title. CI validates the schema and builds the
   merged matrix; a maintainer confirms the `source`.

### Rules of thumb

- **Cite the vendor, not a blog.** `source` should be the project's own support page.
- **Don't invent ranges.** If unsure, mark `bestEffort: true` and say so in the PR.
- **Keep ranges tight.** Prefer explicit minor bounds over open-ended `>=` where the vendor gives them.
- **Removed add-ons** (archived/EOL projects) can stay with a note in the PR; users still run them.

### Commit & PR conventions

PR titles follow **[Conventional Commits](https://www.conventionalcommits.org/)**. Pull requests are
squash-merged, so the title becomes the commit on `main`:

```
feat: …      # a new feature
fix: …       # a bug fix
docs: …      # documentation only
ci: …        # CI and release workflows
refactor: …  # no behavior change
test: …      # tests only
chore: …     # tooling, dependencies
```

Here the title doesn't pick a version — the matrix does (see below).

## How releases work

A merge to `main` that changes the matrix is the release. CI builds `dist/matrix.yaml` and, when it
differs from the one published as `latest`, publishes the OCI artifact to
`ghcr.io/miropshq/mirops-compat:vYYYY.MM.DD` and moves `:latest` to it. The tag is the **UTC date of the
upload** — two releases on the same day overwrite the same tag.

Only changes under `addons/`, `scripts/` or `schema/` run the release, and a build that leaves the matrix
as it is publishes nothing — docs, README and CI changes never create a snapshot. A maintainer can also
run it by hand (*Actions → Run workflow*).

The operator embeds the snapshot it was built with; the chart can point a running operator at a newer
one (`compatMatrix` in its values).

## Reporting bugs & requesting features

Open an issue with the add-on, the versions involved, and the vendor page that shows the right range. For security issues, **do not** open a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the project's
[Apache License 2.0](LICENSE).
