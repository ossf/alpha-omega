# OpenJS Foundation Security Update: November 2026

*Covering November 2026 | Powered by the Alpha-Omega Partnership*

This month's work focused on Node.js security and regular release preparation and promotion,
release documentation, and security triage. Below is a summary of completed
items across Node.js core, release tooling, security release support, and documentation.

## Security Release Support & Triage

Security release work included release post updates, vulnerability checking tests, and triage follow-up.

- November security release
  1. Pre-release
     - Review triaged reports and dependencies to update
     - Announcement: https://github.com/nodejs/nodejs.org/pull/9311
     - Backport and run CI on security patches: 31 private PRs
     - Release proposals: 3 private PRs
  2. Release day
     - Build release artefacts
     - Post-release announcement: https://github.com/nodejs/nodejs.org/pull/9328
     - Request report disclosure and publish CVEs
  3. Post release cleanup
     - Forward-port security fixes to `main`
     - Release them on Node.js 27 Alpha
     - Adding self as security steward: https://github.com/nodejs/node/pull/67434
- December security release
  1. Pre-release
     - Review triaged reports and dependencies to update
     - Run CI on pending security patches
- OpenJS CNA migration; with the project migrating to OpenJS CNA, it was the
  opportunity for Antoine and Ulises to sync on getting the tooling ready on both side.

## Node.js regular release work

Cutting regular releases is part of the security work, as the more the active
branches diverge, the harder it is to apply the security patches.

- Node.js 27 Alpha:
  - 27.0.0-alpha.0.1.0: https://github.com/nodejs/node/pull/67415, 
  - 27.0.0-alpha.0.1.1: https://github.com/nodejs/node/pull/67515
  - 27.0.0-alpha.0.2.0: https://github.com/nodejs/node/pull/67757
- Node.js 26 Active LTS:
  - 26.14.0: https://github.com/nodejs/node/pull/67664
- Node.js 24 Maintenance LTS:
  - 24.23.0: https://github.com/nodejs/node/pull/67663

## CI and tooling health

To ensure changes to Node.js (incl. security patches) do not introduce unforeseen
regressions, it is very important to be able to confidently rely on tooling and
continuous integration (CI).

- Release line maintenance:
    - \[v24.x] tools: update macOS runner https://github.com/nodejs/node/pull/67460
    - \[v26.x] lib: move _http_* to internal/http https://github.com/nodejs/node/pull/67546
    - \[v26.x] V8 backports https://github.com/nodejs/node/pull/67452
- CI reliability and maintenance
    - test: fix `test-config-json-schema` with `--openssl-use-def-ca-store` https://github.com/nodejs/node/pull/67200
    - test: ignore ECONNRESET in test-gc-net-timeout https://github.com/nodejs/node/pull/67514
    - test: reduce flakiness of test-worker-memory https://github.com/nodejs/node/pull/67513
    - tools: pin Cachix version on x86_64_darwin https://github.com/nodejs/node/pull/67738
    - tools: pin remaining Cachix version on x86_64_darwin https://github.com/nodejs/node/pull/67743
    - tools: avoid swallowing errors in GHA https://github.com/nodejs/node/pull/67548
- Release tooling:
    - chore: do not run CI more than once https://github.com/nodejs/branch-diff/pull/101
    - doc: fix security pre-alert template https://github.com/nodejs/node/pull/67240
    - feat: add sequence-drop passthru CLI flag https://github.com/nodejs/branch-diff/pull/99
    - tools: avoid early exit in release proposal linter https://github.com/nodejs/node/pull/67666
- Linter and codebase maintainability improvements:
    - tools: add linter rule to enforce use of `SafePromiseAllReturnArrayLike` https://github.com/nodejs/node/pull/67791
    - tools: add linter rule to enforce use of `SafePromiseAllReturnVoid` https://github.com/nodejs/node/pull/67726
    - tools: allow unused variables named only with underscores https://github.com/nodejs/node/pull/67883
    - tools: bump Python linter version https://github.com/nodejs/node/pull/67888
    - tools: enable strict mode for yamllint https://github.com/nodejs/node/pull/67380
    - tools: fix lint-py with Ruff 0.17.4 https://github.com/nodejs/node/pull/67792
    - tools: remove duplicate variables https://github.com/nodejs/node/pull/67511
- DX:
    - tools: use vendored trust store in shell.nix https://github.com/nodejs/node/pull/67318
    - tools: aggregate Nix changes in a table https://github.com/nodejs/node/pull/67348
    - tools: do not vendor libffi testsuite nor doc https://github.com/nodejs/node/pull/67866

## In progress

The following work remained open at the end of the month.

- build: enable Perfetto by default https://github.com/nodejs/node/pull/65794
- build: move SSL-specific code out of configure.py https://github.com/nodejs/node/pull/67218
- chore: remove `gitexec` in favor of built-in `spawn` https://github.com/nodejs/branch-diff/pull/100
- feat: add `--path` CLI flag https://github.com/nodejs/branch-diff/pull/102
- feat(git-node): improve UX of updating a release proposal https://github.com/nodejs/node-core-utils/pull/1252
- feat(git-node): limit the number of prompts for security work https://github.com/nodejs/node-core-utils/pull/1248
- feat(git-node): list missing security patches https://github.com/nodejs/node-core-utils/pull/1246
- feat(git-node): simplify `security --start` https://github.com/nodejs/node-core-utils/pull/1240
- fix(git-node): do not mark Alpha as pre-release https://github.com/nodejs/node-core-utils/pull/1258
- repl: do not depend on user-mutable `globalThis` https://github.com/nodejs/node/pull/67729
- src,lib: add experimental `node:formats/toml` module https://github.com/nodejs/node/pull/67874
