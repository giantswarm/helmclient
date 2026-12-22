# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Remove the `github.com/dgrijalva/jwt-go` replace directive. Nothing imports that module, and the replace broke `go mod tidy` once `github.com/golang-jwt/jwt/v5` entered the module graph.

### Changed

- Update architect to v10.20.0 (giantswarm/helmclient#1012)

## [4.12.9] - 2026-03-19

### Changed

- Update module helm.sh/helm/v3 to v3.20.1
- Update module k8s.io/api to v0.35.2
- Update module k8s.io/apimachinery to v0.35.2
- Update module k8s.io/client-go to v0.35.2
- Update module sigs.k8s.io/controller-runtime to v0.23.3

## [4.12.8] - 2026-02-10

### Changed

- Update module github.com/giantswarm/kubeconfig/v4 to v4.1.4

## [4.12.7] - 2025-12-11

### Changed

- Update update module helm.sh/helm/v3 to v3.19.3

## [4.12.6] - 2025-11-07

### Changed

- Update module github.com/containerd/containerd from 1.7.28 to 1.7.29 (security)

## [4.12.5] - 2025-09-01

### Changed

- Update module github.com/ulikunitz/xz to v0.5.15 (security)

## [4.12.4] - 2025-08-14

### Changed

- Upgrade `helm.sh/helm/v3` to v3.18.5
- Dependency update, fixing CVE-2025-53547

## [4.12.3] - 2025-07-09

- Dependency updates

## [4.12.2] - 2025-05-30

- Dependency updates

## [4.12.1] - 2025-01-16

## [4.12.0] - 2024-05-17

## Changed

- Update `sigs.k8s.io/controller-runtime` package to `v0.16.3` version.

## [4.11.3] - 2024-04-09

- Dependency updates

## [4.11.2] - 2022-12-15

## [4.11.1] - 2022-10-06

## Added

- Return Chart annotations on loading.
- Add option to disable hooks.

## [4.11.0] - 2022-09-22

## Added

- Support timeout on deletion.

## [4.10.1] - 2022-06-22

### Fixed

- Return `pullChartFailedError` for OCI oras.Copy failures.

## [4.10.0] - 2022-04-07

### Added

- Add support for OCI charts.

### Changed

- Update Helm to v3.8.1

## [4.9.0] - 2021-12-13

### Changed

- Update Helm to v3.6.3

## [4.8.0] - 2021-08-13

### Fixed

- Downgrade Helm to v3.5.4 to use K8s 1.20 for compatibility with other libraries.

## [4.7.0] - 2021-08-03

### Changed

- Update Helm to v3.6.3

## [4.6.0] - 2021-04-30

### Added

- Added resource already exists error.

## [4.5.0] - 2021-03-26

### Changed

- Get RESTMapper as an argument.

## [4.4.0] - 2021-03-12

### Changed

- Update Helm to v3.5.3

## [4.3.0] - 2021-01-29

### Changed

- Change `GetReleaseHistory` to return multiple revisions. This is a breaking
change but this method is not currently used.

## [4.2.1] - 2021-01-26

### Changed

- Update controller-runtime version

## [4.2.0] - 2021-01-26

- Pass SkipCRDs to Helm client.

## [4.1.0] - 2020-12-14

### Changed

- Updated Helm to v3.4.2.

## [4.0.0] - 2020-12-11

### Changed

- Get `k8sClient`, `restClient` and `restConfig` from generator.

### Removed

- Delete `MergeValue` function.

## [3.0.1] - 2020-10-29

### Added

- Validate the cache to prevent pulling stale cache objects.

### Fixed

- Add replace for moby v20.10.0-beta1 to fix build issue on darwin.

## [3.0.0] - 2020-10-27

### Changed

- Updated k8sclient to v5.
- Prepare module v3.

## [2.1.4] - 2020-10-01

### Added

- Added release name as a label into the event count metrics.

## [2.1.3] - 2020-09-24

### Security

- Updated Helm to v3.3.4.
- Updated Kubernetes dependencies to v1.18.9.

## [2.1.2] - 2020-09-22

### Added

- Added event count metrics for delete, install, rollback and update of Helm releases.

### Changed

- Fix structs merging error.


## [2.1.1] - 2020-09-21

### Security

- Updated Helm to v3.3.3.

## [2.1.0] - 2020-08-17

### Changed

- Updated Helm to v3.3.0.

## [2.0.0] - 2020-08-10

### Changed

- Updated Kubernetes dependencies to v1.18.5.
- Updated Helm to v3.2.4.
- Disable OpenAPI validation as some charts we need to deploy will contain
validation errors.

## [1.0.6] - 2020-08-05

### Added

- Add rollback support.

## [1.0.5] - 2020-07-17

### Added

- Add timeouts for installing or upgrading helm releases.

## [1.0.4] - 2020-07-13

### Changed

- Upgrade k8sclient to v3.1.1.

## [1.0.3] 2020-06-15

### Changed

- Add new yaml parsing errors.

## [1.0.2] 2020-05-29

- Add new validation error for both install and upgrade cases.

## [1.0.1] 2020-05-26

### Added

- Added manifest validation error.

### Security

- Updated Helm to [v3.1.3](https://github.com/helm/helm/releases/tag/v3.1.3) for security fix.

## [1.0.0] 2020-05-18

### Changed

- Updated to support Helm 3; To keep using Helm 2, please use version 0.2.X.

## [0.2.2] 2020-04-09

### Changed

- Add Helm revision number to GetReleaseHistory.

## [0.2.1] 2020-04-08

### Changed

- Handle 503 errors when pulling chart tarballs fails.
- Make HTTP client timeout for pulling chart tarballs configurable.

## [0.2.0] 2020-03-25

### Changed

- Switch from dep to go modules.
- Use architect orb.

## [0.1.0] 2020-03-19

### Added

- First release.

[Unreleased]: https://github.com/giantswarm/helmclient/compare/v4.12.9...HEAD
[4.12.9]: https://github.com/giantswarm/helmclient/compare/v4.12.8...v4.12.9
[4.12.8]: https://github.com/giantswarm/helmclient/compare/v4.12.7...v4.12.8
[4.12.7]: https://github.com/giantswarm/helmclient/compare/v4.12.6...v4.12.7
[4.12.6]: https://github.com/giantswarm/helmclient/compare/v4.12.5...v4.12.6
[4.12.5]: https://github.com/giantswarm/helmclient/compare/v4.12.4...v4.12.5
[4.12.4]: https://github.com/giantswarm/helmclient/compare/v4.12.3...v4.12.4
[4.12.3]: https://github.com/giantswarm/helmclient/compare/v4.12.2...v4.12.3
[4.12.2]: https://github.com/giantswarm/helmclient/compare/v4.12.1...v4.12.2
[4.12.1]: https://github.com/giantswarm/helmclient/compare/v4.12.0...v4.12.1
[4.12.0]: https://github.com/giantswarm/helmclient/compare/v4.11.3...v4.12.0
[4.11.3]: https://github.com/giantswarm/helmclient/compare/v4.11.2...v4.11.3
[4.11.2]: https://github.com/giantswarm/helmclient/compare/v4.11.1...v4.11.2
[4.11.1]: https://github.com/giantswarm/helmclient/compare/v4.11.0...v4.11.1
[4.11.0]: https://github.com/giantswarm/helmclient/compare/v4.10.1...v4.11.0
[4.10.1]: https://github.com/giantswarm/helmclient/compare/v4.10.0...v4.10.1
[4.10.0]: https://github.com/giantswarm/helmclient/compare/v4.9.0...v4.10.0
[4.9.0]: https://github.com/giantswarm/helmclient/compare/v4.8.0...v4.9.0
[4.8.0]: https://github.com/giantswarm/helmclient/compare/v4.7.0...v4.8.0
[4.7.0]: https://github.com/giantswarm/helmclient/compare/v4.6.0...v4.7.0
[4.6.0]: https://github.com/giantswarm/helmclient/compare/v4.5.0...v4.6.0
[4.5.0]: https://github.com/giantswarm/helmclient/compare/v4.4.0...v4.5.0
[4.4.0]: https://github.com/giantswarm/helmclient/compare/v4.3.0...v4.4.0
[4.3.0]: https://github.com/giantswarm/helmclient/compare/v4.2.1...v4.3.0
[4.2.1]: https://github.com/giantswarm/helmclient/compare/v4.2.0...v4.2.1
[4.2.0]: https://github.com/giantswarm/helmclient/compare/v4.1.0...v4.2.0
[4.1.0]: https://github.com/giantswarm/helmclient/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/giantswarm/helmclient/compare/v3.0.1...v4.0.0
[3.0.1]: https://github.com/giantswarm/helmclient/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/giantswarm/helmclient/compare/v2.1.4...v3.0.0
[2.1.4]: https://github.com/giantswarm/helmclient/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/giantswarm/helmclient/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/giantswarm/helmclient/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/giantswarm/helmclient/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/helmclient/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/giantswarm/helmclient/compare/v1.0.6...v2.0.0
[1.0.6]: https://github.com/giantswarm/helmclient/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/giantswarm/helmclient/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/giantswarm/helmclient/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/giantswarm/helmclient/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/helmclient/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/helmclient/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/helmclient/compare/v0.2.2...v1.0.0
[0.2.2]: https://github.com/giantswarm/helmclient/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/giantswarm/helmclient/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/helmclient/compare/v0.1.0...v0.2.0

[0.1.0]: https://github.com/giantswarm/helmclient/releases/tag/v0.1.0
