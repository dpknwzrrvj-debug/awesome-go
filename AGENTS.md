# awesome-go · LLM Contribution Guide

This document summarizes the project context and the conventions that language models must follow when helping on this repository.

## Project Snapshot

- Purpose: maintain the curated `README.md` list of Go resources and generate the static site via `go run .`.
- Primary language: Go 1.26 (`go 1.26.0` in `go.mod`, toolchain `go1.27.4`). The repository has no JavaScript; the CI helpers in `.github/scripts` are Go programs too.
- Key entry points:
  - `main.go`: reads `README.md`, builds category pages, and writes artifacts to `out/` using templates in `tmpl/`.
  - `pkg/markdown` and `pkg/slug`: helper packages used by the generator.
  - `.github/scripts/`: Go commands run by CI (`go run ./.github/scripts/<name>/`), each with its own tests:
    - `detect-pr-type`: decides whether a PR adds a new README link.
    - `check-quality`: checks the PR body links and the added repository (go.mod, SemVer release, license, age, CI, pkg.go.dev, coverage).
    - `check-pr-diff`: checks the README diff against `CONTRIBUTING.md` rules (one item, link matches the PR body, description format, category size).
    - `auto-merge-readme`: squash merges approved, green README-only PRs.
  - `.github/workflows/`: CI pipelines for PR quality validation, stale checks, site deployment, and Go tests.

## When Modifying the Awesome List

- Read and respect `CONTRIBUTING.md` (alphabetical order, one item per PR, descriptions end with a period, etc.).
- Keep categories with at least three entries and verify surrounding entries still meet quality standards.
- Avoid promotional copy; descriptions must stay concise and neutral.
- Do not drop existing content unless removal is requested and justified.

## Coding Guidelines

- Go:
  - Use standard formatting (`gofmt`) and idiomatic Go style.
  - Favor small, testable functions; keep exported APIs documented with Go-style comments.
  - Maintain ≥80% coverage for non-data packages and ≥90% for data packages when adding new testable code.
- CI helper commands (`.github/scripts`):
  - Keep them standalone `package main` programs using the standard library where possible, configured through environment variables documented in the package comment.
  - Never check out or run pull request code: these run under `pull_request_target` and read PRs through the GitHub API.
  - Follow existing patterns (early returns, descriptive errors, treat any doubt as a skip for a human to review).
- Generated site output is not committed; do not add files under `out/`.

## Testing & Validation

- Preferred commands before submitting Go changes (the same ones `tests.yaml` runs):
  - `go test main_test.go main.go && go test ./pkg/...`
  - `go test ./.github/scripts/...`
  - `go test -run ^TestStaleRepository$` (mirrors the scheduled workflow focus; needs network and a GitHub token).
- For list-only modifications, run linting/formatting on touched files if tools are configured locally.
- The `PR Quality Checks` workflow runs `.github/scripts/check-quality` and `.github/scripts/check-pr-diff`; ensure referenced links in PR bodies are reachable.

## CI Overview

- `tests.yaml`: runs `go test main_test.go main.go`, `go test ./pkg/...` and `go test ./.github/scripts/...` on pushes to `main` and on PRs. The job uses the `golang:1.27.4` container.
- `pr-quality-check.yaml` (`PR Quality Checks`, on `pull_request_target`): `detect-pr-type` reads the README.md diff and only runs the checks when the PR adds a new link; removal-only and formatting-only changes skip them. `check-quality` validates PR metadata and the repository (forge link, pkg.go.dev, coverage), `check-pr-diff` validates the diff, and the results are posted as a sticky comment and labels. The detect and quality jobs use the `golang:1.27.4` container.
- `run-check.yaml`: weekly (Sunday 00:00 UTC) stale repository audit via `go test -v -run ^TestStaleRepository$`. The job uses the `golang:1.27.4` container.
- `site-deploy.yaml`: builds (`go run .`) and deploys the static site to Netlify on `main` pushes, or manually, since auto-merged PRs land with `GITHUB_TOKEN` and do not fire `push`. The job uses the `golang:1.27.4` container.
- `auto-merge-readme.yaml`: runs `.github/scripts/auto-merge-readme` twice an hour, after the `tests` and `PR Quality Checks` workflows complete, or manually (dry run by default). It squash merges README-only PRs that add packages once a maintainer approved the head commit, all checks are green and each added repository is at least five months old.
- `recheck-open-prs.yaml`: manual workflow that closes and reopens every open PR with a PAT so the quality checks run again.
- Third-party actions are pinned to a full commit SHA. `.github/dependabot.yml` opens grouped weekly pull requests for `github-actions` and `gomod`.

## Documentation & Housekeeping

- Update this `AGENTS.md` whenever repository conventions change. `.cursorrules` and `.github/copilot-instructions.md` are symlinks to it, so edit only this file.
- Keep documentation in English; follow American English spelling for code and comments.
- Remove unused files/modules when confirmed obsolete.
- Align rendered documentation (`README.md`, `COVERAGE.md`, etc.) with any behavior changes made to `main.go` or helper packages.
