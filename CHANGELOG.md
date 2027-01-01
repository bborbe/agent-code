# Changelog

All notable changes to this project will be documented in this file.


## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.21, github.com/bborbe/errors to v1.7.5, github.com/bborbe/kafka to v1.31.0, github.com/bborbe/sentry to v1.11.4, github.com/bborbe/service to v1.12.5, github.com/bborbe/vault to v0.13.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.5.0

- refactor: switch vault domain types from github.com/bborbe/vault-cli/pkg/domain to github.com/bborbe/vault/pkg/domain

## v0.4.7

- fix: fetch tags in the cluster build clone initContainer (`--tags`), so `BUILD_GIT_VERSION` and the image's `org.opencontainers.image.version` label resolve the release tag instead of a short commit SHA.

## v0.4.6

- docs: use the new agent-code checkout path in the README

## v0.4.5

- chore: update Go to 1.27.5 and github.com/bborbe/agent to v0.151.0, github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/errors to v1.7.2, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.31, github.com/bborbe/vault-cli to v0.208.0, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.4.4

- chore: update github.com/bborbe/agent to v0.150.0, github.com/bborbe/cqrs to v0.6.18, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/time to v1.27.30, github.com/bborbe/vault-cli to v0.203.1, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.4.3

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/agent to v0.148.3, github.com/bborbe/cqrs to v0.6.17, github.com/bborbe/errors to v1.7.1, github.com/bborbe/kafka to v1.30.3, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.29, github.com/bborbe/vault-cli to v0.200.6

## v0.4.2

- chore: remove stale vulnerability ignore IDs that no longer apply
- ci: install Trivy from a pinned release tarball with sha256 verification (apt-key is gone from Ubuntu 26.04)

## v0.4.1

- chore: update Go to 1.27.4 and github.com/bborbe/agent to v0.141.0, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.28, github.com/bborbe/vault-cli to v0.192.1

## v0.4.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.3.5

- fix: `Makefile.docker` runs `check-version-tag` and `check-go-mod` on the local build arm only. The `build` target is split the way `agent-claude`'s is, so `make build BUILD_TARGET=<cluster>` no longer aborts at the local tag guard before creating its Job

## v0.3.4

- chore: restate the do-not-merge contract in the gate workflow

## v0.3.3

- chore: update github.com/bborbe/agent to v0.138.0, github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/bborbe/vault-cli to v0.186.2, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.3.2

- chore: update github.com/bborbe/agent to v0.131.0, github.com/bborbe/cqrs to v0.6.14, github.com/bborbe/errors to v1.6.5, github.com/bborbe/kafka to v1.29.1, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18, github.com/bborbe/vault-cli to v0.183.0

## v0.3.1

- fix: `hack/build-cluster-bootstrap.sh` passes the push credential to `jq` through the environment instead of argv, reads the registry auths key from the template instead of hardcoding docker.io's, checks for a missing kubeconfig the way the runner does, and takes its config path from `TEAMVAULT_CLI_CONFIG` — falling back through `TEAMVAULT_CONFIG` and the CLI's own defaults, so a config teamvault-cli would have found is not reported missing. The previous comment claimed its path was the one `make apply` uses and that the repo had an `.envrc`, and neither held. The auths-key extraction no longer aborts the script silently when the template carries no `https://` key: a bare host is a valid dockerconfigjson key, and `grep` exiting 1 under `set -e` killed the script before its own guard could name the problem

- fix: the push secret is applied with `--server-side`, so client-side apply can no longer copy `.data.dockerconfigjson` into the `last-applied-configuration` annotation, where it outlived a rotation and was exported by tooling that redacts `.data` but not annotations. The build-value guard is also scoped to the build goals now, so a branch named `feat/a(b)` no longer aborts `make test`
- fix: the build refuses any value carrying a shell-active character, checked at make parse time so it covers every target. A git refname may legally contain `'`, `"`, `;`, `$` and backticks, and the shell re-expands `$(…)` even inside double quotes, so a branch or tag named `feat/x'; cmd; '` or `v1$(id)` would have run a command on the operator's host before `hack/build-cluster.sh`'s own whitelist was reached. A recipe-line guard ran too late — `check-version-tag`, `upload` and `clean` render the same values and would already have run
- fix: a finished build Job is replaced rather than blocking the next build of the same tag. It keeps its name for `ttlSecondsAfterFinished` (24h), so the previous outright refusal made the retry after a failed build impossible without a manual `kubectl delete job`; a still-running Job is still refused. `TIMEOUT` now goes through the same newline-rejecting check as every other rendered value, and an ambient `SOURCE_DATE_EPOCH` that disagrees with the commit fails on the Mac instead of inside the cluster

## v0.3.0

- feat: `BUILD_TARGET` selects where `make build` runs — `local` (the default) keeps the Docker daemon, any other value builds in that cluster as a Job from `hack/build-job.yaml`, so a release image no longer needs the Mac
- fix: the Dockerfile vendors modules when `vendor/` is absent, so the remote arm builds from a clean clone

