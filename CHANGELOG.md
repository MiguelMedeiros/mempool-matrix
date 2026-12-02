# Changelog

All notable changes to Mempool Matrix will be documented in this file.

## [1.0.7] - 2026-12-02

### Security

- Patched the pinned `node:22.23.1-alpine3.23` runtime image to remediate a
  Trivy-flagged HIGH finding, CVE-2026-140044 (BusyBox information disclosure
  via an unconfigured HTTP daemon document root), by extending the existing
  targeted `apk upgrade` to cover `busybox`, `busybox-binsh`, and `ssl_client`
  alongside `libcrypto3`/`libssl3`/`musl`/`musl-utils`/`zlib`.
- Ran `npm audit fix` to clear a dev-only critical command-injection advisory
  in `cross-spawn` (a transitive ESLint dependency, GHSA-ghv9-86vm-4v8m) and 7
  related moderate `minimatch`/`@typescript-eslint` findings. Production
  dependency audit remains unaffected (0 findings).
- Added a Dependabot `version-updates` config (npm + GitHub Actions) so
  routine minor/patch bumps arrive as grouped weekly pull requests.

### Maintenance

- Dependabot security alerts were already enabled; the new config only adds
  scheduled version-update pull requests on top of them.

## [1.0.6] - 2026-11-25

### Security

- Upgraded Next.js and `eslint-config-next` to 16.4.6, a patch release that
  backports Turbopack dev garbage-collection fixes and automatic route
  handler response compression. No application code changes were required.
- Patched the pinned `node:22.23.1-alpine3.23` runtime image to remediate
  Trivy-flagged HIGH findings CVE-2026-107891 (musl `regcomp` overflow) and
  CVE-2026-85091 (zlib `gz_vacate` heap overflow) by extending the existing
  targeted `apk upgrade` to cover `musl`, `musl-utils`, and `zlib` alongside
  `libcrypto3`/`libssl3`.
- Full and production dependency audits remain unaffected (7 pre-existing
  dev-only moderate findings in the lint toolchain, 0 in production).

## [1.0.5] - 2026-11-04

### Security

- Upgraded Next.js and `eslint-config-next` to 16.4.5, the November 2026
  security release, which fixes a high-severity cross-tenant cache
  disclosure when `unstable_cache` and `use cache` are combined, three
  medium-severity cache/response-framing disclosure advisories, and an
  SVG-rejection bypass in Image Optimization. Mempool Matrix does not use
  `unstable_cache`/`use cache` or `dangerouslyAllowSVG`, so none of the
  affected patterns are reachable, but the framework dependency is patched
  as defense in depth.
- Full and production dependency audits remain unaffected (8 pre-existing
  dev-only moderate findings in the lint toolchain, 0 in production).

## [1.0.4] - 2026-10-28

### Security

- Upgraded Next.js to 16.4.3 to remediate two critical unauthenticated
  remote-code-execution advisories (SVG image optimization on glibc-based
  Linux, and `use cache` typed-array deserialization) and a high-severity
  Server Actions denial-of-service advisory.
- Upgraded `eslint-config-next` to 16.4.3, which resolves the transitive
  `zod` high-severity denial-of-service advisory in the lint toolchain.
- Upgraded Vitest and `@vitest/coverage-v8` to 4.1.12, fixing the
  `@vitest/mocker` medium-severity advisory that Dependabot's automatic
  security update could not resolve due to a pinned-version conflict.
- Full and production dependency audits are zero.

## [1.0.3] - 2026-10-14

### Security

- Upgraded Next.js to 16.3.8 to remediate the critical `next/og`
  remote-code-execution advisory and the image-optimization SSRF advisory.
- Upgraded Sharp to 0.35.5 (librsvg CVE), pinned `source-map-js` 1.2.2, and
  refreshed transitive `brace-expansion` releases; the production audit is zero.
- Replaced the retired `brace-expansion` audit exception with one exact,
  development-only exception for `braces` (GHSA-vfj7-8cjw-p6xm), which has no
  patched release and is reachable only from the lint toolchain.

## [1.0.2] - 2026-09-09

### Changed

- Replaced pre-release container guidance with verified published-image,
  digest-pinning, source-build, reusable release, and private security-reporting
  workflows.

### Security

- Upgraded Next.js to 16.3.4 and Sharp to 0.35.4 to remediate remote-code-
  execution and image-processing advisories; refreshed Vitest and pinned the
  fixed `js-yaml` release so full and production dependency audits return zero.
- Updated the development-only Browserslist dependency past two high-severity
  denial-of-service and malformed custom-stats advisories; full and production
  dependency audits are clean.
- Upgraded the runtime Alpine OpenSSL libraries during image construction to fix
  `CVE-2026-14456` in both supported architectures.

## [1.0.1] - 2026-08-15

### Security

- Updated `js-yaml` to 4.3.1 to remediate quadratic CPU consumption in
  `!!omap` resolution.
- Updated transitive `brace-expansion` and `nanoid` releases to close denial-of-
  service advisories while keeping full and production dependency audits clean.

## [1.0.0] - 2026-07-27

### Added

- Five responsive visualization modes, transaction search and education views,
  fullscreen and mobile controls, fee telemetry, and historical statistics.
- Configurable mempool.space-compatible upstreams with runtime settings and
  persistent history, configuration, and last-known browser state.
- Polished public documentation, project branding, responsive artwork, metadata,
  and an installable PWA shell.
- A multi-stage, non-root Docker runtime with persistent named-volume support and
  an architecture-aware container smoke-test path.
- CI, dependency auditing, secret scanning, and a SemVer-gated release workflow
  that builds multi-architecture images with an SBOM and provenance.

### Security

- Hardened configurable upstream access with SSRF controls, checked DNS and
  connection pinning, redirect denial, bounded timeouts, and response limits.
- Added fail-closed settings authentication, bounded request bodies, rate limits,
  safe persistence, and consistent error handling for source probes and updates.
