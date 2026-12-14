# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

Unreleased section should follow [Release Toolkit](https://github.com/newrelic/release-toolkit#render-markdown-and-update-markdown)

## Unreleased

## v2.27.1 - 2026-12-14

### ⛓️ Dependencies
- Updated golang patch version to v1.27.5

## v2.28.0 - 2026-12-10

### 🛡️ Security notices
- Updated golang version to v1.27.4
- Bump github.com/klauspost/compress to v1.20.2, go.opentelemetry.io/otel (and otel/trace, otel/metric) to v1.47.0, and golang.org/x/crypto to v0.59.0 to fix grype findings (GO-2026-6865, GO-2026-6975, GHSA-q7gw-24fr-5p69, GO-2026-5932)

### ⛓️ Dependencies
- Updated golang patch version to v1.27.5

## v2.27.0 - 2026-11-20

### 🛡️ Security notices
- Updated golang patch version to v1.26.11 to fix stdlib CVEs

## v2.26.1 - 2026-10-28

### 🛡️ Security notices
- Bump Go to 1.26.9 to fix stdlib vulnerabilities (CVE-2026-78667, CVE-2026-78669, CVE-2026-97031, CVE-2026-56866, CVE-2026-78663, CVE-2026-94439, CVE-2026-94448, CVE-2026-97032, CVE-2026-56857)
- Bump Go to 1.26.10 to fix stdlib vulnerabilities (CVE-2026-111943, CVE-2026-78660, CVE-2026-94440, CVE-2026-97030)

## v2.26.0 - 2026-10-07

### 🛡️ Security notices
- Bump apache/thrift to v0.25.0
- Bump golang.org/x/crypto to v0.57.0

## v2.25.0 - 2026-09-15

### 🛡️ Security notices
- update github.com/apache/thrift to v0.24.0 to address CVE-2026-43871
- update golang.org/x/crypto to v0.56.0 to fix [GO-2026-6355](https://pkg.go.dev/vuln/GO-2026-6355) and [GO-2026-6354](https://pkg.go.dev/vuln/GO-2026-6354) (SSH channel deadlock DoS)
- Signed the Windows `nri-cassandra.exe` binary during the installer build, not just the `.msi` wrapper, fixing Defender/VirusTotal false-positive detections.

## v2.24.0 - 2026-08-26

### 🛡️ Security notices
- Upgraded `github.com/moby/go-archive` from v0.2.0 to v0.3.0 to fix [GHSA-hfg8-hc9c-6c3h](https://github.com/advisories/GHSA-hfg8-hc9c-6c3h) (High severity - tar extraction path traversal)
- Upgraded `go.opentelemetry.io/otel` (and `otel/metric`, `otel/trace`) from v1.43.0 to v1.44.0 to fix [GHSA-5wrp-cwcj-q835](https://github.com/advisories/GHSA-5wrp-cwcj-q835) (Medium severity - unbounded baggage header length)
- Upgraded `github.com/klauspost/compress` from v1.18.5 to v1.18.7 to fix [GHSA-259r-337f-4rfw](https://github.com/advisories/GHSA-259r-337f-4rfw) (OOB read in `s2`\)

## v2.23.1 - 2026-08-19

### ⛓️ Dependencies
- Updated golang patch version to v1.26.6

## v2.23.0 - 2026-08-12

### 🛡️ Security notices
- Added explicit `permissions` blocks to GitHub Actions workflows
- Added `security-events: write` permission to the security scan workflow so scan results can be uploaded

## v2.22.0 - 2026-07-28

### 🛡️ Security notices
- Upgraded `golang.org/x/crypto` from v0.52.0 to v0.54.0 to fix [CVE-2026-39829](https://www.cve.org/CVERecord?id=CVE-2026-39829) (RSA/DSA key size DoS), [CVE-2026-39830](https://www.cve.org/CVERecord?id=CVE-2026-39830) (SSH goroutine/resource leak), [CVE-2026-39831](https://www.cve.org/CVERecord?id=CVE-2026-39831) (FIDO/U2F User Presence bypass), [CVE-2026-39834](https://www.cve.org/CVERecord?id=CVE-2026-39834) (SSH integer overflow infinite loop), [CVE-2026-42508](https://www.cve.org/CVERecord?id=CVE-2026-42508) (SSH CA revocation bypass), [CVE-2026-46595](https://www.cve.org/CVERecord?id=CVE-2026-46595) (SSH authorization bypass), [CVE-2026-46598](https://www.cve.org/CVERecord?id=CVE-2026-46598) (ed25519 panic)
- Upgraded `golang.org/x/sys` from v0.45.0 to v0.47.0

### ⛓️ Dependencies
- Updated golang patch version to v1.26.5

## v2.21.0 - 2026-07-15

### 🛡️ Security notices
- Upgraded `golang.org/x/crypto` from v0.45.0 to v0.52.0 to fix [CVE-2026-39827](https://github.com/advisories/GHSA-qpw4-5x99-6vjp) (High severity)
- Upgraded `go.opentelemetry.io/otel` from v1.40.0 to v1.41.0 to fix [GHSA-mh2q-q3fh-2475](https://github.com/advisories/GHSA-mh2q-q3fh-2475) (High severity)
- Upgraded `github.com/newrelic/nrjmx/gojmx` to fix [GHSA-x744-4wpc-v9h2](https://github.com/advisories/GHSA-x744-4wpc-v9h2) (High severity) and [GHSA-4vq8-7jfc-9cvp](https://github.com/advisories/GHSA-4vq8-7jfc-9cvp) (Low severity)

## v2.20.1 - 2026-06-10

### ⛓️ Dependencies
- Updated golang patch version to v1.26.4

## v2.20.0 - 2026-05-18

### 🛡️ Security notices
- update github.com/apache/thrift to v0.23.1-0.20260429145742-d2acd3c49e58

### ⛓️ Dependencies
- Updated golang patch version to v1.26.3

## v2.19.0 - 2026-04-17

### 🛡️ Security notices
- upgrade go to v1.25.9

## v2.18.0 - 2026-03-29

### 🛡️ Security notices
- update go to v1.25.8
- update nrjmx/gojmx to fix transitive CVEs

## v2.17.1 - 2026-02-05

### ⛓️ Dependencies
- Updated golang patch version to v1.25.7

## v2.17.0 - 2026-02-04

### 🛡️ Security notices
- Updated golang patch version to v1.25.6

## v2.16.1 - 2025-12-10

### ⛓️ Dependencies
- Updated golang patch version to v1.25.5

## v2.16.0 - 2025-11-05

### 🛡️ Security notices
- Updated golang version to v1.25.3

### 🚀 Enhancements
- Updated nrjmx-fips patch version to v2.10.2

## v2.15.0 - 2025-09-03

### 🚀 Enhancements
- Add FIPS compliant packages

## v2.14.7 - 2025-08-13

### ⛓️ Dependencies
- Updated golang patch version to v1.24.6

## v2.14.6 - 2025-07-24

### 🐞 Bug fixes
- Rereleasing due to bad release

## v2.14.5 - 2025-07-10

### ⛓️ Dependencies
- Updated golang patch version to v1.24.5

## v2.14.4 - 2025-07-02

### ⛓️ Dependencies
- Updated golang version to v1.24.4

## v2.14.3 - 2025-02-05

### ⛓️ Dependencies
- Updated golang patch version to v1.23.6

## v2.14.2 - 2025-01-29

### ⛓️ Dependencies
- Updated golang patch version to v1.23.5

## v2.14.1 - 2024-12-04

### ⛓️ Dependencies
- Updated golang patch version to v1.23.4

## v2.14.0 - 2024-10-09

### dependency
- Upgrade go to 1.23.2

### 🚀 Enhancements
- Upgrade integrations SDK so the interval is variable and allows intervals up to 5 minutes

## v2.13.10 - 2024-09-11

### ⛓️ Dependencies
- Updated golang version

## v2.13.9 - 2024-08-14

### ⛓️ Dependencies
- Updated golang version to v1.22.6

## v2.13.8 - 2024-07-03

### ⛓️ Dependencies
- Updated golang version to v1.22.5

## v2.13.7 - 2024-06-26

### ⛓️ Dependencies
- Updated golang version to v1.22.4
- Updated github.com/newrelic/nrjmx/gojmx digest

## v2.13.6 - 2024-05-08

### ⛓️ Dependencies
- Updated golang version to v1.22.3

## v2.13.5 - 2024-04-10

### ⛓️ Dependencies
- Updated golang version

## v2.13.4 - 2024-02-22

### 🐞 Bug fixes
- Update publish schema

## v2.13.3 - 2024-02-21

### 🐞 Bug fixes
- Fix MBeanAttribute names to match the actual attribute names for metrics: 'db.threadpool.nativeTransportRequestActiveTasks', 'db.threadpool.nativeTransportRequestCompletedTasks', and 'db.threadpool.nativeTransportRequestPendingTasks'

### ⛓️ Dependencies
- Updated github.com/newrelic/infra-integrations-sdk to v3.8.2+incompatible

## v2.13.2 - 2023-08-02

### ⛓️ Dependencies
- Updated golang to v1.20.7

## v2.13.1 - 2023-07-19

### ⛓️ Dependencies
- Updated golang version to 1.20

## 2.13.0 (2023-05-11)
### Changed
- Disable CGO
### Added
- Include NTR threadpool metrics

## 2.12.0 (2023-03-08)
### Changed
- Updated gojmx library to [v2.3.2](https://github.com/newrelic/nrjmx/releases/tag/v2.3.2)
- Upgraded Go version to 1.19
- General upgrade of all dependencies

## 2.11.0 (2022-09-06)
### Changed
- Updated gojmx library to [v2.2.2](https://github.com/newrelic/nrjmx/releases/tag/v2.2.2)
- Optimisation of number of JMX queries by removing wildcards when possible and fetching only the required attributes.
### Added
- `ENABLE_INTERNAL_STATS` configuration option. When this option is enabled and the integration is running in verbose mode it will output in the logs nrjmx internal query statistics. This will be handy when troubleshooting performance issues.
- [BETA] Added long-running mode (LONG_RUNNING config option). When running in this mode the RMI connection will be reused instead of creating a new one every collection.
- [BETA] Added MBean filtering configuration.
```yaml
METRICS_FILTER: >-
  exclude:
    - "*"
  include:
    - client.connectedNativeClients
    - db.droppedRangeSliceMessagesPerSecond
    - db.tombstoneScannedHistogram999thPercentile
```

### Fixed
- Issue when JMX connection is opened unnecessarily in Inventory collection mode.

## 2.10.2 (2022-06-10)
### Changed
- Use Go 1.18 to compile the integration
- Bump dependencies: 
  `github.com/newrelic/infra-integrations-sdk` to version `3.7.3+incompatible`
  `github.com/stretchr/testify` to version `1.7.2`
### Added
* Cassandra Logging Template File (#87)

## 2.10.1 (2022-05-24)
### Changed
* Updated gojmx library to v2.0.2

## 2.10.0 (2022-04-11)
### Added
* migrate to gojmx by @cristianciutea in https://github.com/newrelic/nri-cassandra/pull/82

## 2.9.1 (2021-10-20)
### Added
Added support for more distributions:
- Debian 11
- Ubuntu 20.10
- Ubuntu 21.04
- SUSE 12.15
- SUSE 15.1
- SUSE 15.2
- SUSE 15.3
- Oracle Linux 7
- Oracle Linux 8

## 2.9.0 (2021-08-30)
### Changed
- Moved default config.sample to [V4](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-newer-configuration-format/), added a dependency for infra-agent version 1.20.0

Please notice that old [V3](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-standard-configuration-format/) configuration format is deprecated, but still supported.

## 2.8.1 (2021-06-10)
### Changed
- ARM support added

## 2.8.0 (2021-05-04)
### Changed
- Update Go to v1.16.
- Migrate to Go Modules
- Update Infrastracture SDK to v3.6.7.
- Update other dependecies.

## 2.7.0 (2021-03-30)
### Changed
- Upgraded to Infrastructure SDK v3.6.6 which has a fix for handling warning messages from [nrjmx](https://github.com/newrelic/nrjmx).

## 2.6.0 (2020-11-19)
### Changed
- Enable JMX connections with SSL/TLS.
- Updated the configuration sample to include the hostname for inventory required
  for entity naming.

## 2.5.0 (2020-09-07)
### Changed
- Add hinted handoff manager metrics

## 2.4.2 (2020-04-16)
### Changed
- Upgraded to SDK v3.6.3. This version provides improvements for jmx error handling.
- Handle jmx client error. Stop query execution when jmx tool has stopped. 

## 2.4.1 (2020-04-07)
### Changed
- Upgraded to SDK v3.6.2. This version provides a fix for an issue which caused some debug logs to be lost.

## 2.4.0 (2019-11-22)
### Changed
- Renamed the integration executable from nr-cassandra to nri-cassandra in order to be consistent with the package naming. **Important Note:** if you have any security module rules (eg. SELinux), alerts or automation that depends on the name of this binary, these will have to be updated.

## 2.3.0 (2019-11-18)
### Added
- Add nrjmx version dependency to 1.5.2, so jmxterm can be bundled within
  package.
- Upgraded to SDK v3.5.0. This version provides improvements for jmx support and also better error handling.

## 2.2.0 (2019-04-29)
### Added
- Upgraded to SDK v3.1.5. This version implements [the aget/integrations
  protocol v3](https://github.com/newrelic/infra-integrations-sdk/blob/cb45adacda1cd5ff01544a9d2dad3b0fedf13bf1/docs/protocol-v3.md),
  which enables [name local address replacement](https://github.com/newrelic/infra-integrations-sdk/blob/cb45adacda1cd5ff01544a9d2dad3b0fedf13bf1/docs/protocol-v3.md#name-local-address-replacement).
  and could change your entity names and alarms. For more information, refer
  to:
  
  - https://docs.newrelic.com/docs/integrations/integrations-sdk/file-specifications/integration-executable-file-specifications#h2-loopback-address-replacement-on-entity-names
  - https://docs.newrelic.com/docs/remote-monitoring-host-integration://docs.newrelic.com/docs/remote-monitoring-host-integrations 

## 2.1.0 (2019-04-08)
### Added
- Remote monitoring option. It enables monitoring multiple instances, 
  more information can be found at the [official documentation page](https://docs.newrelic.com/docs/remote-monitoring-host-integrations).

## 2.0.3 (2018-12-04)
### Added
- Fix bug that made db.keyspace, db.columnFamily,db.keyspaceAndColumnFamily to be filled with default values.

## 2.0.2 (2018-09-12)
### Added
- Fix `integrationVersion` field for cassandra integration.

## 2.0.0 (2018-09-6)
### Added
- Updated SDK to v3.
- Cache collision bug fixed.

## 1.2.0 (2018-07-11)
### Added
- Add threadpool and histogram metrics

## 1.1.0 (2017-10-16)
### Added
- Set column families limit as a configurable value
- Set query timeout as a configurable value

## 0.1.0
### Added
- Initial release, which contains inventory and metrics data
