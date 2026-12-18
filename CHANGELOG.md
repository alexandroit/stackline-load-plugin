# Changelog

## 1.0.6 - 2026-12-18

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## 1.0.5 - 2026-11-04

- Remove @npmcli/config and its vulnerable glob/minimatch dependency closure; compute the same global prefix from Node built-ins.
- Preserve PREFIX precedence, Unix DESTDIR, Windows defaults, and Electron/NVM behavior with integration regressions.
- Update import-meta-resolve and development remark-lint aliases to available 1.0.2 releases.
- Use patched Node.js 22, 24, and 26 in CI and Node.js 24 for publication.

## 1.0.2 - 2026-09-28

- Pin verified Stackline maintenance forks under the existing dependency import names; see `DEPENDENCY_UPDATES.md`.
- Preserve the package API, supported runtimes, upstream comparison tests, and original licenses.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.

## 1.0.0

- Fork load-plugin 5.1.0 under @stackline with its MIT license and Promise API.
- Update @npmcli/config to ^10.13.0 and supply the now-required constructor npmPath; retain loadGlobalPrefix-only behavior.
- Update import-meta-resolve to ^4.2.0, using moduleResolve to retain missing-file/directory errors and fallback across cwd entries.
- Preserve prefix/global resolution and avoid host environment mutation; add focused regressions.
- Replace obsolete development tooling with native Node tests and current TypeScript; commit an audited lockfile.
