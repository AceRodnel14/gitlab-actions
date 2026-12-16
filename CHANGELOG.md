# Changelog

## 0.7.0 - 2026-12-15

- The CI dashboard can show results from more code and infrastructure checks.
- Failed container scans now appear in report history.

## 0.6.0 - 2026-12-15

- Containerized app pipelines (`templates/app.yml`) now automatically include merge request lint/Code Quality reports, container vulnerability scans, and scan metrics publishing for dashboards.
- Non-app pipelines (`templates/lint_all.yml`) now automatically include merge request lint reports and scan metrics publishing.

## 0.5.0 - 2026-12-15

- Dashboards can show individual code-check and container vulnerability findings. (MR !13)

## 0.4.0 - 2026-12-14

- Projects can send code-check and container vulnerability totals to dashboards. (MR !12)

## 0.3.0 - 2026-12-14

- GitLab can show Go and JavaScript code findings directly in merge requests. (MR !11)

## 0.2.1 - 2026-12-14

- Fixed container scans being skipped on merge requests from the same project. (MR !10)

## 0.2.0 - 2026-12-14

- Projects can add downloadable lint reports and container vulnerability scans to merge requests. (MR !9)

## 0.1.0 - 2026-11-13

- Established the shared pipelines for checking files, publishing containers, and mirroring repositories.
