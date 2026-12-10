# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## react-project

Critical matches: 5 → 0. Remaining counts: {"LOW": 15, "HIGH": 48, "MODERATE": 53}.
Updates: cross-spawn, websocket-driver, tar.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "react-project",   "manifest_sha256": "3bf0e69121130e2420342e063fc69e28b6e8c4d0090cc871efeb1f998eb4fd95",   "lock_sha256": "30fb58a665bbbef70292a76c4ac5de6ac70d70599e638bd229450a8887c6dadd",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
