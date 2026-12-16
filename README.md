# gitlab-actions

Shared GitLab CI library. Repos include templates from here; all CI logic lives in
this repo (`jobs/` = hidden building blocks, `templates/` = what repos include).

## Usage

For the base pipeline in a containerized app repo, include `templates/app.yml`.
It declares its own stages:

```yaml
include:
  - project: '$CI_PROJECT_NAMESPACE/gitlab-actions'
    file: 'templates/app.yml'
```

Other repos combine the single-purpose templates:

```yaml
include:
  - project: '$CI_PROJECT_NAMESPACE/gitlab-actions'
    file: 'templates/lint_all.yml'
  - project: '$CI_PROJECT_NAMESPACE/gitlab-actions'
    file: 'templates/build_container_images_dockerhub.yml'
  - project: '$CI_PROJECT_NAMESPACE/gitlab-actions'
    file: 'templates/sync_to_github.yml'

stages:      # declare every stage of every included template
  - validate
  - build
  - sync
  - cleanup
```

## Templates

| Template | Stages | What it does |
| :- | :- | :- |
| `app.yml` | validate, test, build, sync, cleanup | **Default for app repos.** Branches/MRs: lint + tests (MRs targeting `main` also bundle lint/Code Quality reports, Trivy container scan, and scan metrics publishing). Default branch and release tags: Dockerfile/compose checks, test build + smoke run, Docker Hub image + description, GitHub sync |
| `lint_all.yml` | validate | Lint + tests for non-app repos (below); MRs targeting `main` also bundle lint reports and scan metrics publishing |
| `lint_infra.yml` | validate | YAML, Kubernetes, shell, OpenTofu lint, and MR metrics publishing. Secret scan requires a repo `.gitleaks.toml`. |
| `build_container_images_dockerhub.yml` | validate, build | **Default.** Check Dockerfile/compose, multi-arch image to Docker Hub, then the description from `dockerdesc.md` |
| `build_container_images_all.yml` | validate, build | Same, to GitLab registry, Docker Hub and GHCR (kept for future use) |
| `build_container_images_no_gitlab.yml` | validate, build | Docker Hub + GHCR (kept for future use) |
| `build_container_images_all_amd64.yml` | validate, build | Like `_all`, amd64 only (only for amd64-only images) |
| `sync_to_github.yml` | sync, cleanup | Mirror the branch to `github.com/$GITHUB_SPACE/<project>` |
| `sync_to_github_remove_sensitive.yml` | sync, cleanup | Mirror with `.substitute` scrubbing (infra repos) |

## When jobs run

- Build and sync jobs: any branch except `ai/*`, plus the tags `latest`, `vX.Y`
  and `vX.Y.Z` (e.g. `v0.1`, `v0.1.0`); never for other tags or `[SyncWithGitHub` commits
  (`jobs/conditions.run.yml`).
- Tag pipelines push the image tagged with the release tag, and the sync job creates the
  tag on GitHub: on the GitHub commit already synced from the tagged commit, or else on a
  new commit (on no branch) holding its files. GitLab commits are never pushed to GitHub.
- `app.yml`: lint/tests on merge requests and pushes to other branches (not `ai/*`,
  not a branch with an open MR); release jobs (`test_build`, image, sync, cleanup) only
  on the default branch and release tags (`jobs/conditions.app.yml`). `test_build`
  builds for the runner's arch, starts the container and waits for its `HEALTHCHECK`
  to pass (or 10 s of running without one); knobs `SMOKE_RUN=false`,
  `SMOKE_RUN_ARGS`, `SMOKE_TIMEOUT` (`jobs/smoke.yml`).
- Lint jobs: merge request pipelines (including `ai/*` branches) and the default
  branch, and only when matching files exist (`jobs/conditions.merge_request.yml`).

## Docker Hub description (`dockerdesc.md`)

Job `update_dockerhub_description` (stage `build`, `needs` the image job, `allow_failure`)
sets the Docker Hub repository's full description to the `dockerdesc.md` at the app repo
root (kept in the repo, first line links to the GitHub repo). No file: it skips with
exit 0. Over 25000 bytes (the Docker Hub limit): it warns and skips, never truncates.
Wired into `app.yml` and `build_container_images_dockerhub.yml`; the `_all`,
`_no_gitlab` and `_all_amd64` templates may extend the hidden `.dockerhub_description`
(`jobs/docker.yml`) when needed. Namespace is the lowercased `DOCKERHUB_USER`, repo is
`CI_PROJECT_NAME`; no new CI variables.

- Login: `POST /v2/auth/token` with `DOCKERHUB_USER` + `DOCKERHUB_TOKEN` (a PAT), Bearer JWT.
- Update: `PATCH /v2/repositories/<ns>/<repo>/` with `full_description`. This endpoint is
  undocumented (peter-evans/dockerhub-description uses it).
- **Unverified:** that this PATCH accepts the `auth/token` JWT, and the PAT scope it
  needs (probably Read, Write, Delete; Read & Write may not be enough). If the job
  fails with 401/403, check the token's scope first. The job never fails the pipeline.

## Lint jobs (`jobs/lint.yml`)

