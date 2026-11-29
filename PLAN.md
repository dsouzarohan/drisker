# Immediate plan

## State at handoff

The first read-only disk scanner increment is complete in
[PR #3](https://github.com/dsouzarohan/drisker/pull/3), awaiting review and merge.
The MIT-licensed foundation remains merged on main at `3ed1da4` (PR #2).
Check Git and PR state before resuming; the scanner is on
`feat/read-only-disk-scan`, not yet on main. Version remains `0.1.0`.

`drisker disk scan <path> [--json]` reports observed logical bytes and counts,
with explicit skip policy, partial results, checked counters, and bounded
traversal/diagnostics. Domain results and rendering are separate. See the
[contract](docs/disk-scan-contract.md), [architecture](docs/architecture.md), and
[completed milestone](ROADMAP.md#2-basic-read-only-disk-scanning) for details.
Driver discovery and maintenance remain unimplemented.

## Verification evidence

- Local Apple Silicon / Rust 1.99.1: formatting, Clippy with warnings denied,
  27 unit tests, 10 binary integration tests, build, help, version, and a JSON
  scan of `src` pass with locked dependencies. The Unix socket fixture passes
  outside the local sandbox with normal user permissions; no elevation needed.
- Native Windows x86_64 and macOS ARM64
  [scanner CI](https://github.com/dsouzarohan/drisker/actions/runs/46271500086)
  passes formatting, Clippy, tests, and builds at `f3ecc49`. Windows verifies
  junction reparse classification, skipped traversal, and root rejection.
- Documentation links, JSON example syntax, and whitespace pass local checks.
- Known limits: arbitrary reparse tags, cloud/network providers, real mounted
  volumes, and concurrent replacement are not comprehensively verified. Results
  are live observations, not snapshots or physical-containment guarantees.

## Scanner review outcome

- Fixed cwd handling and text escaping; depth diagnostics use the policy
  constant. Added deleted-cwd and formatting regressions.
- Iterator errors now end the affected directory and resume its parent, with
  persistent-error coverage. This is hardening: the claimed Windows endless
  iterator error is not confirmed on Rust 1.99.1, whose std clears the handle
  after FindNextFileW fails.
- Documented and tested `link/.` rejection after lexical normalization.
  Documented OS/provider full-path limits and partial `io_error` results before
  depth 256. The contract and architecture describe the final behavior.
- Local checks and native Windows/macOS CI above pass for this follow-up.
  No open review blockers remain; the next action is the PR diff review.

## Next increment: select the first filesystem-accounting extension

**Status:** Scope not selected; no next feature implementation started.

1. [ ] Finish the PR #3 diff review before merge.
2. [ ] Select one concrete requirement from roadmap milestone 3, such as
   allocated-size reporting or identity-based hard-link accounting. Define its
   behavior and native Windows fixture requirements before adding APIs.
3. [ ] Replace this selection plan with small implementation/verification tasks
   for the chosen requirement.

AGENTS.md holds standing workflow instructions. This is the only execution plan;
ROADMAP.md retains milestone outcomes and later features.
