# Changelog

This project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.8](https://github.com/arlequins/beat-coding-agent/compare/v0.2.7...v0.2.8) (2026-12-26)


### Bug Fixes

* **deps:** address dependency security alerts ([#33](https://github.com/arlequins/beat-coding-agent/issues/33)) ([e7e3391](https://github.com/arlequins/beat-coding-agent/commit/e7e339163ad8da935d57f2c39ca235dfbc444cc9))
* **deps:** secure remaining dependencies ([#35](https://github.com/arlequins/beat-coding-agent/issues/35)) ([3a2dc1e](https://github.com/arlequins/beat-coding-agent/commit/3a2dc1eaace90f0559978ced79e021b9a1ffb578))

## [0.2.7](https://github.com/arlequins/beat-coding-agent/compare/v0.2.6...v0.2.7) (2026-12-12)


### Bug Fixes

* **deps:** patch web and transitive dependencies ([#28](https://github.com/arlequins/beat-coding-agent/issues/28)) ([39cfd02](https://github.com/arlequins/beat-coding-agent/commit/39cfd028ba67bf2571e504ed0582807e15d47177))

## [0.2.6](https://github.com/arlequins/beat-coding-agent/compare/v0.2.5...v0.2.6) (2026-11-09)


### Bug Fixes

* **cache:** bypass oversized S3 cache writes ([#23](https://github.com/arlequins/beat-coding-agent/issues/23)) ([3b1f729](https://github.com/arlequins/beat-coding-agent/commit/3b1f729f844f356b6bb10d2ab10aacf9aa0269bf))

## [0.2.5](https://github.com/arlequins/beat-coding-agent/compare/v0.2.4...v0.2.5) (2026-10-31)


### Bug Fixes

* **deps:** resolve remaining Dependabot vulnerabilities ([#20](https://github.com/arlequins/beat-coding-agent/issues/20)) ([1ea68b0](https://github.com/arlequins/beat-coding-agent/commit/1ea68b02c26a4b3d65cc5b47129a3a6a28eb54ab))

## [0.2.4](https://github.com/arlequins/beat-coding-agent/compare/v0.2.3...v0.2.4) (2026-10-31)


### Bug Fixes

* resolve dependency security findings and pending update conflicts ([1ba50a6](https://github.com/arlequins/beat-coding-agent/commit/1ba50a66509cb1a395e5495a7174431a37d2ad25))
* resolve dependency update conflicts and security checks ([74fee12](https://github.com/arlequins/beat-coding-agent/commit/74fee12b091590fed2d374e96d92bb90d0fab435))
* skip sandbox smoke when endpoints are unconfigured ([#12](https://github.com/arlequins/beat-coding-agent/issues/12)) ([f53c51d](https://github.com/arlequins/beat-coding-agent/commit/f53c51d895f07daeb88538f892e9e830308f4e6b))

## [0.2.3](https://github.com/arlequins/beat-coding-agent/compare/v0.2.2...v0.2.3) (2026-08-14)


### Bug Fixes

* **security:** remove vulnerable transitive esbuild ([0cde7e5](https://github.com/arlequins/beat-coding-agent/commit/0cde7e5f9ab977b7fecd69319d74080b053e5d59))

## [0.2.2](https://github.com/arlequins/beat-coding-agent/compare/v0.2.1...v0.2.2) (2026-08-14)


### Bug Fixes

* **security:** parse html before indexing ([ba01ae9](https://github.com/arlequins/beat-coding-agent/commit/ba01ae9b42df39b9893038f9bd8d538d7f0a2b23))

## [0.2.1](https://github.com/arlequins/beat-coding-agent/compare/v0.2.0...v0.2.1) (2026-08-14)


### Bug Fixes

* **ci:** enable manual code scanning validation ([f149599](https://github.com/arlequins/beat-coding-agent/commit/f1495993d7abc0ceafac1c312f6fa2da1faecdda))

## [0.2.0](https://github.com/arlequins/beat-coding-agent/compare/v0.1.0...v0.2.0) (2026-08-14)


### Features

* add private coding agent knowledge workflow ([10a97eb](https://github.com/arlequins/beat-coding-agent/commit/10a97ebc2688ff66d78da856d5add6f6b3a9f6e7))
* add private coding agent knowledge workflow ([22bcfb5](https://github.com/arlequins/beat-coding-agent/commit/22bcfb57d76b570208c41aed769719122fb0d668))
* initialize Beat coding agent ([7e77bc5](https://github.com/arlequins/beat-coding-agent/commit/7e77bc5680f69ac94f0f5dcfc086ca791409e7aa))


### Bug Fixes

* allow pull request secret scan metadata ([39ae05d](https://github.com/arlequins/beat-coding-agent/commit/39ae05d72fc42b7266c5db25939c81b1f8a3a5e8))
* move local development ports out of common range ([9ae0740](https://github.com/arlequins/beat-coding-agent/commit/9ae0740a58621d9a32780c00f2814cf2c1d013be))

## [0.1.0] - 2026-08-14

### Added

- Beat OIDC-authenticated personal coding assistant workspace.
- Read-only code and development-document conversations with citations.
- Local MinIO, Ollama, OIDC mock, unit tests, Playwright E2E, and SST checks.
- Explicit boundary separating coding memory from Beat Agent counseling memory.
