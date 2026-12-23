# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.
- Add `kyvernoPolicyExceptions.enabled` to turn off both PolicyExceptions. `kyverno.enabled` still turns off both as well.
- Forward `kyvernoPolicyExceptions` from the bundle to the workload chart, so `enabled` and `legacy.enabled` can be set on the bundle.

### Changed

- Use `cloudwatchevents.aws.upbound.io/v1beta2` for the EventBridge `Target`s, since the Upbound AWS providers v2 deprecate `v1beta1`.
- Update upstream Karpenter to v1.15.4
- Narrow the Karpenter network policy to the API server, the AWS APIs and DNS, with metrics ingress only from the monitoring agent. DNS goes to CoreDNS, or to the upstream resolver when the pod does not use cluster DNS. A `CiliumNetworkPolicy` is rendered by default, with a plain `NetworkPolicy` as fallback.

## [2.6.0] - 2026-10-20

### Added

- Add `ec2:DescribeInstanceStatus` permission to the Karpenter IAM role, which Karpenter requires since v1.12 for its interruption health checks.

### Changed

- Update upstream Karpenter and its CRDs to v1.14.1. This might roll nodes because Karpenter v1.12 bumps the `EC2NodeClass` hash version from v4 to v5, which can mark existing nodes as drifted.
- Enable the `StaticCapacity` feature gate (`NodePool.spec.replicas`) in the `karpenter` chart defaults, as already done in `karpenter-bundle`. The feature is still alpha upstream, and we offer it as tech preview.

## [2.5.0] - 2026-09-29

### Added

- Add `iam:CreateServiceLinkedRole` permission to the Karpenter IAM role, scoped to the `AWSServiceRoleForEC2Spot` service-linked role, so Karpenter can create such role when launching spot instances in accounts where it does not exist yet.
- Support karpenter on EKS clusters

  - Add `eks:DescribeCluster` permission to discover the cluster endpoint
  - Conditionally depend on Kyverno and pod logs CRDs since security-bundle isn't yet implemented for cluster-eks and customers may disable that bundle and also observability-bundle for cluster adoption cases

### Fixed

- Strip `-`, `_`, and `.` from the `helm.sh/chart` label to support dev versions

## [2.4.1] - 2026-08-21

### Added

- HelmRelease: Add dependencies.

### Changed

- Run the E2E test suites automatically on release PRs by adding `.github/release-pr-body.md`.
- Bump OCIRepository to v1.
- Chart: Move PolicyException to `kube-system` to avoid depending on creation of the `policy-exceptions` namespace.

### Removed

- Removed `global.podSecurityStandards.enforced` helm value. The Kyverno `PolicyException` in `pss-exceptions.yaml` is now rendered unconditionally.

## [2.4.0] - 2026-04-28

### Added

- Add `cluster.x-k8s.io/cluster-name` label to the karpenter HelmRelease.
- Add `iam:GetInstanceProfile` permission to Karpenter IAM role.
- Add karpenter CRDs.
- Set `helm.sh/resource-policy: keep` on the karpenter CRDs so they survive HelmRelease uninstall and prevent cascade-deleting `NodePool`/`NodeClaim`/`EC2NodeClass` resources.

### Changed

- Switch e2e scale test from App CR to Flux HelmRelease for deploying hello-world, avoiding `values-schema-violation` errors caused by app-platform injected properties.
- Improve Crossplane ConfigMap fetching logic

## [2.3.0] - 2026-03-24

### Changed

- Migrate workload chart to use unmodified upstream Karpenter v1.8.1 chart as a Helm dependency (`alias: upstream`), eliminating fork maintenance.
- Bundle chart: add `giantswarm.workloadValues` transformer to route values under `upstream:` key with extras (`podLogs`, `global`) at top level.
- Bundle chart: convert proxy settings to `controller.env` entries for upstream compatibility.
- Bundle chart: add `giantswarm.combineImage` helper to merge split `registry`+`repository` into single `repository` path.
- Restructure bundle `values.yaml` into annotated BUNDLE-ONLY / UPSTREAM / EXTRAS sections.

### Removed

- Remove all forked upstream templates from workload chart (replaced by upstream dependency).
- Remove `vendir.yml`, `vendir.lock.yml`, `vendor/` directory, and `Makefile.custom.mk`.

## [2.2.0] - 2026-03-09

### Changed

- Add `io.giantswarm.application.audience: all` annotation to publish the app to the customer Backstage catalog.
- Migrate chart metadata annotations to `io.giantswarm.application.*` format for both the karpenter and karpenter-bundle charts.
- Update ABS config to replace `.appVersion` in Chart.yaml with version detected by ABS.

### Fixed

- Use `.Chart.AppVersion` instead of `.Chart.Version` for OCIRepository tag.

## [2.1.0] - 2026-03-01

### Added

- Add `PodLogs` and `PodMonitor` custom resources for observability data ingestion.
- Deployment: Add HTTP proxy support.

## [2.0.0] - 2026-01-28

### Added

