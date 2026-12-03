# AGENTS.md

Helm chart `digitalai-release` (Digital.ai Release) plus the Helm-based operator/OLM bundle built from it. Chart/app version in `Chart.yaml` (27.1.0 on `master`). Since 10.2 the chart is meant to be consumed via the operator, not directly.

## Layout

- `Chart.yaml`, `values.yaml`, `templates/` – the chart. Subcharts: bitnami `common`, `postgresql`, `rabbitmq` (`helm dependency update .`).
- `tests/unit/*_test.yaml` – helm-unittest suites; `tests/values/*.yaml` – values overlays for scenarios (basic, aws, openshift-route, cluster-dns-bootstrap, ...); `tests/e2e`, `tests/keycloak` – manual/integration helpers.
- `operator/` – operator Dockerfile, bundle (`bundle.Dockerfile`, `annotations.yaml`), `watches.yaml`, config, scripts.
- `documentation/` – Docusaurus source; `docs/` – generated published site (GitHub Pages). Don't hand-edit `docs/`.
- `scripts/` – helper shell scripts (install/upgrade/validate/unittest/scan).
- `build.gradle.kts`, `buildSrc/`, `gradle.properties` – Gradle (Kotlin) build; `Jenkinsfile` – CI; `publish*.sh` – publishing helpers.

## Build / test

JDK 21, Docker. Pinned tool versions in `gradle.properties` (Helm 4.3.1, operator-sdk 1.42.3).

- Lint: `./gradlew runHelmLint`
- Unit tests: `./gradlew runHelmUnitTestDocker` (or `runHelmUnitTest`, or `helm unittest --file='tests/unit/*_test.yaml' .`)
- README parameters tables: `./gradlew buildReadmeDocker` (generated from `@param` comments in `values.yaml`)
- Package: `./gradlew buildHelmPackage`; operator image: `buildOperatorImage`; bundle: `buildOperatorBundle`
- Local install: `helm dependency update . && helm install dair . -n digitalai --create-namespace --values tests/values/basic.yaml`

## CI / release

`Jenkinsfile` stages: lint + unit test, validate README, build chart (`devSnapshot publish`), operator image, operator bundle (optional via `RUN_BUNDLE_BUILD`). Versioning via nebula release; publishing via `publishOperatorToDockerHub`, `publishBundleToDockerHub`.

## Branches

`master` = 27.1.x/next; maintenance branches `26.3.x-maintenance`, `26.1.x-maintenance` (both exist), plus older ones (`25.x`, `24.x`, `23.x`, and `oc-23.1.x-maintenance`).

## Conventions and gotchas

- Every new value needs an `@param` comment in `values.yaml`, then regenerate the README tables; CI validates README is in sync.
- Add/adjust a `tests/unit` suite and, for new scenarios, a `tests/values` overlay.
- `cluster.manager` selects `xlr-legacy` (default) vs `xlr-pekko-native` (DNS bootstrap); `cluster.legacy.*` / `cluster.discovery.dnsBootstrap.*` apply only to the respective manager.
- Gradle build needs Nexus credentials (`nexusBaseUrl`, `nexusUserName`, `nexusPassword` properties); never commit them.
- `CHANGELOG.md` is stale (last entry 10.3).
