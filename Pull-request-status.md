# Pull request status

**Snapshot: 7 October 2026.** Main is [25c79a01](https://github.com/lambdasistemi/singular/tree/25c79a018c5526f0f08cce8074cc5d86013811d8), with successful CI, Registry and Conformance runs. This is the current delivery queue, not a product acceptance count. The [milestone](Milestone-1) and [demo page](Demo-Path-2026-2027) retain the coverage gaps left by CI restructuring.

| PR | Public state | Scope and next condition |
|---|---|---|
| [#460](https://github.com/lambdasistemi/singular/pull/460) | Open; three failed checks at 6de04fb9 | Provider cleanup/read evidence. Bounded journey and node/boot/insert/config failures make the E2E aggregate red. Local repairs need their own review, published candidate and hosted results. Full original acceptance remains held. |
| [#433](https://github.com/lambdasistemi/singular/pull/433) | Draft; red historical head 6939c8a8 | Separate-terminal harness. Public request data and state-token joining remain dependencies; no completed independent-actor outcome. |
| [#421](https://github.com/lambdasistemi/singular/pull/421) | Draft; red historical head ddcff12e | Public datum/fold inputs. Current local implementation is distinct from the published candidate. Resolve its citation-check failure and complete current-head integration. |
| [#418](https://github.com/lambdasistemi/singular/pull/418) | Draft; red historical head 88763d37 | Typed command narration; local work continues beyond the public draft. |
| [#384](https://github.com/lambdasistemi/singular/pull/384) | Paused draft | E209/#233 remains paused; public intake checks do not accept its retained local implementation or uncovered constructor evidence. |
| [#354](https://github.com/lambdasistemi/singular/pull/354) | Automated release proposal | Proposes v0.10.0; v0.9.0 remains the latest published release. Release readiness is a separate decision. |
| [#246](https://github.com/lambdasistemi/singular/pull/246) | Deferred draft; historical lint failure | Project tracking maintenance requires a fresh intake and current-main checks. |
| [#200](https://github.com/lambdasistemi/singular/pull/200) | Deferred draft | Commit-subject maintenance requires a fresh intake; not active demo delivery. |

Interface/client/replay PRs #390/#391/#392 and later #402/#410/#411 are merged. The fold-control and attach-window repairs #440/#434 are merged. Their source landings do not close #381/#383/#389 or the Demo 1 outcome.

The retired planning drafts #308 and #379 remain closed. The ordinary CLI landed through #319; persistent indexing #377 remains parked. Historical checks stay bound to their actual candidate; an old red PR head does not contradict green current main, and green current main does not validate an unpublished local candidate.