## v0.2.10

- chore: update Go to 1.27.3, github.com/bborbe/agent to v0.111.0, github.com/bborbe/kafka to v1.28.4, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/strimzi to v1.8.21, github.com/bborbe/vault-cli to v0.177.0

## v0.2.9

- chore: update github.com/bborbe/time to v1.27.17, github.com/bborbe/vault-cli to v0.174.1

## v0.2.8

- chore: update github.com/bborbe/agent to v0.103.1, github.com/bborbe/kafka to v1.28.3, github.com/bborbe/service to v1.11.0, github.com/bborbe/vault-cli to v0.174.0

## v0.2.7

- chore: update Go to 1.27.2 and github.com/IBM/sarama to v1.61.1, github.com/bborbe/agent to v0.101.0, github.com/bborbe/cqrs to v0.6.12, github.com/bborbe/errors to v1.6.3, github.com/bborbe/kafka to v1.27.1, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/bborbe/time to v1.27.16, github.com/bborbe/vault-cli to v0.169.4, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v0.2.6

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.2.5

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.2.4

- chore: update Go to 1.27.1 and github.com/bborbe/agent to v0.87.1, github.com/bborbe/kafka to v1.25.12, github.com/bborbe/service to v1.10.12, github.com/bborbe/vault-cli to v0.122.0

## v0.2.3

- fix: update `golang.org/x/crypto` to v0.56.0 — clears the vulnerability gate blocking this repo's CI
- fix: `Dockerfile` `ARG DOCKER_REGISTRY` default now points at `docker.prod.nuke.benjamin-borbe.de:443` instead of the decommissioned `docker.quant.benjamin-borbe.de:443`. Inert in CI (which passes `DOCKER_REGISTRY` explicitly) but a bare local `docker build` silently targeted a dead host

## v0.2.2

- chore: update github.com/bborbe/agent to v0.87.0, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/bborbe/time to v1.27.12, github.com/bborbe/vault-cli to v0.121.3

## v0.2.1

- chore: update github.com/bborbe/agent to v0.85.1, github.com/bborbe/cqrs to v0.6.10, github.com/bborbe/errors to v1.6.0, github.com/bborbe/kafka to v1.25.11, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11, github.com/bborbe/vault-cli to v0.121.0, github.com/onsi/gomega to v1.43.0

## v0.2.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.1.9

- chore: update github.com/IBM/sarama to v1.60.2, github.com/bborbe/agent to v0.83.1, github.com/bborbe/cqrs to v0.6.8, github.com/bborbe/errors to v1.5.21, github.com/bborbe/kafka to v1.25.9, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9, github.com/bborbe/time to v1.27.10, github.com/bborbe/vault-cli to v0.116.2, github.com/onsi/ginkgo/v2 to v2.32.1, github.com/prometheus/client_golang to v1.24.1

## v0.1.8

- chore: update Go to 1.27.0

## v0.1.7

- exclude no-fix docker/containerd advisories in checker config (GO-2026-4883/4887/5064/5338/5622/5932 v1 no-fix)
## v0.1.6

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v0.1.5

- chore(security): bump Go 1.26.5 -> 1.26.6 (stdlib GO-2026-5026 / GO-2026-5972 / GO-2026-6090)

- chore(security): bump `golang.org/x/mod` v0.37.0 -> v0.40.0 (GO-2026-6179 / GO-2026-6180, CVE-2026-56864 / CVE-2026-56865)

## v0.1.4

- docs: add License section to README.md
- test: add Ginkgo suite bootstrap for root command package
- refactor: replace error-returning `factory.CreateSyncProducer` with a `SyncProducerProvider` — construction stays in the factory, the error surfaces at `Get`

## v0.1.3

- fix(deps): bump klauspost/compress v1.18.7 (GO-2026-5841, OOB read in s2) — restores a green `make vulncheck` baseline

## v0.1.2

- fix(deps): bump x/text v0.39.0 (CVE-2026-56852) + Go 1.26.5 (GO-2026-5856); suppress unreachable/unfixable transitive CVEs (containerd, x/crypto/openpgp)

## v0.1.1

- refactor: converge build to bborbe/kafka-topic-reader publish-only model — make buca publishes docker.io/bborbe/agent-code:$(VERSION); deploy machinery removed.

## v0.1.0

- feat: adopt cqrs v0.6.0 / agent v0.72.0 explicit `base.TopicPrefix`; add optional `TopicPrefix` config (`env TOPIC_PREFIX`) for Kafka result topic naming — empty means unprefixed topics (Octopus per-stage clusters), non-empty preserves `develop`/`master` names (quant)
- chore: bump `github.com/bborbe/agent` v0.70.0 → v0.72.0, `github.com/bborbe/cqrs` v0.5.2 → v0.6.0
