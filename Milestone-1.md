# On-chain Singular support for cardano-keri

Last reconciled: **2026-09-13T18:26:12.392Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/1).

M1 is running and incomplete. The milestone contains 36 GitHub issues: 26 are closed and 10 remain open (#17, #18, #68, #71, #74, #77, #78, #80, #81 and #87). Epics #15 and #16 are closed; #17 and #18 are the final two M1 epics. GPT-6 Astra owns #17 and Claude Opus owns #18. Claude weekly usage is guarded at an absolute 44% ceiling; the latest monitor reading is 36% weekly and 0% for the current session, with the weekly reset due 18 September at about 09:00 London time. At 44%, Opus stops and E18 transfers to GPT-6 Astra from its current resume record. Work stops after both epics are accepted, with no further epic commissioned. Story states below describe user outcomes, not the open or closed state of every ticket mapped to them.

E17 delivery PR #90 points at exact pushed head 2321e1b and remains open. CI 34757456492, MPFS 34757456500 and Conformance 34757456498 all pass on that same commit; the downloaded 24-file receipt set is independently verified. The rendered inventory remains 42 rows / 41 owned, with 21 executed, 2 partial, 7 bound elsewhere, 11 uncovered and 1 out of scope; CS03/CS05 remain partial and CG11/CG12/CG19 remain held. The focused suite has 58 examples, generic5 remains 10/10 and the protected 196 debt is unchanged. Three manual evidence-packet campaigns failed admission before execution. The first source-derived adapter implementation tranche has also ended FAIL / INCOMPLETE-GATE-AND-BUDGET after five named calls: it named a private Aiken API path, never compiled either adapter and did not connect real compiler captures to the accepted IR, independent source oracle, custody recorder or final gate. The independent owner assessment preserved eight concrete gaps and retired the Sol process in the fixed lower-left pane. Candidate commit, candidate compilation, acquisition, positive, mutant and census counters remain zero; the real denominator is unknown. A-008 then reached both real tiny compiler surfaces but stopped honestly at 15/20 calls because the connected route was still absent: one Aiken source logical aggregate expands to two same-span typed And nodes, while the first GHC surface cannot classify instantiated polymorphic comparison expressions or safely join duplicate printed names. Its 2,983-file byte seal and ten unlaunched route controls were independently read back; 119 files are currently sealed 0444 although their manifest recorded the pre-seal 0644 mode. Root has now commissioned A-009 under the same GPT-6 Astra/high owner with 96 new calls reserved across mechanism plus valid semantic RED, connected acceptance, inherited replay and sealing, and contingency. Both genuine compiler routes, eight separate public refusals and the new Aiken/GHC correspondence controls must pass through the final accepted gate before another implementation worker can start. Trunk merge, machinery-derived tag and downloaded release replay remain. No merge or release has occurred.

E18 remains one repository conformance journey. The exact-seven guard precedes side effects and the LT dispatch is exclusive. The production checker now consumes the real full signed bytes, exports the four structural verdict fields and preserves obligations 1, 3 and 4. Its replacement compile passes at candidate b7ea916c. A corrected node-free harness then discharged all seven semantic gates: PV10 major 10 accepts, major 9 rejects, the green fixture makes all four obligations Right, and four one-change mutants each make exactly their intended obligation Left while the other three stay Right. This includes the first real falsification of obligation 2, eliminating its former self-roundtrip weakness. The derived ledger is 22/22. These gates prove checker discrimination on the reviewed fixture; they do not prove the live LT journey, live node-observed PV10 or on-chain execution. Parameter arity/order, final post-E17 tuple binding and the single candidate-bound node journey remain open; the worker stays parked. E17 must land first. E18 then rebases, rebuilds from its own bytes, completes both implementation layers and production-built Blaster validation, repairs archive scope, lands on trunk and passes tagged downloaded-artifact replay. Issue #81 stays open under E18 until the accepted Fork path is executed and mapped.

The rejected-fold candidate has a general arbitrary-list two-way correspondence proof, reachable histories for mixed, zero-net and funded-custody cases, and an orphan-custody discriminator killed by erasing its association guard. This remains candidate-internal formal evidence. It does not prove either actual implementation layer or settle the released conformance journey.

The protected source population contains 196 obligations and strict completion remains incomplete: 196 mapping rows, 196 implementation-layer rows and 83 unclassified definitions remain debt. The finite production tip controls and explicit-PV10-C bridge are preserved in local commit ec69636e. The bounded quantified attempt ended COULD-NOT-EVALUATE before any solver or Lean symbolic build because the required Z3 executable was absent; an out-of-authority Nix realization attempt was stopped and receives no evidence credit. No quantified result replaces a fuzzer row. The current release-please PR #67 is open and green against current main, but each E17 and E18 vertical increment must first land on main, pass trunk CI, produce its machinery-derived tagged pipeline release and pass downloaded-artifact replay. The E17 working tree has corrected the release-workflow coverage comment from 192 to 196 without activating the job; strict coverage remains disabled and must be activated only after the required 196-row completion debt is actually discharged.

SPO selection is an accepted operating assumption, with existing batch earnings as the incentive. Expanded starvation assessment is outside M1 acceptance. Correct processing, promised payments, refunds and recovery remain required.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title On-chain Singular support for cardano-keri - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Consumer integration stories
    consumer-contract Agree the consumer boundary [in-progress] :active, consumer-contract, 2025-01-05, 1d
    registry-bootstrap Initialize one canonical registry [in-progress] :active, registry-bootstrap, 2025-01-05, 1d
    consumer-conformance Use Singular from cardano-keri [in-progress] :active, consumer-conformance, 2025-01-12, 1d
    joiner-onboarding Run the project as a new joiner [blocked] :crit, joiner-onboarding, 2025-01-13, 1d
    reject-empty-processing Reject an empty processing attempt [review] :reject-empty-processing, 2025-01-06, 1d
    process-despite-hostile-spo Earn from processing batches [standing] :milestone, process-despite-hostile-spo, 2025-01-06, 0d
    section First release simulation stories
    sim-claim Play a naming claim in the docs [delivered] :done, sim-claim, 2025-01-01, 1d
    sim-maintenance Play address maintenance and pending withdrawal [delivered] :done, sim-maintenance, 2025-01-02, 1d
    sim-recovery Play recovery with the next key [delivered] :done, sim-recovery, 2025-01-03, 1d
    sim-retirement Play permanent naming retirement [delivered] :done, sim-retirement, 2025-01-04, 1d
    m1-simulation-release Obtain the verified simulator and contract release [delivered] :done, m1-simulation-release, 2025-01-06, 1d
    section On-chain naming application stories
    claim-name Claim an absent name [review] :claim-name, 2025-01-07, 1d
    withdraw-insert Withdraw an unfulfilled claim [review] :withdraw-insert, 2025-01-07, 1d
    maintain-address Set replace or clear a payment destination [review] :maintain-address, 2025-01-08, 1d
    recover-control Recover after losing the everyday key [review] :recover-control, 2025-01-09, 1d
    retire-name Retire personally or with a fixed quorum [review] :retire-name, 2025-01-10, 1d
    permanent-over Distinguish pending retirement from permanent Over [review] :permanent-over, 2025-01-11, 1d
    permissionless-fold-repair Fold valid requests and restrict pending retraction [landed] :done, permissionless-fold-repair, 2025-01-02, 1d
    section Assurance and reproducibility stories
    generic-proof Coordinate foundational proof work [delivered] :done, generic-proof, 2025-01-01, 1d
    reproducible-onchain Reproduce and independently accept the on-chain artifact [in-progress] :active, reproducible-onchain, 2025-01-13, 1d
    scope-custody Maintain honest acceptance boundaries [standing] :milestone, scope-custody, 2025-01-01, 0d
    mpfs-source-baseline Obtain the copied source baseline [landed] :done, mpfs-source-baseline, 2025-01-01, 1d
    lean-acceptance Match every Lean theorem to executable acceptance [review] :lean-acceptance, 2025-01-02, 1d
    compiled-invariants Validate the released Aiken programs against Lean invariants [in-progress] :active, compiled-invariants, 2025-01-02, 1d
    section Delivery scope
    offchain-decision Bound transaction and devnet support [standing] :milestone, offchain-decision, 2025-01-01, 0d
    section Deferred work outside this milestone
    scalus-feasibility Deferred Scalus experiment outside this milestone [blocked] :crit, scalus-feasibility, 2025-01-01, 1d
    possible-factoring Reuse common MPFS code in a possible later milestone [standing] :milestone, possible-factoring, 2025-01-01, 0d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Consumer integration stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [consumer-contract Agree the consumer boundary](#consumer-contract) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71) | in-progress | Epic #18 owner (Claude Opus), coordinated with epic #17 |
| [registry-bootstrap Initialize one canonical registry](#registry-bootstrap) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#24](https://github.com/lambdasistemi/singular/issues/24), [#69](https://github.com/lambdasistemi/singular/issues/69), [#80 registry conformance slice](https://github.com/lambdasistemi/singular/issues/80) | in-progress | Epic #18 owner (Claude Opus); Epic #17 owns implementation delivery |
| [consumer-conformance Use Singular from cardano-keri](#consumer-conformance) | outcome | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#18](https://github.com/lambdasistemi/singular/issues/18), [#63](https://github.com/lambdasistemi/singular/issues/63), [#68](https://github.com/lambdasistemi/singular/issues/68), [#69](https://github.com/lambdasistemi/singular/issues/69), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#81](https://github.com/lambdasistemi/singular/issues/81), [#80](https://github.com/lambdasistemi/singular/issues/80) | in-progress | Epic #18 owner (Claude Opus) |
| [joiner-onboarding Run the project as a new joiner](#joiner-onboarding) | enabler | Ticketed — [#78](https://github.com/lambdasistemi/singular/issues/78) | blocked | Epic #18 owner (Claude Opus) |
| [reject-empty-processing Reject an empty processing attempt](#reject-empty-processing) | outcome | Ticketed — [#17 on-chain implementation](https://github.com/lambdasistemi/singular/issues/17), [#18 consumer conformance](https://github.com/lambdasistemi/singular/issues/18) | review | Epic #17 owner (GPT-6 Astra), with epic #18 owner (Claude Opus) verifying conformance |
| [process-despite-hostile-spo Earn from processing batches](#process-despite-hostile-spo) | outcome | Standing obligation | standing | Milestone owner; existing batching and payment requirements in epics #17 and #18 |

### consumer-contract

**As a cardano-keri maintainer, I want an exact Singular on-chain interface and required transaction shapes, so that consumer readiness has an executable shared contract.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — in-progress:** The interface pins the consumer program for every nonempty batch. E17's focused suite has 58 examples, CA01-CA05 and the armed CA04 control pass, and generic5 completes 10/10 with exactly CG11, CG12 and CG19 held. E18 accepted all four partial-receipt constraints, the rejected-owner floor pair and the CA04 provenance field. PR #90 head 2321e1b has CI, MPFS and Conformance all green on the same head; the downloaded 24-file receipt set is independently verified. Three manual census-packet attempts failed admission before execution. The first Sol typed-adapter tranche then failed after five calls: neither adapter compiled, the Aiken API identity was wrong, and the compiler captures were disconnected from the accepted IR, independent oracle, custody receipts and final gate. No candidate commit or real acquisition exists. A-008 reached both real tiny compiler surfaces but stopped at 15/20 calls without a total normalizer, independent oracle or connected final gate. It exposed Aiken source-to-typed aggregate expansion and GHC instantiated-type/name-identity limits. Root independently accepted the sealed blocker as non-completion and commissioned A-009 under the same GPT-6 Astra/high owner with 96 phase-reserved calls for a valid semantic RED, both genuine routes, eight separate refusals, inherited replay and exact sealing. The real denominator and census remain unknown and unexecuted.

**Acceptance:** Bind script/policy identities, datum and redeemer encodings, inputs/outputs, executing witnesses, generic operations actually required by cardano-keri, and rejection cases to a coordinated versioned consumer contract. Missing details remain named decisions. Epic release obligation: a versioned, installable executable contract/model scenario package with the agreed consumer interface, canonical construction and encoding specifications, positive/negative scenarios, proof and gate evidence and replay instructions. An integrator obtains this release, runs its contract/scenario entry point and observes accepted transaction shapes and rejected substitutions against the frozen interface. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [sim-retirement: Play permanent naming retirement](#sim-retirement)

**Next:** Accept A-009 only after both genuine compiler routes, all separate refusal controls, inherited replay and the final public gate pass; then staff one connected implementation, admit its exact acquisition schedule, execute the complete census, resolve every viable survivor, land E17 on trunk and replay its machinery-derived tag.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### registry-bootstrap

**As an application operator, I want one canonical registry for my application, so that uniqueness has a concrete ledger boundary.**

**Tracking:** Ticketed. Preserves the full canonical-registry outcome across the original delivery tickets and the ongoing #80 conformance slice. Closed component tickets do not establish authentic registry association. [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#24](https://github.com/lambdasistemi/singular/issues/24), [#69](https://github.com/lambdasistemi/singular/issues/69), [#80 registry conformance slice](https://github.com/lambdasistemi/singular/issues/80).

**Now — in-progress:** A name must be tied to its authentic registry. E18 has placed the exact-seven guard before side effects and made LT dispatch exclusive. The revised production checker accepts supplied full signed bytes and exposes all four verdict fields. At candidate b7ea916c, all seven node-free semantic gates pass: PV10/PV9 discriminate, the green fixture is all-Right, and four one-change mutants each yield exactly one intended Left. The ledger is 22/22. Final released-candidate registry acceptance or refusal still requires the post-E17 tuple binding and live journey.

**Acceptance:** Executable evidence establishes canonical bootstrap and one initialization, not merely deterministic policy identity; script bindings, authentic root and representative NFT custody are specified and later implemented.

**Dependencies:** [sim-retirement: Play permanent naming retirement](#sim-retirement)

**Next:** Let E17 land first; then rebase E18, bind the final seven-validator tuple, observe PV10 from the running node and execute the single candidate-bound lifecycle command before trunk and tagged replay.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0)

### consumer-conformance

**As a cardano-keri maintainer, I want implemented on-chain policies and contracts matching the agreed consumer boundary, so that my application can rely on Singular.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#18](https://github.com/lambdasistemi/singular/issues/18), [#63](https://github.com/lambdasistemi/singular/issues/63), [#68](https://github.com/lambdasistemi/singular/issues/68), [#69](https://github.com/lambdasistemi/singular/issues/69), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#81](https://github.com/lambdasistemi/singular/issues/81), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — in-progress:** The producer permits the agreed checkpoint funding and rejected-owner refunds. E17 has 58 focused receipt examples, a real Hook route, generic5 10/10 and an E18-accepted CA04 provenance field. PR #90 head 2321e1b has CI, MPFS and Conformance all green on the same head with the downloaded receipt manifest independently verified. Three manual census-packet attempts failed independent admission. The first source-derived Sol adapter tranche also failed before compilation: its Aiken API label was false and its real compiler outputs did not feed the accepted IR, independent source oracle, owner custody or final gate. Candidate, acquisition and census counters remain zero. A-008 reached real Aiken and GHC captures but stopped before total normalization, an independent oracle or the connected final gate. A-009 now gives the same Astra/high owner a realistic phase budget to prove a valid semantic RED, both genuine public routes, eight individual corruptions, the empirical correspondence cases and inherited regressions before any implementation worker returns. E18's seven node-free semantic gates remain 22/22; final tuple binding, live node execution, checkpoint-removal receipts, dormant revival and conviction remain required.

**Acceptance:** Reproducible compiled on-chain evidence exercises the exact agreed consumer transaction shapes and attributable negative controls; an independent review confirms compatibility. A naming demo or model simulation alone is insufficient.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [registry-bootstrap: Initialize one canonical registry](#registry-bootstrap); [permanent-over: Distinguish pending retirement from permanent Over](#permanent-over)

**Next:** Independently accept the complete A-009 public compiler-to-final-gate route, then implement and run its owner-approved census, land and replay E17 from trunk, rebase E18, execute its candidate-bound journey, land it on trunk and replay the tagged download.

**Evidence:** [Merged PR #64](https://github.com/lambdasistemi/singular/pull/64), [Merged PR #72](https://github.com/lambdasistemi/singular/pull/72), [Merged PR #75](https://github.com/lambdasistemi/singular/pull/75), [Merged Fork investigation instruments; absence repair remains open](https://github.com/lambdasistemi/singular/pull/82), [Merged PR88: bounded consumer execution/reporting; full conformance still open](https://github.com/lambdasistemi/singular/pull/88), [Merged PR89: corrected correspondence dispositions](https://github.com/lambdasistemi/singular/pull/89), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### joiner-onboarding

**As a new project contributor, I want to obtain the release and follow a working node and wallet runbook, so that joining requires reproducible commands and functioning journeys.**

**Tracking:** Ticketed. Required M1 outcome; remains open until the stated acceptance evidence exists. [#78](https://github.com/lambdasistemi/singular/issues/78).

**Now — blocked:** Blocker: connected lifecycle and consumer acceptance remain unfinished. External-node mode and onboarding are planned; no preprod deployment is claimed.

**Acceptance:** A joiner obtains the exact artifact and follows documented transaction, wallet and node instructions through the real required journey; any public-network use follows explicit operational scope.

**Dependencies:** [consumer-conformance: Use Singular from cardano-keri](#consumer-conformance); [lean-acceptance: Match every Lean theorem to executable acceptance](#lean-acceptance)

**Next:** Prepare and verify the runbook after the conformance and lifecycle prerequisites.

**Evidence:** No completion evidence claimed.

### reject-empty-processing

**As an application user, I want empty processing attempts rejected, so that success requires processing at least one request.**

**Tracking:** Ticketed. Approved by the stakeholder on 2026-09-12; tracked through the existing epics and CG11. [#17 on-chain implementation](https://github.com/lambdasistemi/singular/issues/17), [#18 consumer conformance](https://github.com/lambdasistemi/singular/issues/18).

**Now — review:** The current producer candidate rejects zero consumed requests and leftover declared actions. The formal candidate now provides a general two-way correspondence proof plus reachable mixed, zero-net and funded-custody histories, rather than relying on the earlier hand-seeded fixtures. The exact empty refusal and legitimate nonempty cases remain under review because agreement with both actual implementation layers and final compiled behavior is still open.

**Acceptance:** Given a valid registry, when a fold processes no requests, it is refused and the registry remains unchanged. Valid nonempty processing still works, including a legitimate zero token net. Verify the revised Lean statement, both implementation layers, and compiled behavior with discriminating controls.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract)

**Next:** Verify empty and unmatched-action refusals alongside legitimate all-rejected, mixed and zero-net cases at both actual implementation layers and on the final production-built programs, preserving the formal candidate's general proof and reachable histories.

**Evidence:** No completion evidence claimed.

### process-despite-hostile-spo

**As an SPO, I want earn from processing useful batches, so that processing requests has an economic incentive.**

**Tracking:** Standing obligation. Stakeholder accepted the SPO selection assumption. Expanded starvation and takeover verification is outside M1 acceptance.

**Now — standing:** SPOs retain selection and inclusion power. The stakeholder accepts reliance on existing batch earnings as an incentive; fairness and eventual inclusion are not claimed. The expanded starvation assessment is no longer required for M1. Existing timing, payment, refund and recovery correctness still apply.

**Acceptance:** Preserve the existing batch payment requirements and the accepted selection assumption. Expanded starvation assessment and universal profitability are not M1 acceptance criteria.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract)

**Next:** Focus delivery on correct processing, authentic registry association and promised payments; preserve any diagnostic evidence without expanding the starvation campaign.

**Evidence:** No completion evidence claimed.

## First release simulation stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [sim-claim Play a naming claim in the docs](#sim-claim) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#20](https://github.com/lambdasistemi/singular/issues/20), [PR #27](https://github.com/lambdasistemi/singular/pull/27) | delivered | Epic #15 owner; accepted by milestone owner |
| [sim-maintenance Play address maintenance and pending withdrawal](#sim-maintenance) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#21](https://github.com/lambdasistemi/singular/issues/21) | delivered | Epic #15 owner; accepted by milestone owner |
| [sim-recovery Play recovery with the next key](#sim-recovery) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#22](https://github.com/lambdasistemi/singular/issues/22) | delivered | Epic #15 owner; accepted by milestone owner |
| [sim-retirement Play permanent naming retirement](#sim-retirement) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#23](https://github.com/lambdasistemi/singular/issues/23) | delivered | Epic #15 owner; accepted by milestone owner |
| [m1-simulation-release Obtain the verified simulator and contract release](#m1-simulation-release) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#25](https://github.com/lambdasistemi/singular/issues/25) | delivered | Epic #15 owner; accepted by milestone owner |

### sim-claim

**As a Singular developer or reviewer, I want to submit and fold a naming claim, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#20](https://github.com/lambdasistemi/singular/issues/20), [PR #27](https://github.com/lambdasistemi/singular/pull/27).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Show pending versus registered state, claim uniqueness at fold and duplicate refusal. Enforce naming Delete/reuse refusal in transitions. Distinguish the generic simulator. Publish a candidate-bound docs preview.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

### sim-maintenance

**As a Singular developer or reviewer, I want to change a payment destination and withdraw an unfulfilled claim, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#21](https://github.com/lambdasistemi/singular/issues/21).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Set, replace and clear the optional destination without changing control or registry membership. Model exact authorized withdrawal and settled refund rules; reject unauthorized actions.

**Dependencies:** [sim-claim: Play a naming claim in the docs](#sim-claim)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

### sim-recovery

**As a Singular developer or reviewer, I want to recover control using the precommitted next address, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#22](https://github.com/lambdasistemi/singular/issues/22).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Require the revealed committed next address and its payment key, preserve the NFT and install a fresh commitment. Reject wrong keys and replay.

**Dependencies:** [sim-maintenance: Play address maintenance and pending withdrawal](#sim-maintenance)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

### sim-retirement

**As a Singular developer or reviewer, I want to retire with the current controller or fixed quorum, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#23](https://github.com/lambdasistemi/singular/issues/23).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Show irreversible pending retirement and completed Over. Reject withdrawal, insufficient quorum, quorum redirection and name reuse.

**Dependencies:** [sim-recovery: Play recovery with the next key](#sim-recovery)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

### m1-simulation-release

**As a Singular developer or reviewer, I want one retrievable first release containing playable naming and consumer scenarios with frozen model/contracts, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#25](https://github.com/lambdasistemi/singular/issues/25).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Publish the actual naming-specific simulator in docs, with frozen model/contracts, gate evidence, replay instructions, identities and resolved operator play findings. A browser model is not ledger implementation acceptance.

**Dependencies:** [sim-retirement: Play permanent naming retirement](#sim-retirement); [consumer-contract: Agree the consumer boundary](#consumer-contract); [registry-bootstrap: Initialize one canonical registry](#registry-bootstrap); [generic-proof: Coordinate foundational proof work](#generic-proof)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

## On-chain naming application stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [claim-name Claim an absent name](#claim-name) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | review | Epic #17 owner (GPT-6 Astra) |
| [withdraw-insert Withdraw an unfulfilled claim](#withdraw-insert) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79) | review | Epic #17 owner (GPT-6 Astra) |
| [maintain-address Set replace or clear a payment destination](#maintain-address) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | review | Epic #17 owner (GPT-6 Astra) |
| [recover-control Recover after losing the everyday key](#recover-control) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | review | Epic #17 owner (GPT-6 Astra) |
| [retire-name Retire personally or with a fixed quorum](#retire-name) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | review | Epic #17 owner (GPT-6 Astra) |
| [permanent-over Distinguish pending retirement from permanent Over](#permanent-over) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71) | review | Epic #17 owner (GPT-6 Astra) with epic #18 consumer checks |
| [permissionless-fold-repair Fold valid requests and restrict pending retraction](#permissionless-fold-repair) | enabler | Ticketed — [#79](https://github.com/lambdasistemi/singular/issues/79) | landed | Epic #17 owner (GPT-6 Astra) |

### claim-name

**As a naming test user, I want to claim alice when Insert folds and the name is absent, so that the registry grants one unique representative.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — review:** Candidate bbd81f2 exercises one authentic name and representative from claim through recovery, retirement, completion and permanent Over in local and fresh-extraction replay. PR #90 now points at 2321e1b. Its Build Gate is green; CI, MPFS and Conformance all pass on the same head; the downloaded receipt manifest and repaired inventory assertion are independently verified. The six-field compatibility evidence and E18 schema review are accepted; the CA04 provenance field is complete; the complete final-candidate census remains before trunk, tag and downloaded-artifact replay.

**Acceptance:** Certified permitted construction, exact initial application checkpoint and representative NFT output, permissionless fold and duplicate rejection are exercised on-chain. Certification attests neither identity nor spelling entitlement nor payment destination ownership. Approval reserves no name. Epic release obligation: a versioned on-chain script/policy and contract bundle with test-only transaction construction and replay support for certified claim, permissionless fold, authenticated application state, authorized unfulfilled Insert withdrawal and optional address set/replace/clear. An integrator obtains this release and runs the bounded claim/maintenance journey: claim an absent name, reject a duplicate, observe the exact NFT/checkpoint, maintain its optional destination and exercise the settled withdrawal/refund behavior. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [registry-bootstrap: Initialize one canonical registry](#registry-bootstrap); [m1-simulation-release: Obtain the verified simulator and contract release](#m1-simulation-release); [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Complete the final mint/fold and retirement/completion mutation census with every viable survivor resolved, then pass trunk, tag and downloaded replay.

**Evidence:** [E17 connected-journey candidate bbd81f2](https://github.com/lambdasistemi/singular/commit/bbd81f2f86c07a9963e9a6aa35c1a8457d7ba38e), [E17 delivery PR #90](https://github.com/lambdasistemi/singular/pull/90), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### withdraw-insert

**As a naming test user, I want an authorized withdrawal of an unfulfilled Insert, so that the settled refund contract is enforced.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — review:** The cancellation design and model are released, and the #79 validator repair is landed: only an unfulfilled Insert can retract while Update and Delete remain non-withdrawable. Candidate ledger evidence covers the authorized withdrawal/refund route and retirement-withdrawal refusal. Final combined-artifact review remains open.

**Acceptance:** Settle refund recipients, values and fees before implementation; observe authorized withdrawal and rejection of unauthorized withdrawal. Completion-only retirement requests remain non-withdrawable.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [m1-simulation-release: Obtain the verified simulator and contract release](#m1-simulation-release)

**Next:** Preserve the accepted Insert withdrawal, Update/Delete refusal and refund evidence through the final E17 artifact and its connected lifecycle review.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0)

### maintain-address

**As a current controller, I want zero or one payment destination in the application checkpoint, so that payment association stays separate from control.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — review:** The E17 candidate confirms maintenance using the recovered controller and refusal of the old controller. PR #90 remains in review at head 2321e1b with a green Build Gate. CI, MPFS and Conformance all pass on the same head; the downloaded receipt manifest and repaired inventory assertion are independently verified. The current six-field compatibility evidence and E18 schema review are accepted; the CA04 provenance field is complete; the complete final-candidate census remains before trunk, tag and downloaded-artifact replay.

**Acceptance:** Set, replace and clear require current-controller authorization; NFT and recovery fields are preserved; registry is not mutated. A test harness authenticates checkpoint/NFT/registry bindings. No resolver service or wallet product is promised.

**Dependencies:** [claim-name: Claim an absent name](#claim-name)

**Next:** Preserve the recovered-key maintenance and old-key refusal through the PR #90 compatibility repair, final census, trunk, tag and downloaded-artifact replay.

**Evidence:** [E17 connected-journey candidate bbd81f2](https://github.com/lambdasistemi/singular/commit/bbd81f2f86c07a9963e9a6aa35c1a8457d7ba38e), [E17 delivery PR #90](https://github.com/lambdasistemi/singular/pull/90), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### recover-control

**As a naming test user, I want to reveal the next committed control address and authorize with its payment key, so that I rotate control without the old controller signature.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — review:** Candidate bbd81f2 connects a real claim to recovery, observes the exact successor and retires that same successor before Over; the fixed-quorum and refusal controls remain green locally and from a fresh archive extraction. PR #90 now points at 2321e1b with a green Build Gate; CI, MPFS and Conformance all pass on the same head; the downloaded receipt manifest and repaired inventory assertion are independently verified. The six-field compatibility evidence and E18 review are accepted; the CA04 provenance field is complete; final-candidate census still precedes release.

**Acceptance:** Settle hash and canonical encoding; reveal committed key-controlled address, verify its payment-key authorization, preserve representative NFT and install a fresh next commitment. Wrong key, replay and unauthorized changes fail. Public master xpub plus index is not adopted.

**Dependencies:** [maintain-address: Set replace or clear a payment destination](#maintain-address)

**Next:** Make the actual recovery CI runner exercise both blueprints, complete the final census, then replay the connected recovery evidence from the tagged download.

**Evidence:** [Merged PR #65](https://github.com/lambdasistemi/singular/pull/65), [E17 connected-journey candidate bbd81f2](https://github.com/lambdasistemi/singular/commit/bbd81f2f86c07a9963e9a6aa35c1a8457d7ba38e), [E17 delivery PR #90](https://github.com/lambdasistemi/singular/pull/90), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### retire-name

**As a current controller or fixed retirement quorum, I want permanent retirement authorized by either route, so that a name can cease permanently without takeover power.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — review:** Candidate bbd81f2 carries one recovered name through retirement custody, completion and permanent Over, with controller/quorum routes, public reader and foreign-policy refusal exercised locally and from a fresh archive extraction. PR #90 now points at 2321e1b with a green Build Gate; CI, MPFS and Conformance all pass on the same head; the downloaded receipt manifest and repaired inventory assertion are independently verified. The six-field compatibility evidence and E18 review are accepted; the CA04 provenance field is complete; a fresh finite census over the final custody/completion path remains before release.

**Acceptance:** Current controller OR fixed-at-registration threshold of public keys authorizes irrevocable representative custody in a completion-only Singular request. Subsequent permissionless fold burns the NFT and marks Over. Insufficient quorum and quorum-only redirection fail. No receiving-script execution is presumed when creating an output. Epic release obligation: a versioned extension of the claim/maintenance on-chain bundle and test-only fixtures covering precommitted control rotation, current-controller OR fixed-quorum permanent retirement, pending custody and completed Over. An integrator starts with a claimed name from the previous release, recovers after losing the everyday key, retires through either authorized route, and observes the permanent refusal of resolution/re-registration after Over. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [recover-control: Recover after losing the everyday key](#recover-control)

**Next:** Repair the real PR #90 retirement and six-field conformance contracts, execute the final-candidate census with no viable survivor, then merge, tag and replay the download.

**Evidence:** [Merged PR #73](https://github.com/lambdasistemi/singular/pull/73), [E17 connected-journey candidate bbd81f2](https://github.com/lambdasistemi/singular/commit/bbd81f2f86c07a9963e9a6aa35c1a8457d7ba38e), [E17 delivery PR #90](https://github.com/lambdasistemi/singular/pull/90), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### permanent-over

**As a naming test observer, I want authenticated absent active pending and Over states, so that retired names never resolve or become registrable again.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — review:** Candidate bbd81f2 reaches Over on the same claimed and recovered name, burns the authentic representative, refuses resolution and reuse, and permits a fresh name in local and fresh-extraction replay. PR #90 now points at 2321e1b with a green Build Gate; CI, MPFS and Conformance all pass on the same head; the downloaded receipt manifest and repaired inventory assertion are independently verified. The six-field compatibility evidence and E18 schema review are accepted. The CA04 provenance field is complete; a fresh final-candidate census remains before merge, tag and downloaded replay.

**Acceptance:** Executable on-chain scenarios reject retirement withdrawal, release, reuse, replay and forbidden redirection; distinguish pending custody from completed Over. Naming excludes Delete without removing generic consumer-required behavior. The protocol verifies authorization, not death or inactivity, and cannot stop payment to a separately saved raw address.

**Dependencies:** [retire-name: Retire personally or with a fixed quorum](#retire-name)

**Next:** Clear the PR #90 compatibility failures and final-candidate census, then publish and replay E17 before E18 consumes the completed-Over outcome.

**Evidence:** [E17 connected-journey candidate bbd81f2](https://github.com/lambdasistemi/singular/commit/bbd81f2f86c07a9963e9a6aa35c1a8457d7ba38e), [E17 delivery PR #90](https://github.com/lambdasistemi/singular/pull/90), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### permissionless-fold-repair

**As a registry participant, I want to fold valid requests without any registry-owner authorization and retract only eligible pending Inserts, so that the implementation honors the five Lean fold conditions.**

**Tracking:** Ticketed. #79 closed after the bounded Modify/retraction repair; residual registry ownership is separately outstanding under active epics #17 and #18. [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — landed:** Landed in PR #85; #79 is closed. The bounded acceptance checks and CI passed, and three mutations of the repaired behavior were rejected. Valid processing no longer needs the registry owner, and only Insert requests can retract. A later real-node control also passed. This landing does not establish that every registry path is ownerless; remaining authority and final integration checks stay required.

**Acceptance:** Valid owner-unsigned Modify succeeds; all other modeled conditions remain enforced; Insert retraction succeeds and Update/Delete retraction refuses; provenance and compiled identities match.

**Dependencies:** [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Preserve the accepted fold/retraction checks while removing residual registry-owner authority and updating affected interfaces. Complete connected naming and consumer conformance against the repaired schema.

**Evidence:** [Merged PR #85, validator repair](https://github.com/lambdasistemi/singular/pull/85)

## Assurance and reproducibility stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [generic-proof Coordinate foundational proof work](#generic-proof) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#10 existing operator-owned foundation](https://github.com/lambdasistemi/singular/issues/10), [#24](https://github.com/lambdasistemi/singular/issues/24) | delivered | paolino, existing operator-owned issue10 |
| [reproducible-onchain Reproduce and independently accept the on-chain artifact](#reproducible-onchain) | outcome | Ticketed — [#18](https://github.com/lambdasistemi/singular/issues/18), [#17](https://github.com/lambdasistemi/singular/issues/17), [#68](https://github.com/lambdasistemi/singular/issues/68), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#78](https://github.com/lambdasistemi/singular/issues/78), [#80](https://github.com/lambdasistemi/singular/issues/80), [#81](https://github.com/lambdasistemi/singular/issues/81), [#87](https://github.com/lambdasistemi/singular/issues/87) | in-progress | Epic #18 owner (Claude Opus) with epic #17 artifact producer |
| [scope-custody Maintain honest acceptance boundaries](#scope-custody) | operation | Standing obligation | standing | Singular milestone owner |
| [mpfs-source-baseline Obtain the copied source baseline](#mpfs-source-baseline) | enabler | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31), [#34](https://github.com/lambdasistemi/singular/issues/34), [#37](https://github.com/lambdasistemi/singular/issues/37), [#39](https://github.com/lambdasistemi/singular/issues/39), [#41](https://github.com/lambdasistemi/singular/issues/41), [#43](https://github.com/lambdasistemi/singular/issues/43), [#79](https://github.com/lambdasistemi/singular/issues/79) | landed | Epic #16 retired; epic #17 owns local conformance repairs |
| [lean-acceptance Match every Lean theorem to executable acceptance](#lean-acceptance) | enabler | Ticketed — [#80](https://github.com/lambdasistemi/singular/issues/80), [#87](https://github.com/lambdasistemi/singular/issues/87) | review | Epic #18 owner (Claude Opus) |
| [compiled-invariants Validate the released Aiken programs against Lean invariants](#compiled-invariants) | enabler | Ticketed — [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18) | in-progress | Epic #18 owner (Claude Opus); epic #17 supplies repaired artifacts; milestone owner reviews gates |

### generic-proof

**As the operator owning existing Lean work, I want existing generic proofs to retain their scope and owner, so that new naming and consumer proof obligations stay distinct.**

**Tracking:** Ticketed. Existing operator-owned #10 remains separate; #24 coordinates concrete scope without taking it over. [#15](https://github.com/lambdasistemi/singular/issues/15), [#10 existing operator-owned foundation](https://github.com/lambdasistemi/singular/issues/10), [#24](https://github.com/lambdasistemi/singular/issues/24).

**Now — delivered:** The preserved generic foundation has 41 exact proved identities in the published pinned replay, separate from the 17 naming, 43 lifecycle and 8 wire identities.

**Acceptance:** Refresh issue10 metadata and coordinate new model/theorem scope explicitly; issue closure and merged statements do not establish accepted proof. No duplicate proof lane is commissioned.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve these existing proofs without reopening operator-owned #10.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0)

### reproducible-onchain

**As an on-chain integrator, I want installable scripts policies contract material and test fixtures, so that I can reproduce the consumer and naming checks.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. The new packaging repair is unticketed within epic17 acceptance; epic17 owns the two assembly/checking files temporarily and integrates the fix. [#18](https://github.com/lambdasistemi/singular/issues/18), [#17](https://github.com/lambdasistemi/singular/issues/17), [#68](https://github.com/lambdasistemi/singular/issues/68), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#78](https://github.com/lambdasistemi/singular/issues/78), [#80](https://github.com/lambdasistemi/singular/issues/80), [#81](https://github.com/lambdasistemi/singular/issues/81), [#87](https://github.com/lambdasistemi/singular/issues/87).

**Now — in-progress:** The protected source-population ceremony binds all 196 identities with strict debt unchanged. E17 has 58 focused examples, CA01-CA05 with an armed control, explicit partial serialization evidence and generic5 10/10 with exactly three held decisions. PR #90 head 2321e1b has CI, MPFS and Conformance all green on the same head with the downloaded receipt manifest independently verified. Three manual census packets failed admission. The first Sol source-derived adapter tranche ended FAIL / INCOMPLETE-GATE-AND-BUDGET with no compiled adapter or commit; independent review found a false Aiken API identity and seven further breaks between raw compiler capture, exact IR, separate source oracle, owner receipts and the final gate. Real acquisition and census remain zero and the denominator remains unknown. A-008 proved both tiny compiler captures but stopped with the connected contract absent after 15/20 calls; its sealed evidence exposed Aiken aggregate expansion, GHC instantiated-expression/type identity limits and a freeze-mode metadata mismatch. A-009 now reserves 96 calls for mechanism plus semantic RED, connected acceptance, inherited replay and exact sealing; no implementation worker starts before both genuine routes, eight separate public refusals and the empirical correspondence controls reach the accepted final gate. E18's revised checker compiles and its seven node-free semantic gates remain 22/22. No final node run has occurred. Current v0.3.0 contains neither final vertical result and omits conformance entirely.

**Acceptance:** Publish reproducible on-chain artifacts through an explicit usable CI/release path; bind exact candidate, commands and measured resource limits; independent outcome review covers consumer compatibility and naming negative cases. Test-only transaction fixtures are verification support. Browser/model simulation is illustrative only. No release or implementation is claimed by setup. Epic release obligation: the consolidated, installable on-chain release with exact cardano-keri consumer-contract bindings, reproducible conformance fixtures, the bounded naming journey, measured limits and independent outcome-review evidence. A cardano-keri integrator obtains the release and reproduces the exact agreed consumer transaction shapes and rejection cases, plus the complete bounded naming contract demonstration, from its published commands and artifacts. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration. M1 acceptance and integrated release additionally require #87 compiled Aiken invariant validation with no unresolved required debt.

**Dependencies:** [consumer-conformance: Use Singular from cardano-keri](#consumer-conformance); [permanent-over: Distinguish pending retirement from permanent Over](#permanent-over); [generic-proof: Coordinate foundational proof work](#generic-proof); [compiled-invariants: Validate the released Aiken programs against Lean invariants](#compiled-invariants)

**Next:** Complete and independently admit A-009 through both compiler-backed genuine routes, all separate refusals, empirical correspondence controls, inherited replay and exact sealing; then implement the same public capture-to-gate path, run the exact census, resolve every viable E17 survivor, release E17 from main and replay the download, and afterward finish E18 through its own trunk/tag/download release.

**Evidence:** [Published bootstrap v0.3.0](https://github.com/lambdasistemi/singular/releases/tag/v0.3.0), [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83), [Open release-please PR #67 against current main](https://github.com/lambdasistemi/singular/pull/67), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498)

### scope-custody

**As an integrator reviewing progress, I want published stories and evidence to remain reconciled, so that a planning status cannot be mistaken for delivery.**

**Tracking:** Standing obligation. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey.

**Now — standing:** GPT-6 Astra owns epic #17 in the same top pane after an in-place context reseat and Claude Opus owns epic #18. Both remain incomplete and are organized around released user journeys. E17's top owner pane supervises the claim-to-Over journey through trunk and release; E18's top owner pane supervises tuple-bound conformance through release. The 44% Claude weekly ceiling transfers E18 to Astra without discarding its resume record. The wiki separates delivered simulator outcomes, off-trunk candidates, finite checks, blocked proof attempts and released results. All ten open M1 issues are mapped to user stories. Work stops after both epics are accepted; no later epic starts.

**Acceptance:** Map every open milestone issue or explain its exclusion; preserve scope rulings and operator-owned work; independently assess the product outcome before closing the milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the user-story wiki and recovery record reconciled during milestone sweeps, recording verified progress and remaining acceptance. Stop after the two remaining epics are accepted.

**Evidence:** [Merged PR #76](https://github.com/lambdasistemi/singular/pull/76), [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83)

### mpfs-source-baseline

**As a Singular developer or reviewer, I want the existing MPFS validators and Haskell transaction/devnet support in two directories, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31), [#34](https://github.com/lambdasistemi/singular/issues/34), [#37](https://github.com/lambdasistemi/singular/issues/37), [#39](https://github.com/lambdasistemi/singular/issues/39), [#41](https://github.com/lambdasistemi/singular/issues/41), [#43](https://github.com/lambdasistemi/singular/issues/43), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — landed:** Copied sources, locks and recorded adaptations shipped in v0.3.0. The copy remains the provenance baseline; explicit local patches repair semantic mismatches without changing Lean or refreshing dependencies.

**Acceptance:** Copy one frozen committed source revision from cardano-mpfs-onchain, preserving licenses, existing locks and file provenance. Exclude the separate service and indexer. No compilation, test execution, factoring, path repair or dependency updates. Record inherited relative paths for later adaptation.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve baseline-plus-patch reconstruction and generated script identity through #79.

**Evidence:** [Published bootstrap v0.3.0](https://github.com/lambdasistemi/singular/releases/tag/v0.3.0)

### lean-acceptance

**As a human reviewer, I want to read the same domain claims in Lean and Given/When/Then acceptance, so that implementation cannot silently substitute a different design.**

**Tracking:** Ticketed. Required M1 outcome; remains open until the stated acceptance evidence exists. [#80](https://github.com/lambdasistemi/singular/issues/80), [#87](https://github.com/lambdasistemi/singular/issues/87).

**Now — review:** A candidate now proves an arbitrary-list two-way FullCorr relation for processed and rejected batches with explicit timing, funding, refund, custody and post-state hypotheses. Reachable histories from the accepted initial state cover mixed, zero-net and funded-custody cases. A separate orphan-custody negative has every other premise, and erasing only its association guard makes it accept. GPT Sol independently reviewed the focused proofs and controls and preserved the 15 formal paths in local commit b40d6f8; the result remains candidate-internal and unadopted. It does not yet prove either actual implementation layer. The protected #80 ceremony has now adopted E17's exact 196-row source population with the old 192-row file preserved, the exact identity delta reviewed and every coverage control green. Strict completion correctly remains incomplete.

**Acceptance:** Every project declaration accounted; exact clauses and vocabulary mapped; two distinct executable implementation layers per invariant; effective controls and fresh non-vacuous evidence; strict completion debt zero. Mandatory #87 compiled-invariant validation is an additional debt category and M1 blocker.

**Dependencies:** [generic-proof: Coordinate foundational proof work](#generic-proof)

**Next:** Bind every applicable statement to both actual implementation layers and the production-built programs while preserving the reviewed formal tranche and honest incomplete denominator.

**Evidence:** [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83), [Merged historical correspondence; predates the approved nonempty revision](https://github.com/lambdasistemi/singular/blob/c8000231afc32510fe9851c6727f3e0fe8961c96/conformance/coverage/correspondence/fold_iff.md), [Accepted Lean declaration underlying the candidate reading](https://github.com/lambdasistemi/singular/blob/13231f58833b8feb57f4b0f9b1117bfcfba0c07d/lean/Singular/Statements.lean#L66), [Merged PR #84: bounded cleanup and correspondence slice](https://github.com/lambdasistemi/singular/pull/84), [Merged PR #86: verified publication-boundary preparation; activation outstanding](https://github.com/lambdasistemi/singular/pull/86)

### compiled-invariants

**As a Singular integrator, I want traceable Blaster validation of each applicable invariant against the exact compiled release programs, so that implementation or compilation divergence prevents M1 acceptance.**

**Tracking:** Ticketed. Operator-added mandatory M1 blocker on 2026-09-12; additional to both existing implementation acceptance layers. [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18).

**Now — in-progress:** The protected source-population record lists 196 obligations after the reviewed 192-to-196 ceremony. Its exact two-removed/six-added identity delta, 61-test suite, snapshot, inventory, ratchet and named failure controls are green; strict completion remains incomplete with 196 mapping rows, 196 implementation-layer rows and 83 unclassified definitions still open. The first production-built Blaster tranche has reviewed finite boundary tips, a one-line rebuilt source mutant, pin-drift rejection and a byte-identical clean rebuild. The explicit PV10 variant-C bridge is preserved in local commit ec69636e and its bounded ground controls reject the default-E identity mutant. The one quantified attempt ended COULD-NOT-EVALUATE before any solver or Lean symbolic build because Z3 was absent; an out-of-authority Nix realization was stopped. Zero universal results are accepted, so no fuzzer row is retired. Actual Aiken correspondence, all quantified rows and authentic KERI instantiation remain open. The tag publication workflow's coverage release job is still disabled and refers to denominator 192; final E18 publication must update and activate it only after the 196-row strict completion gate genuinely passes.

**Acceptance:** Validate actual production-built UPLC with pinned source/compiler/blueprint/parameters and explicit builtin semantics. Preserve Lean quantifiers and clauses with readable story correspondence. A fully quantified compiled-program proof can replace fuzzing as acceptance evidence for that exact invariant; fuzzing remains a discovery tool and rebuilt-source mutants must prove the verification route can detect a broken guard. Retain reproducible ESTABLISHED/REFUTED/COULD-NOT-EVALUATE outcomes. Keep finite TESTED results distinct from quantified claims. Missing, unknown, unsupported, stale, vacuous or failing checks remain debt. Strict M1 completion and integrated publication require zero required compiled-invariant debt alongside all existing acceptance categories.

**Dependencies:** [generic-proof: Coordinate foundational proof work](#generic-proof); [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Keep the blocked attempt as evidence, restore only an owner-authorized reproducible solver route if it serves the conformance journey, and retire a fuzz row only after its exact universal theorem and rebuilt-source negative control both succeed.

**Evidence:** [Operator-authorized acceptance contract](https://github.com/lambdasistemi/singular/issues/87), [Primary protocol-aware V3 evaluator mapping](https://github.com/IntersectMBO/plutus/blob/e5bec6ae0caa8de4c2d33d518ce2cfd4bdc34cbf/plutus-ledger-api/src/PlutusLedgerApi/V3/EvaluationContext.hs#L45), [Source-only crypto support candidate, compatibility unverified](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/BuiltinFunctions/Evaluate.lean), [Pinned symbolic UPLC preprocessing mechanism; default-variant binding under review](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/PreProcess.lean)

## Delivery scope

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [offchain-decision Bound transaction and devnet support](#offchain-decision) | operation | Standing obligation — [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31) | standing | Operator through Singular project owner |

### offchain-decision

**As the product owner, I want existing transaction builders and devnet support without an indexer, so that planning does not silently promise a product SDK or service.**

**Tracking:** Standing obligation. Settled operator scope, maintained during implementation. [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31).

**Now — standing:** Settled scope: reuse existing Haskell transaction-building and devnet support only; no indexer or separate service.

**Acceptance:** Reuse the Haskell support in cardano-mpfs-onchain. The separate service and indexer are excluded. No production SDK, wallet integration or resolver service is adopted. Copy source and locks first without compilation; later transaction and devnet execution belongs to the relevant ledger slices.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Enforce this boundary in active import and functional work.

**Evidence:** No completion evidence claimed.

## Deferred work outside this milestone

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [scalus-feasibility Deferred Scalus experiment outside this milestone](#scalus-feasibility) | enabler | Ticketed — [#14 Scalus feasibility spike](https://github.com/lambdasistemi/singular/issues/14) | blocked | paolino; deferred, no execution owner commissioned |
| [possible-factoring Reuse common MPFS code in a possible later milestone](#possible-factoring) | operation | Standing obligation | standing | Operator through Singular project owner |

### scalus-feasibility

**As a Singular on-chain developer, I want a bounded Scala/Scalus feasibility experiment, so that toolchain selection follows measured registry compatibility and turnaround.**

**Tracking:** Ticketed. Open deferred backlog experiment #14, deliberately excluded from this milestone and its critical path. No date or future milestone assigned; bounded Haskell interoperability criteria retained. [#14 Scalus feasibility spike](https://github.com/lambdasistemi/singular/issues/14).

**Now — blocked:** Deferred by operator ruling outside this milestone. Blocker: a new explicit decision is required before reconsideration. The experiment remains open and unexecuted; no technical disproof or permanent rejection is claimed.

**Acceptance:** FIRST GATE: inspect the actual Haskell cardano-keri consumer contract, then consume a small Scalus-produced script through a Haskell transaction/serialization harness aligned with that consumer. Match datum, redeemer and parameter encodings and demonstrate positive and negative compiled execution. A Scala-only emulator does not pass. Reuse existing Haskell tooling where possible; measure adapter and duplicated encoder/builder/type burden. Do not invent a full final registry ABI for this spike. Isolate a pinned Scala/Scalus module in Singular with Nix reproduction; compile a representative validator/policy path to actual Plutus V3/UPLC; test positive and negative request/NFT coupling with an actual MPF proof compatibility probe. Measure cold and incremental edit-compile-test turnaround, script size and execution budget. Distinguish source execution, compiled UPLC, emulator and real-ledger observations. Use frozen semantics/vectors; report bounded MPF blockers and effort estimates instead of rewriting a library. Return reproducible evidence and proceed/change/stop recommendation, without production adoption or benchmarking superiority claims. Judge end-to-end delivery effort, Haskell integration and future common-code reuse alongside Scala turnaround; stop or recommend Haskell if duplication is substantial or consumer requirements fail.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Remain deferred outside M1. Reconsider only under a later explicit instruction; do not start it when epics #17 and #18 finish.

**Evidence:** No completion evidence claimed.

### possible-factoring

**As a maintainer, I want shared MPFS code that can be maintained in one place, so that future applications can reuse fixes consistently.**

**Tracking:** Standing obligation. Deferred possible future work; no active delivery or pending M1 decision.

**Now — standing:** A possible later milestone only, outside M1. No extraction work or next epic is commissioned.

**Acceptance:** Any future extraction requires separately approved scope and compatibility evidence. It is not a prerequisite for M1.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Remain deferred when epics #17 and #18 finish; stop without starting extraction.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `9f24a6ebc5646d73d1be453efdbf5bb14a10ba7a205480d51fcfb8c1eb32b1d9`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