| Job | Runs when the repo has | Tool |
| :- | :- | :- |
| `lint_python` / `test_python` | `*.py` / `tests/` or `test_*.py` | ruff check + format, pytest (uv) |
| `lint_go` / `test_go` | `go.mod` | golangci-lint v2, `go test ./...` |
| `lint_node` | `package.json` | `npm ci`, then `lint`, `typecheck`, `test`, `build` scripts if present |
| `lint_platformio` / `test_platformio` | `platformio.ini` (`lint_all` only) | `pio check` (native env, high or medium defects fail), `pio test -e native`; PlatformIO pinned to `6.2.0` (`PLATFORMIO_VERSION` in `jobs/lint.yml`) |
| `lint_dockerfile` | `Dockerfile*` | hadolint |
| `lint_shell` | `*.sh` | shellcheck |
| `lint_yaml` | `*.yml` / `*.yaml` | yamllint (repo `.yamllint` wins) |
| `lint_kubernetes` | `*.yml` / `*.yaml` (infra template only) | kubeconform + CRD catalog |
| `lint_opentofu` | `*.tf` | `tofu fmt -check`, `tofu validate` |
| `lint_secrets` | always (`lint_all`); `.gitleaks.toml` (`lint_infra`) | gitleaks, redacted; repo `.gitleaks.toml` wins, default skips only `.substitute` |
| `lint_claude_plugin` | `.claude-plugin/*.json` | `claude plugin validate` |

Per-repo variables: `LINT_ON_BRANCHES=true` (also lint branch pushes),
`LINT_ON_DEFAULT_BRANCH=false` (both set by `app.yml`), `RUFF_FORMAT=false`, `GO_PREPARE="<cmd>"` (e.g.
`mkdir -p web/dist && touch web/dist/.keep` for embedded frontends),
`HADOLINT_THRESHOLD=warning`, `KUBECONFORM_IGNORE=<regex>`.
To turn a job off in one repo: redefine it with `rules: [{when: never}]`.

## Merge request reports

`templates/app.yml` bundles `mr_code_quality.yml`, `mr_container_scan.yml`, and
`mr_scan_metrics.yml` automatically for merge requests targeting the default branch.
`templates/lint_all.yml` bundles `mr_lint_reports.yml` and `mr_scan_metrics.yml`
automatically. Repos that combine `lint_all.yml` with a standalone container build
template can add `templates/mr_container_scan.yml` to also enable Trivy scans:

```yaml
  - project: '$CI_PROJECT_NAMESPACE/gitlab-actions'
    file:
      - 'templates/mr_container_scan.yml'
```

Both templates report on merge request pipelines targeting the project’s
default branch. This includes new commits pushed to an open MR’s source branch.
GitLab Free displays the links under **View exposed artifact** after the jobs
upload their files.

`mr_lint_reports.yml` links the existing Python, Go, Node, Dockerfile, shell,
YAML, and OpenTofu job output from the MR. Matching jobs upload their output on
success or failure and print it in the job log at the end. The Node output also
includes its typecheck, test, and build steps.

For lint-only projects, select `mr_lint_reports.yml`. Use
`mr_container_scan.yml` for projects that build a runtime image from a root
`Dockerfile`. It runs on the `shell` runner for same-project MRs and labels the
scanned architecture. Trivy prints severity counts and uploads HTML and JSON
reports. Findings exit successfully and build or scan errors show as advisory
job failures. Both templates retain artifacts for 14 days, subject to GitLab's
latest-artifact retention setting.

### Native Code Quality for Go and ESLint

Include `mr_code_quality.yml` after `app.yml` for lint artifacts and native Code
Quality on merge requests targeting the default branch. Set
`CODE_QUALITY_ESLINT_DIR` to the directory whose `lint` script runs ESLint and add
`eslint-formatter-gitlab` to that package’s development dependencies. The Go and
Node jobs publish Code Quality JSON alongside their lint output. Go and ESLint
findings are advisory.

For the comparison baseline, select `code_quality_baseline` as the `pipeline`
input when using **Build > Pipelines > New pipeline** on the default branch, as
configured in Reindex. This runs Go lint and the selected package’s ESLint check
in a separate pipeline. Run a fresh baseline when GitLab needs a report for a new
target commit or the previous report has expired.

### PostgreSQL metrics

The shared publisher runs on same-project merge requests targeting the default
branch when `DB_HOST` and `DB_PASS` are set. It also accepts `DB_PORT`, which
defaults to 5432. `app.yml`, `lint_all.yml`, and `lint_infra.yml` select the
reports their jobs support. The shell runner needs access to PostgreSQL.

Ruff, Hadolint, ShellCheck, yamllint, kubeconform, OpenTofu, and PlatformIO
provide finding totals and details when their jobs run. Gitleaks publishes
only a match count. Claude plugin validation publishes the job outcome.
Go lint, ESLint, and Trivy continue to publish their existing reports. A
completed report may have findings even when the lint job fails its threshold.
A scanner or build failure is recorded separately.

The existing dashboard shows the added tools in **Recent report results** and
shows detailed reports in **Findings** when the database has the findings
migration. The **Lint findings** bar chart in Guides selects Go and ESLint.

## CI variables (set in GitLab, never in a repo)

`GITHUB_USERNAME`, `GITHUB_EMAIL`, `GITHUB_TOKEN`, `GITHUB_SPACE`, `DOCKERHUB_USER`,
`DOCKERHUB_TOKEN`. Runner tags: `docker` (container jobs), `shell` (host Docker).

---
_Developed with assistance from Claude (Claude Opus 5.5)._