- Add e2e tests for this app.
- Add `karpenter-bundle` chart that consolidates `karpenter-app` and `karpenter-crossplane-resources` into a single deployable bundle. The bundle includes:
  - HelmRelease and OCIRepository for deploying karpenter to workload clusters
  - IAM roles for karpenter and nodeclassgenerator via Crossplane
  - SQS queue and CloudWatch event rules for interruption handling

### Fixed

- Use only `clustertest` v3 instead of v2 and v3. We also upgraded to `apptest-framework` v3 due to this.

## [1.4.0] - 2025-10-17

### Changed

- Updated karpenter to 1.8.1
- Fixes RBAC issues when OwnerReferencesPermissionEnforcement featuregate is enabled by allowing finalizers sub'resource modification.

## [1.3.0] - 2025-10-02

### Changed

- Updated karpenter to 1.7.1

## [1.2.0] - 2025-09-11

### Changed

- Move PSS to policy-exceptions namespace.
- Move to Default Catalog.

## [1.1.1] - 2025-09-05

### Changed

- Enable spot to spot consolidation.
- Enable node repair.
- Set resources.

## [1.1.0] - 2025-09-05

### Changed

- Updated Karpenter to `v1.6.3`.

## [1.0.0] - 2025-06-09

### Changed

- Updated Karpenter to `v1.5.0`.
- Update README.
- Migrate to use `abs` to build the chart.

### Removed

- Drop deprecated `flowcontrol.apiserver.k8s.io/v1beta2` version of FlowSchema and PriorityLevelConfiguration.

## [0.14.0] - 2024-11-28

### Changed

- Deploy the `ServiceMonitor` by default.

## [0.13.0] - 2024-08-26

### Changed

- Detect and use latest `flowcontrol` API version.
- Update PolicyExceptions to v2 and fallback to v2beta1.

## [0.12.1] - 2024-05-09

### Changed

- Set interruption queue
- Remove default values

## [0.12.0] - 2024-04-29

## [0.11.0] - 2024-04-17

### Changed

- Remove node-renewer, in CAPA we will rely on TTL or manual roll of the nodes.

## [0.10.1] - 2024-02-06

### Changed

- Change role name to crossplane managed.

## [0.10.0] - 2024-02-06

### Changed

- Use crossplane configmap to configure account and AWS resources.

## [0.9.3] - 2024-02-06

## [0.9.2] - 2024-02-05

## [0.9.1] - 2024-02-05

### Changed

- Image registry
- Update Architect orb

## [0.9.0] - 2024-01-16

### Changed

- Use `batch/v1` for Cronjob.

## [0.8.0] - 2023-10-31

### Added

- Add PSS exceptions.

#### Changed

- Add flowschema for API resilience.

## [0.7.0] - 2023-10-12

- Add node-renewer that will replace nodes during upgrades.

## [0.6.1] - 2023-08-30

## [0.6.0] - 2023-08-29

### Changed

- Fixed ARN for AWS China

## [0.5.0] - 2023-08-10

### Added

- `app.kubernetes.io/instance` and `app.kubernetes.io/name` labels

### Changed

- Upgrade to Karpenter 0.29.2
- Create ServiceMonitor by default

## [0.4.0] - 2023-08-04

### Changed

- Updated Karpenter to 0.28

## [0.3.0] - 2023-06-29

### Changed

- Completely moved to Helm chart dependency
- Reverted Karpenter to 0.27

## [0.2.0] - 2023-06-27

### Added

- Enable consolidation in the Provisioner
- Add `giantswarm.io/cluster` AWS tag for unified overview in AWS cost explorer

### Changed

- Updated Karpenter to v0.28.0

## [0.1.0] - 2023-06-08

### Added

- First release of Karpenter-app

[Unreleased]: https://github.com/giantswarm/karpenter-app/compare/v2.6.0...HEAD
[2.6.0]: https://github.com/giantswarm/karpenter-app/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/karpenter-app/compare/v2.4.1...v2.5.0
[2.4.1]: https://github.com/giantswarm/karpenter-app/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/giantswarm/karpenter-app/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/giantswarm/karpenter-app/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/karpenter-app/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/karpenter-app/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/giantswarm/karpenter-app/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/giantswarm/karpenter-app/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/karpenter-app/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/karpenter-app/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/giantswarm/karpenter-app/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/karpenter-app/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/karpenter-app/compare/v0.14.0...v1.0.0
[0.14.0]: https://github.com/giantswarm/karpenter-app/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/giantswarm/karpenter-app/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/giantswarm/karpenter-app/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/giantswarm/karpenter-app/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/giantswarm/karpenter-app/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/giantswarm/karpenter-app/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/giantswarm/karpenter-app/compare/v0.9.3...v0.10.0
[0.9.3]: https://github.com/giantswarm/karpenter-app/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/giantswarm/karpenter-app/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/giantswarm/karpenter-app/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/giantswarm/karpenter-app/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/giantswarm/karpenter-app/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/karpenter-app/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/giantswarm/karpenter-app/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/giantswarm/karpenter-app/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/karpenter-app/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/karpenter-app/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/karpenter-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/karpenter-app/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/karpenter-app/compare/v0.0.0...v0.1.0
