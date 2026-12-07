# bamr87/.github — shared automation & release methodology

> The bamr87/.github repo's direction is to become the ultimate open home for all things fleet-wide GitHub automation and community health: data, tools, resources and transparency, with reusable release workflows, composite actions and inherited community-health files for every bamr87 repo ([constitution](docs/constitution.md) §1).

[![License](https://img.shields.io/github/license/bamr87/.github)](LICENSE)

## Overview

This is the owner-level `.github` repository for every [bamr87](https://github.com/bamr87) repository. It hosts the reusable release and publish workflows, a composite action, a starter workflow template, and the default community-health files that every repo inherits.

It is consumed by the [bamr87 dash](https://bamr87.github.io/bamr87/) — the monorepo that vendors all the projects as submodules.

Under the fleet's decision D3, shared workflows are moving to the hub: the CI gate is already the hub's `standard-ci.yml`, and the hub now carries its own `release-please.yml`. See [Reusable workflows](#reusable-workflows) for what that means for each file here.

## Features

- **Inherited defaults**: `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue forms and a pull request template apply to every bamr87 repo that has no copy of its own.
- **Reusable release workflow**: `release-please.yml` turns Conventional Commits into a release PR, a version bump, `CHANGELOG.md` and a GitHub Release.
- **Ecosystem-aware publishing**: `publish.yml` detects the stack with the `detect-stack` action and publishes to RubyGems, npm, PyPI or GHCR.
- **Starter workflow**: `workflow-templates/release.yml` appears in the Actions tab of every bamr87 repo.

## Quick start

Nothing to install: a repo picks up the community-health defaults automatically. The block runs this repo's checks, the same ones CI runs, then adopts the release and CI standard in another repo from a [bamr87/bamr87](https://github.com/bamr87/bamr87) checkout:

```bash
# This repo's checks, the ones .github/workflows/lint.yml runs on every pull request and push to main
bash <(curl -sSfL https://raw.githubusercontent.com/rhysd/actionlint/main/scripts/download-actionlint.bash) latest /tmp
/tmp/actionlint .github/workflows/*.yml workflow-templates/*.yml   # must pass
python3 <bamr87/bamr87>/tools/governance_lint.py check .           # must pass
pipx run zizmor --offline --min-severity=medium .                   # advisory: CI shows findings, never fails on them
# Adopt the standard in a repo, from a bamr87/bamr87 checkout (dry run; add --apply to open the PR)
tools/fanout.sh --kit sdlc --target <repo>
tools/fanout.sh --kit standardize --target <repo> --artifacts ci
```

## The methodology in one picture

```
Conventional Commits  ──►  CI gate (standard-ci.yml)  ──►  merge to main
                                                      │
                                                      ▼
                                  release-please opens a "release PR"
                                  (bumps version file + CHANGELOG.md)
                                                      │
                                          reviewer merges the release PR
                                                      │
                                                      ▼
                            tag vX.Y.Z + GitHub Release  ──►  publish.yml
                                                              (gem / npm / PyPI / GHCR)
```

- **Versioning & changelog** are automated by [release-please](https://github.com/googleapis/release-please): commit messages drive the semver bump and the `CHANGELOG.md`. No manual version edits.
- **Releases are reviewable** — every release is a PR you can inspect before it ships.
- **Publishing is ecosystem-aware** — one `publish.yml` detects the stack and pushes to the right registry.
- **Quality is gated** by the shared CI gate, which lives in the dash: [`bamr87/bamr87/.github/workflows/standard-ci.yml`](https://github.com/bamr87/bamr87/blob/main/.github/workflows/standard-ci.yml) (stack-detected lint, test and build).

## Reusable workflows

| Workflow | Purpose | Call it with |
|---|---|---|
| [`release-please.yml`](.github/workflows/release-please.yml) | Version bump + CHANGELOG + GitHub Release | `uses: bamr87/.github/.github/workflows/release-please.yml@v1` (new adopters: the hub's, see below) |
| [`publish.yml`](.github/workflows/publish.yml) | Publish to gem / npm / PyPI / GHCR + attach assets (`pypi: false` skips PyPI, `ghcr: false` skips the image push) | `uses: bamr87/.github/.github/workflows/publish.yml@v1` |

Pin a tag, not a branch: `@v1` (floating major) or `@v1.0.0`. A caller at `@main` gets every merge here the moment it lands, and the fleet standard fails branch refs to reusable workflows (UPS-WORK-10). One known gap: `publish.yml` still runs the `detect-stack` action from `main` whatever tag you pin ([#20](https://github.com/bamr87/.github/issues/20)).

Composite action: [`detect-stack`](.github/actions/detect-stack/action.yml) — emits `node`/`ruby`/`gem`/`python`/`jekyll`/`mkdocs`/`docker` booleans + the primary `registry`.

**Status under decision D3.** The hub carries its own copy of the release logic, [`bamr87/bamr87/.github/workflows/release-please.yml`](https://github.com/bamr87/bamr87/blob/main/.github/workflows/release-please.yml), which the SDLC kit pins at `@v2`. The copy here keeps existing callers working until it is retired or shimmed, and the fleet standard reports a release caller of it as a UPS-REPO-21 warning during the rollout. `publish.yml` and `detect-stack` have no hub counterpart yet: a repo that publishes chains `publish.yml` off the release job's `release_created`, `tag_name` and `version` outputs.

### Pinning, input checks, timeouts and concurrency

`publish.yml` runs `detect-stack` from its own commit: the detect job checks out this repository's `.github/actions` at `job.workflow_sha`, the commit the caller's ref resolved to, and runs the action from there. A caller pinned to `@v1` or a full SHA therefore gets the detection that shipped with that ref, not whatever is on `main`. The checkout reads this public repository with the default token, so a private caller needs nothing extra.

`publish.yml` checks `tag` and `version` in its first job and stops the run with an `::error`, before any registry job, unless `tag` is a plain tag name (letters, digits and `. _ / @ + -`, starting with a letter or digit, such as `v1.2.3` or `name-v1.2.3`) and `version` is SemVer (`1.2.3`, `1.2.3-rc.1`). The `tag_name` and `version` outputs of release-please always pass. Inputs and registry secrets reach the shell only through `env:`, and no checkout in `publish.yml` leaves the job token in `.git/config`.

Every job in both workflows has a `timeout-minutes` (5 to 30). The two `release-please.yml` jobs share one concurrency queue per repository, target branch and config file, and a running job is never cancelled, so back-to-back pushes update the release PR one at a time. A caller can still set its own workflow-level `concurrency:` (for example `group: release-please-main`), as long as its group name differs from the jobs' `dotgithub-release-please-…` group: a caller workflow and a job it calls that share a group deadlock.

### Retired: `ci.yml`

This repo used to host a six-job reusable gate, `ci.yml` (detect → test/lint/build/docs/commitlint/CodeQL), plus a `workflow-templates/ci.yml` caller for it. Nothing called it: on 2026-10-03 the workflow files of all bamr87, year-of-ai and ai-world-view repos were listed and none referenced it, while 19 repos call the dash's `standard-ci.yml`. It was removed to leave one shared gate. Recover it from git history if a fuller gate is wanted again.

## Adopting by hand

The hub's older rollout tool, `tools/adopt-release.sh <repo>` (or the `/adopt-release` Claude command), scaffolds callers of this repo's `release-please.yml` and `publish.yml`. To do it by hand, copy the release caller from [`workflow-templates/`](workflow-templates/) and the CI caller from the dash's [`templates/standard-ci/ci.yml`](https://github.com/bamr87/bamr87/blob/main/templates/standard-ci/ci.yml) into `.github/workflows/`, and add a release-please config:

```
.github/workflows/ci.yml         # → bamr87/bamr87 standard-ci.yml
.github/workflows/release.yml    # → hub release-please.yml@v2, then publish.yml@v1 (the template still says @main: #17)
release-please-config.json       # release-type: ruby | node | python | simple
.release-please-manifest.json    # {".": "<current version>"}
```

### `release-type` by ecosystem

| Ecosystem | `release-type` | Version source release-please maintains |
|---|---|---|
| Ruby gem | `ruby` | `version-file` (e.g. `lib/<gem>/version.rb`); other files via `extra-files` |
| Node / TS | `node` | `package.json` |
| Python | `python` | `pyproject.toml` (+ `__init__.py` via `extra-files`) |
| Jekyll / bash / docs (no package) | `simple` | a `VERSION` file → GitHub Release only |

## Required secrets / setup

Each registry job runs when `detect-stack` finds its ecosystem. RubyGems and npm then check for their secret and **fail the publish job** if it is missing; PyPI and GHCR have no secret to check and always try to publish (an opt-out is tracked in [#11](https://github.com/bamr87/.github/issues/11) and [#13](https://github.com/bamr87/.github/issues/13)). The version bump, changelog and GitHub Release come from the release job, which runs first, so they are not undone by a failed publish.

**Every registry job is safe to re-run.** If a release run fails partway, re-run the failed jobs or all of them. RubyGems asks rubygems.org whether the built gem's name, version and platform already exist, and npm runs `npm view <name>@<version>`. A version that is already published is skipped with a `::notice`, and the job stays green. The gem job still attaches `install.sh`, and the `.gem` if the release does not have it yet; after a skipped push, a rebuilt gem never replaces the `.gem` already on the release. PyPI uses `skip-existing`, and GHCR pushes the same tags again.

| Registry | Credential | Notes |
|---|---|---|
| RubyGems | `RUBYGEMS_API_KEY` (repo secret) | |
| npm | `NPM_TOKEN` (repo secret) | published with provenance |
| PyPI | none | **trusted publishing** (OIDC) — configure the publisher on PyPI; see the `pypi` input below |
| GHCR | none | uses the built-in `GITHUB_TOKEN` |
| Opening the release PR | the fleet's release app: `RELEASE_APP_CLIENT_ID` + `RELEASE_APP_PRIVATE_KEY` | a GitHub App; each job mints a token for its own repo, so the release PR triggers CI and nothing expires. The hub fans both secrets out ([runbook](https://github.com/bamr87/bamr87/blob/main/docs/RELEASES.md#the-release-app)). Falls back to `RELEASE_PLEASE_TOKEN` (legacy PAT), then `GITHUB_TOKEN` |

**Turning the PyPI job off.** `publish.yml` takes an optional boolean input `pypi` (default `true`). PyPI trusted publishing cannot name a reusable workflow as its publisher, so a reusable `🐍 PyPI` job fails with `invalid-publisher`. A repo that publishes to PyPI uploads from its own top-level job in its `release.yml` and passes `pypi: false`, and a repo whose `pyproject.toml` only holds tool settings passes it too; the job then shows as skipped. Callers that omit the input behave as before.

```yaml
    publish:
      uses: bamr87/.github/.github/workflows/publish.yml@v1
      with:
        tag: ${{ needs.release.outputs.tag_name }}
        version: ${{ needs.release.outputs.version }}
        pypi: false   # this repo uploads to PyPI from its own job, or doesn't publish there
      secrets: inherit
```

Branch protection (require the CI checks before merge) is opt-in via the monorepo's `tools/protect-branch.sh`.

See [`docs/RELEASES.md`](https://github.com/bamr87/bamr87/blob/main/docs/RELEASES.md) in the monorepo for the full guide.

## Project structure

| Path | What it is |
|---|---|
| `.github/workflows/` | Reusable workflows called by other repos: `release-please.yml` and `publish.yml`; plus `lint.yml`, this repo's own pull-request check, which nothing calls |
| `.github/zizmor.yml` | zizmor settings for `lint.yml`: an action pinned to a tag passes `unpinned-uses`, matching the fleet's major-tag policy (UPS-QA-40) |
| `.github/actions/detect-stack/` | Composite action `publish.yml` uses to pick the registry |
| `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` | Default issue forms and pull request template |
| `.github/dependabot.yml` | Weekly, grouped Dependabot PRs that move the actions the reusable workflows use to their newest release (the hub's community kit, UPS-QA-41) |
| `.github/actionlint.yaml` | actionlint settings: one ignore, scoped to `publish.yml`, for the `job.workflow_sha` / `job.workflow_repository` properties actionlint 1.7.12 does not know yet |
| `workflow-templates/` | Starter `release.yml` offered in the Actions tab of every bamr87 repo |
| `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` | Default community health files inherited by repos that do not define their own |

## Development

There is no build step or test suite here. [`lint.yml`](.github/workflows/lint.yml) checks every pull request and every push to `main`; it is this repo's own check, not a reusable workflow, and it runs no schedule and reads no secrets. actionlint (the reusable workflows and the starter template) and the hub's `governance_lint.py` (constitution, amendments, PRD and feature catalog) must pass. zizmor audits the workflows and the composite action and reports its findings as annotations without failing the check. [Quick start](#quick-start) runs the same three checks locally. A change to a reusable workflow affects every repo that calls it at `@main`, so try it from one consumer repo before merging. Conventions and the rules for changing inherited files live in [AGENTS.md](AGENTS.md).

## Contributing

Contributions are welcome via pull request. Use [Conventional Commits](https://www.conventionalcommits.org/) and keep the `lint` check green. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow; AI agents start with [AGENTS.md](AGENTS.md).

## Changelog

Notable changes are recorded in [CHANGELOG.md](CHANGELOG.md); the full record is in the [commit history](https://github.com/bamr87/.github/commits/main). Tagged versions are on the [releases page](https://github.com/bamr87/.github/releases).

## License

Released under the [MIT License](LICENSE).

---

<!-- bamr87-portfolio-footer -->
Part of the [bamr87 portfolio](https://github.com/bamr87) — browse every project on [Amr's GitHub profile](https://github.com/bamr87).
