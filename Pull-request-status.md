# Pull request status

Snapshot: 2026-10-04T16:16:07.888Z. Seven open PRs after the operator-authorized cleanup. This is a delivery queue, not a product acceptance count.

| PR | State | Owner | Scope and next condition |
| --- | --- | --- | --- |
| [#390](https://github.com/lambdasistemi/singular/pull/390) | Active | E371 / #383 | First interface slice. Later provider/evaluation slices remain open. |
| [#391](https://github.com/lambdasistemi/singular/pull/391) | Active | E371 / #381 | Stacked on #390. Retarget and fresh CI follow its landing; command/actor journey remains. |
| [#392](https://github.com/lambdasistemi/singular/pull/392) | Active | E371 / #389 | Shared Koios client in parallel; provider integration depends on #383. |
| [#384](https://github.com/lambdasistemi/singular/pull/384) | Paused | E209 / #233 | Explicit release required; retained local candidate/reviews/coverage gaps are in the PR body. |
| [#200](https://github.com/lambdasistemi/singular/pull/200) | Deferred | M1 scheduling / #195 | New intake and current-main checks required; no active worker. |
| [#246](https://github.com/lambdasistemi/singular/pull/246) | Deferred | M1 scheduling | External project setup and current-main checks remain unverified; no active worker. |
| [#354](https://github.com/lambdasistemi/singular/pull/354) | Release proposal | release-please / delivery owner | Automated v0.10.0 proposal; bot body retained. Latest published release is v0.9.0. |

## Superseded planning drafts

- [#308](https://github.com/lambdasistemi/singular/pull/308) is closed: ordinary CLI #299 was delivered through [#319](https://github.com/lambdasistemi/singular/pull/319). Closing this draft does not complete #300/#301.
- [#379](https://github.com/lambdasistemi/singular/pull/379) is closed: its socket-indexer plan was withdrawn. [#377](https://github.com/lambdasistemi/singular/issues/377) stays open and parked for future persistent storage.

Both source branches and all worktrees/receipts are retained. No implementation was merged, restarted or released by this cleanup. Each remaining PR has a status label; historical CI stays bound to the candidate that actually ran it. Active workers may publish new heads after this snapshot.

The [milestone story register](Milestone-1) maps every currently open M1 issue. Current dependencies: #383 interface first; #389 shared-client work can run in parallel, with provider integration after the switch; #381 is stacked on the interface and still needs command and independent-actor evidence. #376/#377 are later work. E209/#233 remains paused.

[Main source](https://github.com/lambdasistemi/singular/tree/4bba895c7923774a54838ca55908e42178835fb8) contains the merged #380/#382 slices; the old missing-clips blocker is historical. [v0.9.0](https://github.com/lambdasistemi/singular/releases/tag/v0.9.0) remains the latest published artifact. Neither source landing nor ticket closure proves the full current preprod or KERI outcome.
