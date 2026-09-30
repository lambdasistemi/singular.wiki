# On-chain Singular support for cardano-keri

Last reconciled: **2026-09-30T09:44:30.147Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/1).

30 September: M1 is active. E301’s owner and retained author/auditor have acknowledged resumption on 30 September after restoring and verifying session access, refreshing main and reading constitution 1.11.0. PR #316 remains a bounded landed validator/codec foundation. PR #317 is ready at reviewed 848e22b after bounded owner publication acceptance; fresh exact-head remote CI is running and merge remains pending. Historical adac455 failures are preserved. Exact forward repair 848e22b has independent approval limited to source/package/API correspondence, closing the API navigation finding. The exact clean-clone root CI run at 848e22b exited 0; its earlier worktree formatter-positive failure is retained separately. The owner accepted and published this bounded builder/package/API cut; fresh exact-head remote CI and atomic merge guard remain open. CLI checkpoint 1ede026 remains unaccepted. A fresh isolated devnet journey reports the requested 30-second node-loss timeout at 5ea5085; successor gates, default-timeout live coverage, duplicate/resurrection cage refusals, current-main integration and archive acceptance remain open. The original submitted node-loss journal stays unresolved and untouched. E209 resumed planning and supervision on 30 September after its session access was restored and verified. No child or new execution budget is commissioned. #280’s premise that normal PR CI omits the budget regression is stale: it already runs there. The required mutant-command failure/restored-path success pair remains missing after reconciliation with #273; its narrow control slice awaits an operator team/resource decision. Current main is 17df0cf. Existing accepted model/component slices and #281/#288/#304 merges remain bounded evidence. Full application/CLI, artifact, connected ledger and preprod/two-indexer acceptance remain open. October 8 is a review target. Wider #154/#141/M1 outcomes remain open; M4 remains paused.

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
    joiner-onboarding Run the project as a new joiner [landed] :done, joiner-onboarding, 2025-01-13, 1d
    reject-empty-processing Reject an empty processing attempt [review] :reject-empty-processing, 2025-01-06, 1d
    process-despite-hostile-spo Earn from processing batches [standing] :milestone, process-despite-hostile-spo, 2025-01-06, 0d
    registry-interface-docs Read the settled registry interface consistently across the site [planned] :registry-interface-docs, 2025-01-07, 1d
    section First release simulation stories
    sim-claim Play a naming claim in the docs [delivered] :done, sim-claim, 2025-01-01, 1d
    sim-maintenance Play address maintenance and pending withdrawal [delivered] :done, sim-maintenance, 2025-01-02, 1d
    sim-recovery Play recovery with the next key [delivered] :done, sim-recovery, 2025-01-03, 1d
    sim-retirement Play permanent naming retirement [delivered] :done, sim-retirement, 2025-01-04, 1d
    m1-simulation-release Obtain the verified simulator and contract release [delivered] :done, m1-simulation-release, 2025-01-06, 1d
    section On-chain naming application stories
    claim-name Claim an absent name [delivered] :done, claim-name, 2025-01-07, 1d
    withdraw-insert Withdraw an unfulfilled claim [delivered] :done, withdraw-insert, 2025-01-07, 1d
    maintain-address Set replace or clear a payment destination [delivered] :done, maintain-address, 2025-01-08, 1d
    recover-control Recover after losing the everyday key [delivered] :done, recover-control, 2025-01-09, 1d
    retire-name Retire personally or with a fixed quorum [delivered] :done, retire-name, 2025-01-10, 1d
    permanent-over Distinguish pending retirement from permanent Over [delivered] :done, permanent-over, 2025-01-11, 1d
    permissionless-fold-repair Fold valid requests and restrict pending retraction [delivered] :done, permissionless-fold-repair, 2025-01-02, 1d
    retirement-completion-window Complete retirement after a missed processing window [planned] :retirement-completion-window, 2025-01-01, 1d
    section Assurance and reproducibility stories
    generic-proof Coordinate foundational proof work [delivered] :done, generic-proof, 2025-01-01, 1d
    reproducible-onchain Reproduce and independently accept the on-chain artifact [delivered] :done, reproducible-onchain, 2025-01-13, 1d
    scope-custody Maintain honest acceptance boundaries [standing] :milestone, scope-custody, 2025-01-01, 0d
    mpfs-source-baseline Obtain the copied source baseline [landed] :done, mpfs-source-baseline, 2025-01-01, 1d
    lean-acceptance Match every Lean theorem to executable acceptance [superseded] :lean-acceptance, 2025-01-02, 1d
    compiled-invariants Validate the released Aiken programs against Lean invariants [superseded] :compiled-invariants, 2025-01-02, 1d
    commit-audit-gate Every pull request is audited blind before it merges [standing] :milestone, commit-audit-gate, 2025-01-01, 0d
    test-quality Make existing tests fail for missing execution and wrong effects [landed] :done, test-quality, 2025-01-01, 1d
    demo1-current-root-model Bind application proofs and ledger to the current registry [landed] :done, demo1-current-root-model, 2025-01-01, 1d
    code-quality-272 Maintain all code under enforced format and lint checks [landed] :done, code-quality-272, 2025-01-01, 1d
    conformance-209 Derive conformance claims from actual interpreted receipts [in-progress] :active, conformance-209, 2025-01-01, 1d
    section Delivery scope
    offchain-decision Bound transaction and devnet support [standing] :milestone, offchain-decision, 2025-01-01, 0d
    section Deferred work outside this milestone
    scalus-feasibility Deferred Scalus experiment outside this milestone [blocked] :crit, scalus-feasibility, 2025-01-01, 1d
    possible-factoring Reuse common MPFS code in a possible later milestone [standing] :milestone, possible-factoring, 2025-01-01, 0d
    section Finish M1 — one bar per ticket
    t91-archive-replay Release archive replays without a git checkout [delivered] :done, t91-archive-replay, 2025-01-01, 1d
    t81-fork-absence Fork absence proofs are accepted on chain [delivered] :done, t81-fork-absence, 2025-01-02, 1d
    t78-external-node External-node mode, joiner wallet and the onboarding runbook [landed] :done, t78-external-node, 2025-01-02, 1d
    t71-consumer-rows Consumer resolution rows and measured limits [superseded] :t71-consumer-rows, 2025-01-02, 1d
    m1-preprod-close Run the original registry and naming lifecycle on preprod [delivered] :done, m1-preprod-close, 2025-01-05, 1d
    t93-upstream-mpf Upstream MPF v2.1.0 replaces the vendored lone-Fork patch [delivered] :done, t93-upstream-mpf, 2025-01-01, 1d
    t-rename-registry Rename the registry MPFS is a different product [delivered] :done, t-rename-registry, 2025-01-03, 1d
    t102-preprod-deployment One persistent preprod deployment reference scripts and a canonical registry [landed] :done, t102-preprod-deployment, 2025-01-03, 1d
    t108-rename-script The rename script re-runs cleanly on any branch [delivered] :done, t108-rename-script, 2025-01-04, 1d
    t-rep-name-from-spelling The representative NFT is computable from the name [delivered] :done, t-rep-name-from-spelling, 2025-01-04, 1d
    section Live demo — Name Your Address (operator epic 141)
    demo1-minimal-preprod Demo 1 key-controlled payload and protected deposit [in-progress] :active, demo1-minimal-preprod, 2025-01-03, 1d
    demo-name-your-address Locked for Alice the live demo of Name Your Address [blocked] :crit, demo-name-your-address, 2025-01-07, 1d
    over-witness Use registry states and witness tokens across applications [blocked] :crit, over-witness, 2025-01-06, 1d
    demo1-application-contract Keep Alice’s token and deposit at the application contract [in-progress] :active, demo1-application-contract, 2025-01-02, 1d
    demo1-seed-publication Preserve the chosen boot seed when publishing reference scripts [landed] :done, demo1-seed-publication, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Consumer integration stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [consumer-contract Agree the consumer boundary](#consumer-contract) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71) | in-progress | Epic #18 owner (Claude Opus), coordinated with epic #17 |
| [registry-bootstrap Initialize one canonical registry](#registry-bootstrap) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#24](https://github.com/lambdasistemi/singular/issues/24), [#69](https://github.com/lambdasistemi/singular/issues/69), [#80 registry conformance slice](https://github.com/lambdasistemi/singular/issues/80) | in-progress | Epic #18 owner (Claude Opus); Epic #17 owns implementation delivery |
| [consumer-conformance Use Singular from cardano-keri](#consumer-conformance) | outcome | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#18](https://github.com/lambdasistemi/singular/issues/18), [#63](https://github.com/lambdasistemi/singular/issues/63), [#68](https://github.com/lambdasistemi/singular/issues/68), [#69](https://github.com/lambdasistemi/singular/issues/69), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#81](https://github.com/lambdasistemi/singular/issues/81), [#80](https://github.com/lambdasistemi/singular/issues/80) | in-progress | Epic #18 owner (Claude Opus) |
| [joiner-onboarding Run the project as a new joiner](#joiner-onboarding) | enabler | Ticketed — [#78](https://github.com/lambdasistemi/singular/issues/78) | landed | Epic #18 owner (Claude Opus) |
| [reject-empty-processing Reject an empty processing attempt](#reject-empty-processing) | outcome | Ticketed — [#17 on-chain implementation](https://github.com/lambdasistemi/singular/issues/17), [#18 consumer conformance](https://github.com/lambdasistemi/singular/issues/18) | review | Epic #17 owner (GPT-6 Astra), with epic #18 owner (Claude Opus) verifying conformance |
| [process-despite-hostile-spo Earn from processing batches](#process-despite-hostile-spo) | outcome | Standing obligation | standing | Milestone owner; existing batching and payment requirements in epics #17 and #18 |
| [registry-interface-docs Read the settled registry interface consistently across the site](#registry-interface-docs) | product | Ticketed — [#159](https://github.com/lambdasistemi/singular/issues/159), [#162](https://github.com/lambdasistemi/singular/issues/162) | planned | Singular M1 desk |

### consumer-contract

**As a cardano-keri maintainer, I want an exact Singular on-chain interface and required transaction shapes, so that consumer readiness has an executable shared contract.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — in-progress:** The interface pins the consumer program for every nonempty batch. E17's focused suite has 58 examples, CA01-CA05 and the armed CA04 control pass, and generic5 completes 10/10 with exactly CG11, CG12 and CG19 held. PR #90 is now merged to main as 9c4dee1 with an unchanged previously green product tree; exact-trunk CI is running. The release-assurance census remains open. A010 and A011 acquired real compiler evidence, but root's origin-substitution probe proved the current correspondence gate can consume an unreceipted typed tree. Those adapter controls receive no acceptance credit until capture, plan and receipt custody are bijective. E18's final live consumer journey remains parked behind the verified E17 tagged release.

**Acceptance:** Bind script/policy identities, datum and redeemer encodings, inputs/outputs, executing witnesses, generic operations actually required by cardano-keri, and rejection cases to a coordinated versioned consumer contract. Missing details remain named decisions. Epic release obligation: a versioned, installable executable contract/model scenario package with the agreed consumer interface, canonical construction and encoding specifications, positive/negative scenarios, proof and gate evidence and replay instructions. An integrator obtains this release, runs its contract/scenario entry point and observes accepted transaction shapes and rejected substitutions against the frozen interface. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [sim-retirement: Play permanent naming retirement](#sim-retirement)

**Next:** Finish exact-trunk CI, repair and land any gate machinery as a small green increment, execute the finite E17 census against trunk, tag and replay the download; then resume E18's final consumer journey.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498), [E17 merged trunk commit 9c4dee1](https://github.com/lambdasistemi/singular/commit/9c4dee155f8463924fc4e58b6c087e56f9b022c2), [E17 exact-trunk CI run 34782614764](https://github.com/lambdasistemi/singular/actions/runs/34782614764)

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

**Now — in-progress:** The producer behavior for checkpoint funding and rejected-owner refunds is now on main in merge commit 9c4dee1, whose tree is identical to the green PR #90 head. Exact-trunk CI, Conformance, MPFS and Documentation release runs are active. The remaining release assurance is not yet accepted: root reproduced an unreceipted compiler-capture substitution false green in the proposed census gate, so its prepared controls are historical observations only. E18's seven node-free semantic gates remain 22/22; final tuple binding and its live candidate-bound node journey remain after the E17 tagged download.

**Acceptance:** Reproducible compiled on-chain evidence exercises the exact agreed consumer transaction shapes and attributable negative controls; an independent review confirms compatibility. A naming demo or model simulation alone is insufficient.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [registry-bootstrap: Initialize one canonical registry](#registry-bootstrap); [permanent-over: Distinguish pending retirement from permanent Over](#permanent-over)

**Next:** Complete E17 assurance against exact trunk, land each repository correction independently, tag and replay E17, then execute and release E18 from trunk.

**Evidence:** [Merged PR #64](https://github.com/lambdasistemi/singular/pull/64), [Merged PR #72](https://github.com/lambdasistemi/singular/pull/72), [Merged PR #75](https://github.com/lambdasistemi/singular/pull/75), [Merged Fork investigation instruments; absence repair remains open](https://github.com/lambdasistemi/singular/pull/82), [Merged PR88: bounded consumer execution/reporting; full conformance still open](https://github.com/lambdasistemi/singular/pull/88), [Merged PR89: corrected correspondence dispositions](https://github.com/lambdasistemi/singular/pull/89), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498), [E17 merged trunk commit 9c4dee1](https://github.com/lambdasistemi/singular/commit/9c4dee155f8463924fc4e58b6c087e56f9b022c2), [E17 exact-trunk CI run 34782614764](https://github.com/lambdasistemi/singular/actions/runs/34782614764)

### joiner-onboarding

**As a new project contributor, I want to obtain the release and follow a working node and wallet runbook, so that joining requires reproducible commands and functioning journeys.**

**Tracking:** Ticketed. Required M1 outcome; remains open until the stated acceptance evidence exists. [#78](https://github.com/lambdasistemi/singular/issues/78).

**Now — landed:** External-node mode, joiner wallet and the onboarding runbook are ticket #78, third in the M1 finish order. Unblocked by the re-scope: no canonical-identity ruling is required for the runner mode; the deployment manifest is written by the preprod close from real values.

**Acceptance:** A joiner obtains the exact artifact and follows documented transaction, wallet and node instructions through the real required journey; any public-network use follows explicit operational scope.

**Dependencies:** [consumer-conformance: Use Singular from cardano-keri](#consumer-conformance); [lean-acceptance: Match every Lean theorem to executable acceptance](#lean-acceptance)

**Next:** Delivered once verified on preprod (#102, close).

**Evidence:** [PR #101 (docs/consumer-onboarding.md, external-node mode)](https://github.com/lambdasistemi/singular/pull/101)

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

### registry-interface-docs

**As an application integrator, I want current registry interface documentation, so that consumer code follows the implemented contract.**

**Tracking:** Ticketed. Open interface-page and site-alignment work. [#159](https://github.com/lambdasistemi/singular/issues/159), [#162](https://github.com/lambdasistemi/singular/issues/162).

**Now — planned:** Both documentation tickets remain open; no active delivery lane was found in recovery.

**Acceptance:** The interface page and site agree with the settled registry model and accepted implementation.

**Dependencies:** [over-witness: Use registry states and witness tokens across applications](#over-witness)

**Next:** Keep the documentation work mapped and obtain its owning lane when it is scheduled.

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
| [claim-name Claim an absent name](#claim-name) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Epic #17 owner (GPT-6 Astra) |
| [withdraw-insert Withdraw an unfulfilled claim](#withdraw-insert) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Epic #17 owner (GPT-6 Astra) |
| [maintain-address Set replace or clear a payment destination](#maintain-address) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | delivered | Epic #17 owner (GPT-6 Astra) |
| [recover-control Recover after losing the everyday key](#recover-control) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | delivered | Epic #17 owner (GPT-6 Astra) |
| [retire-name Retire personally or with a fixed quorum](#retire-name) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Epic #17 owner (GPT-6 Astra) |
| [permanent-over Distinguish pending retirement from permanent Over](#permanent-over) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71) | delivered | Epic #17 owner (GPT-6 Astra) with epic #18 consumer checks |
| [permissionless-fold-repair Fold valid requests and restrict pending retraction](#permissionless-fold-repair) | enabler | Ticketed — [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Epic #17 owner (GPT-6 Astra) |
| [retirement-completion-window Complete retirement after a missed processing window](#retirement-completion-window) | product | Ticketed — [#130](https://github.com/lambdasistemi/singular/issues/130) | planned | Singular M1 desk |

### claim-name

**As a naming test user, I want to claim alice when Insert folds and the name is absent, so that the registry grants one unique representative.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** The connected claim, recovery, retirement and permanent-Over product slice is now on main at 9c4dee1; its tree exactly matches the green PR #90 head 2321e1b. Trunk workflows are running on the merge commit. Release acceptance remains open because the finite decision census has not run and root's compiler-origin substitution probe invalidated the current correspondence gate's control credit. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Certified permitted construction, exact initial application checkpoint and representative NFT output, permissionless fold and duplicate rejection are exercised on-chain. Certification attests neither identity nor spelling entitlement nor payment destination ownership. Approval reserves no name. Epic release obligation: a versioned on-chain script/policy and contract bundle with test-only transaction construction and replay support for certified claim, permissionless fold, authenticated application state, authorized unfulfilled Insert withdrawal and optional address set/replace/clear. An integrator obtains this release and runs the bounded claim/maintenance journey: claim an absent name, reject a duplicate, observe the exact NFT/checkpoint, maintain its optional destination and exercise the settled withdrawal/refund behavior. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [registry-bootstrap: Initialize one canonical registry](#registry-bootstrap); [m1-simulation-release: Obtain the verified simulator and contract release](#m1-simulation-release); [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### withdraw-insert

**As a naming test user, I want an authorized withdrawal of an unfulfilled Insert, so that the settled refund contract is enforced.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** The cancellation design and model are released, and the #79 validator repair is landed: only an unfulfilled Insert can retract while Update and Delete remain non-withdrawable. Candidate ledger evidence covers the authorized withdrawal/refund route and retirement-withdrawal refusal. Final combined-artifact review remains open. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Settle refund recipients, values and fees before implementation; observe authorized withdrawal and rejection of unauthorized withdrawal. Completion-only retirement requests remain non-withdrawable.

**Dependencies:** [consumer-contract: Agree the consumer boundary](#consumer-contract); [m1-simulation-release: Obtain the verified simulator and contract release](#m1-simulation-release)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### maintain-address

**As a current controller, I want zero or one payment destination in the application checkpoint, so that payment association stays separate from control.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — delivered:** Recovered-controller maintenance and old-controller refusal are on main at 9c4dee1 with the exact green PR #90 tree. Exact-trunk workflows are running. The six-field compatibility evidence and CA04 provenance field remain accepted; complete decision-census and tagged-download evidence remain release work. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Set, replace and clear require current-controller authorization; NFT and recovery fields are preserved; registry is not mutated. A test harness authenticates checkpoint/NFT/registry bindings. No resolver service or wallet product is promised.

**Dependencies:** [claim-name: Claim an absent name](#claim-name)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### recover-control

**As a naming test user, I want to reveal the next committed control address and authorize with its payment key, so that I rotate control without the old controller signature.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — delivered:** The connected recovery outcome is on main at 9c4dee1 with the same tree that passed PR #90 CI, Conformance and MPFS. The fixed-quorum and refusal controls remain prior evidence; exact-trunk workflows are running. Release still requires the corrected compiler-custody gate, finite census and tagged replay. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Settle hash and canonical encoding; reveal committed key-controlled address, verify its payment-key authorization, preserve representative NFT and install a fresh next commitment. Wrong key, replay and unauthorized changes fail. Public master xpub plus index is not adopted.

**Dependencies:** [maintain-address: Set replace or clear a payment destination](#maintain-address)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### retire-name

**As a current controller or fixed retirement quorum, I want permanent retirement authorized by either route, so that a name can cease permanently without takeover power.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Recovered-name retirement, controller/quorum routes, public reading and permanent Over are on main at 9c4dee1 with the exact previously green tree. Trunk workflows are running. A finite custody/completion census and downloaded tagged replay remain before E17 release acceptance. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Current controller OR fixed-at-registration threshold of public keys authorizes irrevocable representative custody in a completion-only Singular request. Subsequent permissionless fold burns the NFT and marks Over. Insufficient quorum and quorum-only redirection fail. No receiving-script execution is presumed when creating an output. Epic release obligation: a versioned extension of the claim/maintenance on-chain bundle and test-only fixtures covering precommitted control rotation, current-controller OR fixed-quorum permanent retirement, pending custody and completed Over. An integrator starts with a claimed name from the previous release, recovers after losing the everyday key, retires through either authorized route, and observes the permanent refusal of resolution/re-registration after Over. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [recover-control: Recover after losing the everyday key](#recover-control)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### permanent-over

**As a naming test observer, I want authenticated absent active pending and Over states, so that retired names never resolve or become registrable again.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — delivered:** The product path that reaches permanent Over, burns the authentic representative, refuses reuse and permits a fresh name is on main at 9c4dee1. The merge tree is exactly the green PR #90 tree and trunk workflows are running. The final census and tagged downloaded replay remain open. Released in v0.4.0 on 2026-09-13; every runner replays from the downloaded archive.

**Acceptance:** Executable on-chain scenarios reject retirement withdrawal, release, reuse, replay and forbidden redirection; distinguish pending custody from completed Over. Naming excludes Delete without removing generic consumer-required behavior. The protocol verifies authorization, not death or inactivity, and cannot stop payment to a separately saved raw address.

**Dependencies:** [retire-name: Retire personally or with a fixed quorum](#retire-name)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

### permissionless-fold-repair

**As a registry participant, I want to fold valid requests without any registry-owner authorization and retract only eligible pending Inserts, so that the implementation honors the five Lean fold conditions.**

**Tracking:** Ticketed. #79 closed after the bounded Modify/retraction repair; residual registry ownership is separately outstanding under active epics #17 and #18. [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Landed in PR #85; #79 is closed. The bounded acceptance checks and CI passed, and three mutations of the repaired behavior were rejected. Valid processing no longer needs the registry owner, and only Insert requests can retract. A later real-node control also passed. This landing does not establish that every registry path is ownerless; remaining authority and final integration checks stay required.

**Acceptance:** Valid owner-unsigned Modify succeeds; all other modeled conditions remain enforced; Insert retraction succeeds and Update/Delete retraction refuses; provenance and compiled identities match.

**Dependencies:** [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Preserve the accepted fold/retraction checks while removing residual registry-owner authority and updating affected interfaces. Complete connected naming and consumer conformance against the repaired schema.

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #85 permissionless folding and insert-only retraction](https://github.com/lambdasistemi/singular/pull/85)

### retirement-completion-window

**As a name owner, I want retirement completion to remain reachable after a missed window, so that the lifecycle cannot strand a record in custody.**

**Tracking:** Ticketed. The live M1 issue inventory includes this defect; historical placement in assurance is stale. [#130](https://github.com/lambdasistemi/singular/issues/130).

**Now — planned:** Issue #130 remains open. Earlier preprod success with longer windows does not close the missed-window defect.

**Acceptance:** Verify the corrected completion path and a control for the missed-window case against the accepted model.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Reconcile the defect with the registry-mode implementation before claiming its closure.

**Evidence:** No completion evidence claimed.

## Assurance and reproducibility stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [generic-proof Coordinate foundational proof work](#generic-proof) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#10 existing operator-owned foundation](https://github.com/lambdasistemi/singular/issues/10), [#24](https://github.com/lambdasistemi/singular/issues/24) | delivered | paolino, existing operator-owned issue10 |
| [reproducible-onchain Reproduce and independently accept the on-chain artifact](#reproducible-onchain) | outcome | Ticketed — [#18](https://github.com/lambdasistemi/singular/issues/18), [#17](https://github.com/lambdasistemi/singular/issues/17), [#68](https://github.com/lambdasistemi/singular/issues/68), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#78](https://github.com/lambdasistemi/singular/issues/78), [#80](https://github.com/lambdasistemi/singular/issues/80), [#81](https://github.com/lambdasistemi/singular/issues/81), [#87](https://github.com/lambdasistemi/singular/issues/87) | delivered | Epic #18 owner (Claude Opus) with epic #17 artifact producer |
| [scope-custody Maintain honest acceptance boundaries](#scope-custody) | operation | Standing obligation | standing | Singular milestone owner |
| [mpfs-source-baseline Obtain the copied source baseline](#mpfs-source-baseline) | enabler | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31), [#34](https://github.com/lambdasistemi/singular/issues/34), [#37](https://github.com/lambdasistemi/singular/issues/37), [#39](https://github.com/lambdasistemi/singular/issues/39), [#41](https://github.com/lambdasistemi/singular/issues/41), [#43](https://github.com/lambdasistemi/singular/issues/43), [#79](https://github.com/lambdasistemi/singular/issues/79) | landed | Epic #16 retired; epic #17 owns local conformance repairs |
| [lean-acceptance Match every Lean theorem to executable acceptance](#lean-acceptance) | enabler | Ticketed — [#80](https://github.com/lambdasistemi/singular/issues/80), [#87](https://github.com/lambdasistemi/singular/issues/87) | superseded | Epic #18 owner (Claude Opus) |
| [compiled-invariants Validate the released Aiken programs against Lean invariants](#compiled-invariants) | enabler | Ticketed — [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18) | superseded | Epic #18 owner (Claude Opus); epic #17 supplies repaired artifacts; milestone owner reviews gates |
| [commit-audit-gate Every pull request is audited blind before it merges](#commit-audit-gate) | operation | Standing obligation | standing | paolino (desk); Grok 4.6 blind auditor |
| [test-quality Make existing tests fail for missing execution and wrong effects](#test-quality) | enabler | Ticketed — [#199](https://github.com/lambdasistemi/singular/issues/199), [#196](https://github.com/lambdasistemi/singular/issues/196), [#197](https://github.com/lambdasistemi/singular/issues/197), [#198](https://github.com/lambdasistemi/singular/issues/198), [#205](https://github.com/lambdasistemi/singular/issues/205) | landed | Epic #199 owner |
| [demo1-current-root-model Bind application proofs and ledger to the current registry](#demo1-current-root-model) | enabler | Ticketed — [#310](https://github.com/lambdasistemi/singular/issues/310), [#304](https://github.com/lambdasistemi/singular/issues/304), [#288](https://github.com/lambdasistemi/singular/issues/288) | landed | Epic #301 owner |
| [code-quality-272 Maintain all code under enforced format and lint checks](#code-quality-272) | enabler | Ticketed — [#272](https://github.com/lambdasistemi/singular/issues/272), [#278](https://github.com/lambdasistemi/singular/issues/278) | landed | Epic #272 owner |
| [conformance-209 Derive conformance claims from actual interpreted receipts](#conformance-209) | enabler | Ticketed — [#209](https://github.com/lambdasistemi/singular/issues/209), [#281](https://github.com/lambdasistemi/singular/issues/281), [#280](https://github.com/lambdasistemi/singular/issues/280), [#287](https://github.com/lambdasistemi/singular/issues/287), [#232](https://github.com/lambdasistemi/singular/issues/232), [#233](https://github.com/lambdasistemi/singular/issues/233), [#224](https://github.com/lambdasistemi/singular/issues/224), [#230](https://github.com/lambdasistemi/singular/issues/230), [#231](https://github.com/lambdasistemi/singular/issues/231), [#225](https://github.com/lambdasistemi/singular/issues/225), [#291](https://github.com/lambdasistemi/singular/issues/291), [#288](https://github.com/lambdasistemi/singular/issues/288), [#304](https://github.com/lambdasistemi/singular/issues/304) | in-progress | Epic #209 owner |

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

**Now — delivered:** Delivered: v0.5.0 is pipeline-built, verifies against its published checksums and identities, and every runner replays from the downloaded archive with no environment override (register-rows reads RELEASE-COMMIT). #17 closed 2026-09-14.

**Acceptance:** Publish reproducible on-chain artifacts through an explicit usable CI/release path; bind exact candidate, commands and measured resource limits; independent outcome review covers consumer compatibility and naming negative cases. Test-only transaction fixtures are verification support. Browser/model simulation is illustrative only. No release or implementation is claimed by setup. Epic release obligation: the consolidated, installable on-chain release with exact cardano-keri consumer-contract bindings, reproducible conformance fixtures, the bounded naming journey, measured limits and independent outcome-review evidence. A cardano-keri integrator obtains the release and reproduces the exact agreed consumer transaction shapes and rejection cases, plus the complete bounded naming contract demonstration, from its published commands and artifacts. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration. M1 acceptance and integrated release additionally require #87 compiled Aiken invariant validation with no unresolved required debt.

**Dependencies:** [consumer-conformance: Use Singular from cardano-keri](#consumer-conformance); [permanent-over: Distinguish pending retirement from permanent Over](#permanent-over); [generic-proof: Coordinate foundational proof work](#generic-proof); [compiled-invariants: Validate the released Aiken programs against Lean invariants](#compiled-invariants)

**Next:** Done.

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [Issue #91 archive replay defect (register-rows needs a git checkout)](https://github.com/lambdasistemi/singular/issues/91), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

### scope-custody

**As an integrator reviewing progress, I want published stories and evidence to remain reconciled, so that a planning status cannot be mistaken for delivery.**

**Tracking:** Standing obligation. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey.

**Now — standing:** Demo 1 follows the operator-confirmed protected envelope, arbitrary payload and key-controlled custody/deposit story. The 30 September release preserves the existing E301 team and mandates; E209 has resumed with no active child. M1 restores access and publishes the evidence map. Product, live-chain and publication checkpoints retain their own acceptance requirements; M4 remains paused.

**Acceptance:** Map every open milestone issue or explain its exclusion; preserve scope rulings and operator-owned work; independently assess the product outcome before closing the milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the shared board, user story and dependency map aligned with accepted evidence; do not promote wider outcomes from model acceptance or merge alone.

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

**Now — superseded:** Moved out of M1 by the product-first re-scope of 2026-09-13. A candidate now proves an arbitrary-list two-way FullCorr relation for processed and rejected batches with explicit timing, funding, refund, custody and post-state hypotheses. Reachable histories from the accepted initial state cover mixed, zero-net and funded-custody cases. A separate orphan-custody negative has every other premise, and erasing only its association guard makes it accept. GPT Sol independently reviewed the focused proofs and controls and preserved the 15 formal paths in local commit b40d6f8; the result remains candidate-internal and unadopted. It does not yet prove either actual implementation layer. The protected #80 ceremony has now adopted E17's exact 196-row source population with the old 192-row file preserved, the exact identity delta reviewed and every coverage control green. Strict completion correctly remains incomplete.

**Acceptance:** Every project declaration accounted; exact clauses and vocabulary mapped; two distinct executable implementation layers per invariant; effective controls and fresh non-vacuous evidence; strict completion debt zero. Mandatory #87 compiled-invariant validation is an additional debt category and M1 blocker.

**Dependencies:** [generic-proof: Coordinate foundational proof work](#generic-proof)

**Next:** Moved to milestone "M1 assurance" (#2) on 2026-09-13. It does not gate the M1 product outcome.

**Evidence:** [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83), [Merged historical correspondence; predates the approved nonempty revision](https://github.com/lambdasistemi/singular/blob/c8000231afc32510fe9851c6727f3e0fe8961c96/conformance/coverage/correspondence/fold_iff.md), [Accepted Lean declaration underlying the candidate reading](https://github.com/lambdasistemi/singular/blob/13231f58833b8feb57f4b0f9b1117bfcfba0c07d/lean/Singular/Statements.lean#L66), [Merged PR #84: bounded cleanup and correspondence slice](https://github.com/lambdasistemi/singular/pull/84), [Merged PR #86: verified publication-boundary preparation; activation outstanding](https://github.com/lambdasistemi/singular/pull/86)

### compiled-invariants

**As a Singular integrator, I want traceable Blaster validation of each applicable invariant against the exact compiled release programs, so that implementation or compilation divergence prevents M1 acceptance.**

**Tracking:** Ticketed. Operator-added mandatory M1 blocker on 2026-09-12; additional to both existing implementation acceptance layers. [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18).

**Now — superseded:** Moved out of M1 by the product-first re-scope of 2026-09-13. The protected source-population record lists 196 obligations after the reviewed 192-to-196 ceremony. Its exact two-removed/six-added identity delta, 61-test suite, snapshot, inventory, ratchet and named failure controls are green; strict completion remains incomplete with 196 mapping rows, 196 implementation-layer rows and 83 unclassified definitions still open. The first production-built Blaster tranche has reviewed finite boundary tips, a one-line rebuilt source mutant, pin-drift rejection and a byte-identical clean rebuild. The explicit PV10 variant-C bridge is preserved in local commit ec69636e and its bounded ground controls reject the default-E identity mutant. The one quantified attempt ended COULD-NOT-EVALUATE before any solver or Lean symbolic build because Z3 was absent; an out-of-authority Nix realization was stopped. Zero universal results are accepted, so no fuzzer row is retired. Actual Aiken correspondence, all quantified rows and authentic KERI instantiation remain open. The tag publication workflow's coverage release job is still disabled and refers to denominator 192; final E18 publication must update and activate it only after the 196-row strict completion gate genuinely passes.

**Acceptance:** Validate actual production-built UPLC with pinned source/compiler/blueprint/parameters and explicit builtin semantics. Preserve Lean quantifiers and clauses with readable story correspondence. A fully quantified compiled-program proof can replace fuzzing as acceptance evidence for that exact invariant; fuzzing remains a discovery tool and rebuilt-source mutants must prove the verification route can detect a broken guard. Retain reproducible ESTABLISHED/REFUTED/COULD-NOT-EVALUATE outcomes. Keep finite TESTED results distinct from quantified claims. Missing, unknown, unsupported, stale, vacuous or failing checks remain debt. Strict M1 completion and integrated publication require zero required compiled-invariant debt alongside all existing acceptance categories.

**Dependencies:** [generic-proof: Coordinate foundational proof work](#generic-proof); [mpfs-source-baseline: Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Moved to milestone "M1 assurance" (#2) on 2026-09-13. It does not gate the M1 product outcome.

**Evidence:** [Operator-authorized acceptance contract](https://github.com/lambdasistemi/singular/issues/87), [Primary protocol-aware V3 evaluator mapping](https://github.com/IntersectMBO/plutus/blob/e5bec6ae0caa8de4c2d33d518ce2cfd4bdc34cbf/plutus-ledger-api/src/PlutusLedgerApi/V3/EvaluationContext.hs#L45), [Source-only crypto support candidate, compatibility unverified](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/BuiltinFunctions/Evaluate.lean), [Pinned symbolic UPLC preprocessing mechanism; default-variant binding under review](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/PreProcess.lean)

### commit-audit-gate

**As the operator, I want no code reaches main without an independent reader from another model family, so that small horizons stay small because each diff is checked, not trusted.**

**Tracking:** Standing obligation. Operator ruling 2026-09-15 reverting the 2026-09-14 practice of merging unaudited (product-first does not drop the audit). Retroactive audits of #122 #112 #106 #121 #109 run now; defects become fix tickets.

**Now — standing:** A blind commit auditor (Grok) read every close-lane and specs PR before merge today: #124 #125 #127 #131 and specs #123 #126 #128 #129 #132; two first-round FAILs with real findings, all repaired. Retroactive audits of #122 #112 #106 #121 #109: PASS, no findings. All five retroactive specs merged. #146 (a second asset in a record disabled recover/retire) fixed in PR #147 the same day: spec first, permanent reproduction tests, audited PASS, merged 1bee7ca.

**Acceptance:** No PR in this milestone merges without an audit-<N>-PASS report; five retroactive reports exist.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** No PR pending; the gate is re-armed for the next lane.

**Evidence:** [PR #147 record single-asset invariant (audited)](https://github.com/lambdasistemi/singular/pull/147)

### test-quality

**As a Singular contributor, I want precise assertions and honest coverage reports, so that green checks establish the behavior they claim.**

**Tracking:** Ticketed. Active maintenance epic coordinated alongside registry mode. #196 and #197 are independent; #198 depends on accepted merged #190. This does not add a release-wide assurance blocker. [#199](https://github.com/lambdasistemi/singular/issues/199), [#196](https://github.com/lambdasistemi/singular/issues/196), [#197](https://github.com/lambdasistemi/singular/issues/197), [#198](https://github.com/lambdasistemi/singular/issues/198), [#205](https://github.com/lambdasistemi/singular/issues/205).

**Now — landed:** The bounded test-quality repairs have landed: #196/#197/#198 and #205 are closed; #205 PR292 merged on 26 September. The former constitutional Q-003 hold is resolved. This is bounded repair evidence, not whole-registry or release-wide conformance acceptance.

**Acceptance:** Land the bounded repairs with rejecting controls and preserved case mappings through the existing entry points; reports name their evidence boundary and gaps.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Retain the landed repair receipts; current broader conformance work continues independently under #209.

**Evidence:** [#199](https://github.com/lambdasistemi/singular/issues/199), [Simulator checks merged](https://github.com/lambdasistemi/singular/pull/201), [Aiken restructuring merged](https://github.com/lambdasistemi/singular/pull/206), [Off-chain effects PR #219 merged](https://github.com/lambdasistemi/singular/pull/219), [Retraction-phase repair PR292 merged](https://github.com/lambdasistemi/singular/pull/292)

### demo1-current-root-model

**As an application implementer, I want exact proved application statements and a generated evidence ledger that correspond to the registry revision I consume, so that historical proofs cannot silently stand in for changed root behavior.**

**Tracking:** Ticketed. Application-model slice of #310; #288/#304 landed producer changes are enablers, not consumer acceptance. [#310](https://github.com/lambdasistemi/singular/issues/310), [#304](https://github.com/lambdasistemi/singular/issues/304), [#288](https://github.com/lambdasistemi/singular/issues/288).

**Now — landed:** The corrected current-root consumer model/proof/codec/corpus/docs slice landed on main through PR #312 at merge commit de343005. It had an independent consolidated exact-SHA verdict with zero required findings, narrow owner acceptance, exact-head CI and merge guard. The source-pin finding is resolved, and retained proof evidence binds 35 statements and seven equality laws to the current imported root. This landed consumer enabler does not accept full #304 producer behavior or a compiled validator, builder, CLI, archive or chain journey.

**Acceptance:** Independently accept the exact new-root application model, all required proofs and generated evidence, preserving arbitrary payload freedom, protected fields, unconditional additive payments and consistency-conditioned spent disappearance. Demonstrate connected inline delivery and no-datum refusal; preserve producer review limits.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Use the landed current-root consumer definitions in the owner-authorized T1–T8 implementation. Bind the product lane to the actual merged main before final integrated gates; independently establish concrete contract/model correspondence.

**Evidence:** [Merged PR #312 — accepted current-root consumer model](https://github.com/lambdasistemi/singular/pull/312), [Merged registry root PR #313 — full producer acceptance separate](https://github.com/lambdasistemi/singular/pull/313)

### code-quality-272

**As a maintainer, I want clear module boundaries and executable format/lint/inventory checks over the codebase, so that changes remain reviewable and quality checks have a declared extent.**

**Tracking:** Ticketed. Completed structure/quality epic; mapped residuals do not imply release or full conformance acceptance. [#272](https://github.com/lambdasistemi/singular/issues/272), [#278](https://github.com/lambdasistemi/singular/issues/278).

**Now — landed:** Epic #272 is complete with all ten children closed. Format and lint were enforced over the recorded 395-code-file extent at its accepted main revision; later main changes must pass their own checks. Residual executable/conformance work remains mapped separately.

**Acceptance:** Completed epic acceptance and source-bound checks; future integration retains and reruns required quality controls.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the landed checks in subsequent main/application integration; do not reopen the completed epic for unrelated conformance work.

**Evidence:** [Completed epic #272](https://github.com/lambdasistemi/singular/issues/272), [All-code lint/format integration PR #311](https://github.com/lambdasistemi/singular/pull/311)

### conformance-209

**As a reviewer, I want shared executable descriptions and truthful refusal, budget and lifecycle evidence, so that a passing harness or merged observer does not silently prove a product journey.**

**Tracking:** Ticketed. #288/#304 merged and cleaned; other mapped follow-ups remain. This is separate from E301 implementation ownership. [#209](https://github.com/lambdasistemi/singular/issues/209), [#281](https://github.com/lambdasistemi/singular/issues/281), [#280](https://github.com/lambdasistemi/singular/issues/280), [#287](https://github.com/lambdasistemi/singular/issues/287), [#232](https://github.com/lambdasistemi/singular/issues/232), [#233](https://github.com/lambdasistemi/singular/issues/233), [#224](https://github.com/lambdasistemi/singular/issues/224), [#230](https://github.com/lambdasistemi/singular/issues/230), [#231](https://github.com/lambdasistemi/singular/issues/231), [#225](https://github.com/lambdasistemi/singular/issues/225), [#291](https://github.com/lambdasistemi/singular/issues/291), [#288](https://github.com/lambdasistemi/singular/issues/288), [#304](https://github.com/lambdasistemi/singular/issues/304).

**Now — in-progress:** #288/#304 landed through PR #313 and their scoped delivery-team/worktree/ref cleanup is complete with evidence retained. Independent Lean statement readback, final format-controls review and application current-root compatibility remain carried-forward obligations. #281 is complete: audited whole-public-wait repair 8d31827 passed X7 285/2 RED and X8 285/0 GREEN; exact head 09a02d2 passed CI, Registry and Conformance, and PR #314 merged on 29 September as 0ce4569 with issue #281 closed. The accepted bounded waits do not establish a real node withholding its verdict; awaitChain and node reads outside the covered waits remain limits.  E209 resumed planning and supervision on 30 September after its session access was restored and verified. No child or new execution budget is commissioned. #280’s premise that normal PR CI omits the budget regression is stale: it already runs there. The required mutant-command failure/restored-path success pair remains missing after reconciliation with #273; the narrow control slice awaits an operator team/resource decision.

**Acceptance:** Close remaining conformance requirements with intended positive/refusal controls, actual elapsed-time/budget/reason observations, shared description consumers and receipt-derived reporting. Resolve carried review obligations before dependent acceptance.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Obtain the scoped #280 team/resource decision before executing its missing control; preserve existing CI wiring and the independent Lean readback, application compatibility and format-review obligations.

**Evidence:** [Merged observer/root integration PR #313](https://github.com/lambdasistemi/singular/pull/313), [Merged finite waits PR #314](https://github.com/lambdasistemi/singular/pull/314)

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

## Finish M1 — one bar per ticket

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [t91-archive-replay Release archive replays without a git checkout](#t91-archive-replay) | product | Ticketed — [#91 Release archive replays without a git checkout](https://github.com/lambdasistemi/singular/issues/91) | delivered | paolino (desk); GLM worker |
| [t81-fork-absence Fork absence proofs are accepted on chain](#t81-fork-absence) | product | Ticketed — [#81 Fork absence proofs are accepted on chain](https://github.com/lambdasistemi/singular/issues/81) | delivered | paolino (desk); one worker per ticket |
| [t78-external-node External-node mode, joiner wallet and the onboarding runbook](#t78-external-node) | product | Ticketed — [#78 External-node mode, joiner wallet and the onboarding runbook](https://github.com/lambdasistemi/singular/issues/78) | landed | paolino (desk); Claude Opus 5 worker |
| [t71-consumer-rows Consumer resolution rows and measured limits](#t71-consumer-rows) | product | Ticketed — [#71 Consumer resolution rows and measured limits](https://github.com/lambdasistemi/singular/issues/71) | superseded | paolino (desk); one worker per ticket |
| [m1-preprod-close Run the original registry and naming lifecycle on preprod](#m1-preprod-close) | product | Ticketed — [#18 M1 closes on a recorded preprod run](https://github.com/lambdasistemi/singular/issues/18) | delivered | paolino (desk); GLM 5.3 close lane (Codex lane retired on its usage limit) |
| [t93-upstream-mpf Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf) | product | Ticketed — [#93 Replace the vendored lone-Fork MPF patch with upstream v2.1.0](https://github.com/lambdasistemi/singular/issues/93) | delivered | paolino (desk); Astra (Codex gpt-6) after #81 |
| [t-rename-registry Rename the registry: MPFS is a different product](#t-rename-registry) | product | Ticketed — [#96 Rename the registry](https://github.com/lambdasistemi/singular/issues/96) | delivered | paolino (desk); Muse worker, parked for re-runs |
| [t102-preprod-deployment One persistent preprod deployment: reference scripts and a canonical registry](#t102-preprod-deployment) | product | Ticketed — [#102 Attach the runners to a persistent preprod deployment](https://github.com/lambdasistemi/singular/issues/102) | landed | paolino (desk); Codex gpt-6-astra lane (took over after the Opus lane was retired) |
| [t108-rename-script The rename script re-runs cleanly on any branch](#t108-rename-script) | enabler | Ticketed — [#108 rename-registry.sh: gate fails on a clean main and shell scripts are not scanned](https://github.com/lambdasistemi/singular/issues/108) | delivered | paolino (desk); GLM 5.3 worker |
| [t-rep-name-from-spelling The representative NFT is computable from the name](#t-rep-name-from-spelling) | product | Ticketed — [#110 The representative NFT is computable from the name](https://github.com/lambdasistemi/singular/issues/110) | delivered | paolino (desk); Codex gpt-6-astra worker |

### t91-archive-replay

**As a cardano-keri integrator, I want to replay every runner from the downloaded archive with no environment override, so that the released artifact is self-contained.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#91 Release archive replays without a git checkout](https://github.com/lambdasistemi/singular/issues/91).

**Now — delivered:** candidateFromRepo in offchain/journey/register/Main.hs shells out to git rev-parse; the archive is not a checkout. Fix: read a RELEASE-COMMIT file written into the archive by nix/release.nix, after CANDIDATE_SHA and git.

**Acceptance:** From a fresh download of 0.4.1, verify-published-release.sh and all eight runners exit 0 with no environment variable. Closes #17.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Done. #91 and #17 closed.

**Evidence:** [PR #99 carry RELEASE-COMMIT so the archive replays without a checkout (merged 2026-09-14 08:38Z, 88fe3d2)](https://github.com/lambdasistemi/singular/pull/99), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

### t81-fork-absence

**As a cardano-keri integrator, I want folds whose absence proof has a lone Fork root step to be accepted, so that the registry keeps working past a handful of keys on preprod.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#81 Fork absence proofs are accepted on chain](https://github.com/lambdasistemi/singular/issues/81).

**Now — delivered:** Resolved on the on-chain side already: Aiken merkle-patricia-forestry v2.0.0 ignored skip in its lone-Fork exclusion arm; haskell-mts was right (QuickCheck-verified, upstream vectors round-trip). Singular main vendors the v2.1.0 arm as a patch, shipped in v0.4.0 (state hash 3f627925…). Remaining for #81: row CS07 executed with a receipt in CI. Worker Astra (Codex gpt-6) is on it. Follow-up chore filed to replace the patch with upstream v2.1.0 after M1. CS07 executed on the v2.1.0 base with a CI receipt; released in v0.4.1; #81 closed.

**Acceptance:** The C-over-{A,B} fold from the CS07 finding is accepted on devnet; row CS07 has a receipt in CI; the Aiken library vectors pass in the Haskell prover.

**Dependencies:** [t93-upstream-mpf: Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf)

**Next:** Done.

**Evidence:** [PR #94 execute CS07 proof variants with devnet receipts (merged 2026-09-14 08:18Z)](https://github.com/lambdasistemi/singular/pull/94), [Release v0.4.1 (upstream MPF v2.1.0, CS07 receipt; published bytes verified)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.1)

### t78-external-node

**As a cardano-keri integrator, I want to run the journeys against my own preprod node with my own wallet, so that I can use the registry without the factory devnet.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#78 External-node mode, joiner wallet and the onboarding runbook](https://github.com/lambdasistemi/singular/issues/78).

**Now — landed:** Every runner calls withCardanoNode and owns a devnet. Add --node-socket, --network-magic and --wallet-skey building the same N2C provider; devnet stays the default; funds and collateral checked first with a named diagnostic; docs/consumer-onboarding.md. Operator ruling 2026-09-14: external mode is first-class for the naming runners too; done when register, recovery and retirement rows complete on preprod with the joiner key.

**Acceptance:** nix run .#li01 -- --node-socket … --network-magic 1 --wallet-skey … completes against a preprod node, or exits with the named funding diagnostic.

**Dependencies:** [t91-archive-replay: Release archive replays without a git checkout](#t91-archive-replay)

**Next:** In v0.5.0. Delivered when the naming runners complete against the operator's preprod node (with #102).

**Evidence:** [PR #101 external-node mode, joiner wallet and the onboarding runbook (merged 2026-09-14 08:49Z, dd88246)](https://github.com/lambdasistemi/singular/pull/101), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

### t71-consumer-rows

**As a cardano-keri integrator, I want the consumer checklist rows CK01–CK05 executed and the fold batch limit measured, so that cardano-keri can rely on fail-closed resolution and known limits.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#71 Consumer resolution rows and measured limits](https://github.com/lambdasistemi/singular/issues/71).

**Now — superseded:** Closed 2026-09-14 by operator ruling. The five lookup rows are subsumed by the registry supply invariant: a key is active iff exactly one representative NFT exists for it, so the NFT in hand is the proof. The batch limit is not a number: a folder must loop and size batches by trial, filed as #104 in the Off-chain optimizations milestone (with #107, the registry follower). The environment record is written into docs/preprod.md at the close.

**Acceptance:** conformance run CK01 CK02 CK03 CK04 CK05 CL02 CL03 exits 0 in CI; list shows no owned row uncovered except CS07 until #81 lands.

**Dependencies:** [t91-archive-replay: Release archive replays without a git checkout](#t91-archive-replay)

**Next:** Nothing in M1.

**Evidence:** No completion evidence claimed.

### m1-preprod-close

**As a cardano-keri integrator, I want to register, resolve, recover and retire a key on preprod from the downloaded release, so that M1 is proven on the network I will use.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#18 M1 closes on a recorded preprod run](https://github.com/lambdasistemi/singular/issues/18).

**Now — delivered:** DELIVERED 2026-09-15. On the redeployed preprod registry bb41081f… (10-min process window): alice claimed and folded (03933597…), recovery with the committed next key (99afbeff…), retirement and permissionless completion to Over with the representative burned (c8c5be03…). docs/preprod.md, docs/preprod.json and the mirror are on main (PR #144, audited); v0.6.1 published (tag 41861a66, publish run green); the downloaded archive verifies (sha256, identities) and its own deployment verifier agrees with docs/preprod.json 14/14 on the preprod node. Runner fixes on the way, each audited before merge: #122, #124, #125, #127, #131. The first registry (e82f5e34…, 120 s window) remains as history with one stranded retirement, filed as #130. Desk re-derived alice/rc-main active and rt-over Over via Koios before closing #18.

**Acceptance:** docs/preprod.md merged with the recorded values; register, recovery and retirement complete on preprod attached to the recorded deployment; the released archive verifier agrees with docs/preprod.json on the preprod node.

**Dependencies:** [t91-archive-replay: Release archive replays without a git checkout](#t91-archive-replay); [t81-fork-absence: Fork absence proofs are accepted on chain](#t81-fork-absence); [t78-external-node: External-node mode, joiner wallet and the onboarding runbook](#t78-external-node); [t93-upstream-mpf: Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf); [t102-preprod-deployment: One persistent preprod deployment: reference scripts and a canonical registry](#t102-preprod-deployment); [t-rep-name-from-spelling: The representative NFT is computable from the name](#t-rep-name-from-spelling)

**Next:** Historical outcome delivered in v0.6.1; the expanded ordered-name escrow outcome remains open.

**Evidence:** [joiner funded 2,000 tADA on preprod (tx b434a70b…)](https://preprod.cardanoscan.io/transaction/b434a70bfdc2c534b11c35ec08cd8b7013ffebf87c3d9c9a7eae39159156eb5e), [v0.6.0 published, publish run green, downloaded bytes verified](https://github.com/lambdasistemi/singular/releases/tag/v0.6.0), [preprod bootstrap transaction b0838299…](https://preprod.cardanoscan.io/transaction/b08382995ad98a433a81822e4efdd588a61e34ad4e0399a1575fd21a653616b2), [pending alice claim on preprod: request 79906007…#0 live, fold f48b6686… expired unincluded](https://preprod.cardanoscan.io/transaction/799060074593b35577ffa5840fa1cfc59317d12da92082f5f5d4c56824902e86), [alice fold on preprod 8229fa5d… (mint of e11d8149… under e457c864…)](https://preprod.cardanoscan.io/transaction/8229fa5ddc673d01c09eca15870b71f6a3b1e9ab068fd239f896d338f2cd164e), [PR #124 (validity-bound polling, resume pending claim) and PR #125 (phase-aware resume), both audited](https://github.com/lambdasistemi/singular/pull/125), [retirement completion on preprod c8c5be03… (rt-over permanently Over)](https://preprod.cardanoscan.io/transaction/c8c5be03023b828cffd1dc623b345c3ef061f73b0d7ddb1b8b4d924d2a1c57a3), [PR #131 deploy window parameters + completion right after retire (audited)](https://github.com/lambdasistemi/singular/pull/131), [v0.6.1 release (downloaded archive verifier 14/14 against docs/preprod.json)](https://github.com/lambdasistemi/singular/releases/tag/v0.6.1), [docs/preprod.md — the recorded deployment](https://github.com/lambdasistemi/singular/blob/main/docs/preprod.md)

### t93-upstream-mpf

**As a cardano-keri integrator, I want the registry validators built from the unmodified upstream Merkle Patricia Forestry library, so that no vendored patch or build guard to audit; script identities derive from a released upstream.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Changes every applied script hash; the release that carries them is part of the ticket. [#93 Replace the vendored lone-Fork MPF patch with upstream v2.1.0](https://github.com/lambdasistemi/singular/issues/93).

**Now — delivered:** Aiken MPF v2.0.0 ignored skip in its lone-Fork exclusion arm; upstream v2.1.0 fixed it. Singular v0.4.0 carries that arm as a vendored patch. This ticket bumps to v2.1.0, deletes the patch and its guards, keeps the C-over-{A,B} regression vector, re-pins every applied identity and releases.

**Acceptance:** aiken-check green with no vendored patch; lone_fork.tests.ak passes against upstream; identities re-pinned by the repository checks; the release replays from the downloaded archive.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Done. #93 closed.

**Evidence:** [PR #95 replace the vendored MPF patch with upstream v2.1.0 (merged 2026-09-14 07:55Z)](https://github.com/lambdasistemi/singular/pull/95), [Release v0.4.1 (upstream MPF v2.1.0, CS07 receipt; published bytes verified)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.1)

### t-rename-registry

**As a Singular contributor, I want the package, modules, workflow, environment variables and Aiken project to name Singular's registry, so that the repository names its own product; MPFS remains only as prior art and provenance.**

**Tracking:** Ticketed. One mechanical PR, no behaviour change, no script hash may change. Abstracting the code shared with MPFS is out of M1. [#96 Rename the registry](https://github.com/lambdasistemi/singular/issues/96).

**Now — delivered:** cardano-mpfs-cage becomes singular-registry, Cardano.MPFS.Cage.* becomes Singular.Registry.*, MPFS_* env vars become REGISTRY_*, mpfs.yml becomes registry.yml, hal/mpf becomes singular/registry. Provenance, prior art and upstream issue citations stay.

**Acceptance:** git grep -iw mpfs finds only provenance, prior art and the two upstream citations; script-identity files byte-identical; CI green on the renamed workflow.

**Dependencies:** [t93-upstream-mpf: Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf); [t81-fork-absence: Fork absence proofs are accepted on chain](#t81-fork-absence); [t91-archive-replay: Release archive replays without a git checkout](#t91-archive-replay)

**Next:** Done. #96 closed.

**Evidence:** [PR #100 rename the registry (merged 2026-09-14 11:41Z, a0b6eca); identity files byte-identical; gate clean](https://github.com/lambdasistemi/singular/pull/100)

### t102-preprod-deployment

**As a cardano-keri integrator, I want the registry and the naming application deployed once on preprod, with runners that attach to that deployment, so that the demo and cardano-keri use the same registry instance, not a throwaway booted per run.**

**Tracking:** Ticketed. One ticket, one PR. Today every runner publishes its own reference scripts and boots its own registry per run. [#102 Attach the runners to a persistent preprod deployment](https://github.com/lambdasistemi/singular/issues/102).

**Now — landed:** A deployment manifest with real values (seed outRef, cage token, applied hashes for both blueprints, reference-script UTxOs, bootstrap tx ids) and its verifier; a deploy command run once from the joiner wallet; a --deployment flag on every runner to attach instead of boot. The trie travels as a mirror file beside the manifest (ruling A-002); rebuilding it from the chain is #107 in the Off-chain optimizations milestone.

**Acceptance:** deploy run once on preprod; docs/preprod.md merged; register, recovery and retirement rows complete on preprod with --deployment and no fresh boot; verifier confirms node state.

**Dependencies:** [t78-external-node: External-node mode, joiner wallet and the onboarding runbook](#t78-external-node)

**Next:** Code landed. The ticket closes with docs/preprod.md after the preprod deploy.

**Evidence:** [PR #106 merged 2026-09-14 15:09Z (f558d0e): manifest, deploy/verify, --deployment attach, mirror file, --spelling parameter; attach gate: three journeys attached, no boot, no publication](https://github.com/lambdasistemi/singular/pull/106)

### t108-rename-script

**As a Singular contributor, I want tools/rename-registry.sh to scan every tracked text file kind and to pass its own gate on a clean main, so that a branch cut before the rename rebases by running the script, with no hand edits.**

**Tracking:** Ticketed. Found by the #106 rebase. One PR under tools/ and the justfile; not a gate for the preprod close. [#108 rename-registry.sh: gate fails on a clean main and shell scripts are not scanned](https://github.com/lambdasistemi/singular/issues/108).

**Now — delivered:** Two defects: the final gate lists eight legitimate upstream citation lines as residue and so fails on main itself; *.sh (and *.py) are not scanned, so a tracked script kept MPFS_BLUEPRINT. The fix derives the allowlist from the same git grep the gate runs, scans shell and Python files, and adds a twice-run test with a planted negative control wired into just ci.

**Acceptance:** The script runs twice on a scratch worktree of main: the second run is a no-op and the gate passes; the gate fails when a stray MPFS_BLUEPRINT line is planted in a .sh file.

**Dependencies:** [t-rename-registry: Rename the registry: MPFS is a different product](#t-rename-registry)

**Next:** Done. #108 closed.

**Evidence:** [PR #109 merged 2026-09-14 (fc2ad9e): *.sh/*.py scanned, grep-derived allowlist, twice-run test with planted negative control in just ci](https://github.com/lambdasistemi/singular/pull/109)

### t-rep-name-from-spelling

**As a demo audience member with a policy id and a hashing CLI, I want to find alice with the policy id and blake2b_256("alice"), no history, no trie, so that the security of the demo is one hash anyone can check.**

**Tracking:** Ticketed. Operator ruling 2026-09-14 at the desk. Validator change: new applied hashes, so it lands before the preprod deploy. [#110 The representative NFT is computable from the name](https://github.com/lambdasistemi/singular/issues/110).

**Now — delivered:** Today the representative asset name is Rep‖blake2b_224(registry‖controlKeyHash)‖incarnation, so the spelling-to-NFT link lives only in the trie and in request history. Ruling: the name is blake2b_256(spelling) under the representative policy id, nothing else; the policy id already scopes the registry. Lean is unchanged: Model.lean representative is keyed by the registry key. Mint and burn bind to the folded request key; Haskell mirror, fixtures and docs follow; docs and register-rows print the same b2sum line. Registry binding moves into the policy id (parameterized with the registry asset id) and retirement carries the policy's withdraw witness; devnet acceptance complete, deploy site pending the rebase onto #106.

**Acceptance:** just ci green; register-rows prints a representative equal to blake2b_256("alice") and exits 0; a planted wrong preimage fails; an on-chain fold minting another name is refused. Merged before the preprod deploy.

**Dependencies:** [t-rename-registry: Rename the registry: MPFS is a different product](#t-rename-registry)

**Next:** Done. #110 closed. The preprod deploy uses these hashes.

**Evidence:** [PR #112 merged 2026-09-14 16:07Z (b4a36ea): blake2b_256(spelling) names, per-registry representative policy, retire withdraw witness, deploy site, docs "Finding alice"; 28/28 required checks](https://github.com/lambdasistemi/singular/pull/112)

## Live demo — Name Your Address (operator epic #141)

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [demo1-minimal-preprod Demo 1: key-controlled payload and protected deposit](#demo1-minimal-preprod) | outcome | Ticketed — [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#310 application model/contracts/builders](https://github.com/lambdasistemi/singular/issues/310), [#299 ordinary CLI and archive proof](https://github.com/lambdasistemi/singular/issues/299), [#300 pinned preprod delivery](https://github.com/lambdasistemi/singular/issues/300), [#261 October 8 review card](https://github.com/lambdasistemi/singular/issues/261) | in-progress | Epic #301 owner |
| [demo-name-your-address Locked for Alice: the live demo of Name Your Address](#demo-name-your-address) | outcome | Ticketed — [#141](https://github.com/lambdasistemi/singular/issues/141), [#145](https://github.com/lambdasistemi/singular/issues/145), [#133](https://github.com/lambdasistemi/singular/issues/133), [#142](https://github.com/lambdasistemi/singular/issues/142), [#149](https://github.com/lambdasistemi/singular/issues/149), [#134](https://github.com/lambdasistemi/singular/issues/134), [#150](https://github.com/lambdasistemi/singular/issues/150), [#135](https://github.com/lambdasistemi/singular/issues/135), [#136](https://github.com/lambdasistemi/singular/issues/136), [#137](https://github.com/lambdasistemi/singular/issues/137), [#138](https://github.com/lambdasistemi/singular/issues/138), [#151](https://github.com/lambdasistemi/singular/issues/151), [#140](https://github.com/lambdasistemi/singular/issues/140), [#152](https://github.com/lambdasistemi/singular/issues/152), [#139](https://github.com/lambdasistemi/singular/issues/139), [#153](https://github.com/lambdasistemi/singular/issues/153), [#174 naming on registry mode](https://github.com/lambdasistemi/singular/issues/174), [#130 late retirement completion](https://github.com/lambdasistemi/singular/issues/130), [#154 registry-mode prerequisite](https://github.com/lambdasistemi/singular/issues/154) | blocked | Singular M1 desk |
| [over-witness Use registry states and witness tokens across applications](#over-witness) | product | Ticketed — [#154](https://github.com/lambdasistemi/singular/issues/154), [#156](https://github.com/lambdasistemi/singular/issues/156), [#157](https://github.com/lambdasistemi/singular/issues/157), [#158](https://github.com/lambdasistemi/singular/issues/158), [#173](https://github.com/lambdasistemi/singular/issues/173), [#177](https://github.com/lambdasistemi/singular/issues/177), [#178](https://github.com/lambdasistemi/singular/issues/178), [#179](https://github.com/lambdasistemi/singular/issues/179), [#183](https://github.com/lambdasistemi/singular/issues/183), [#190](https://github.com/lambdasistemi/singular/issues/190), [#194](https://github.com/lambdasistemi/singular/issues/194), [#195](https://github.com/lambdasistemi/singular/issues/195), [#202](https://github.com/lambdasistemi/singular/issues/202), [#209](https://github.com/lambdasistemi/singular/issues/209), [#211](https://github.com/lambdasistemi/singular/issues/211), [#213](https://github.com/lambdasistemi/singular/issues/213), [#214](https://github.com/lambdasistemi/singular/issues/214), [#218](https://github.com/lambdasistemi/singular/issues/218) | blocked | Singular M1 desk; no current #154 owner pane |
| [demo1-application-contract Keep Alice’s token and deposit at the application contract](#demo1-application-contract) | product | Ticketed — [#310](https://github.com/lambdasistemi/singular/issues/310) | in-progress | Epic #301 owner |
| [demo1-seed-publication Preserve the chosen boot seed when publishing reference scripts](#demo1-seed-publication) | enabler | Ticketed — [#299 preparation API slice](https://github.com/lambdasistemi/singular/issues/299) | landed | Epic #301 owner |

### demo1-minimal-preprod

**As a demo reviewer, I want to use the ordinary packaged CLI to insert and update arbitrary data while my token and protected deposit stay at the application contract, then terminate the same key, so that the demonstration shows authorization, custody, discoverability and permanent termination on one registry.**

**Tracking:** Ticketed. Current revised application story; the open payload does not make token custody or protected fields open. Wider registry/naming/KERI outcomes remain separate. [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#310 application model/contracts/builders](https://github.com/lambdasistemi/singular/issues/310), [#299 ordinary CLI and archive proof](https://github.com/lambdasistemi/singular/issues/299), [#300 pinned preprod delivery](https://github.com/lambdasistemi/singular/issues/300), [#261 October 8 review card](https://github.com/lambdasistemi/singular/issues/261).

**Now — in-progress:** Historical-root application proofs (33/33) and truthful generated ledger/docs are accepted locally and unpublished. Exact merged main integration is accepted; independent current-root technical checks passed with 35 proved statements, while the corrected current-root consumer model is accepted and landed through PR #312. This is model progress, not delivered contracts, builders, CLI, archive, indexer or preprod acceptance. The full application/ordinary CLI plan is independently approved and its owner has released T1–T8 production work. Repaired T1 validator d6a135f passed independent exact-commit review and clean-head component gates and was narrowly owner-accepted; F001 was withdrawn and F002/F003 resolved. T2 codec 6164be7 is accepted only as bounded source/component correspondence. T3–T6 forward checkpoint 3ae4b55 is independently and owner accepted for bounded source/component behavior after the Release witness repair; its fold tests assemble synthetic transactions only. A first generated-node T8 smoke on dirty T7 WIP exited 0 across separate-process preview, create, insert, inspect Active, update, inspect Active, terminate and inspect Terminal for one registry/key; the payload changed while the Active root stayed fixed, then a Terminal root was read back. This is preliminary local smoke, with committed gates, refusal controls, Conformance/archive, independent audit, CI/merge and preprod/two-indexer proof outstanding. Independent exact T7 source review at a7460b1 is REVIEW-BLOCKED on three required findings: pre-lock create race, no public recovery for interrupted create, and post-submission node failures mislabeled as client refusal. A forward repair and current-main rebind are due; no T7 acceptance. No integrated command or connected journey is accepted. E301’s owner and retained author/auditor have acknowledged resumption on 30 September after restoring and verifying session access, refreshing main and reading constitution 1.11.0. PR #316 remains a bounded landed validator/codec foundation. PR #317 is ready at reviewed 848e22b after bounded owner publication acceptance; fresh exact-head remote CI is running and merge remains pending. Historical adac455 failures are preserved. Exact forward repair 848e22b has independent approval limited to source/package/API correspondence, closing the API navigation finding. The exact clean-clone root CI run at 848e22b exited 0; its earlier worktree formatter-positive failure is retained separately. The owner accepted and published this bounded builder/package/API cut; fresh exact-head remote CI and atomic merge guard remain open. CLI checkpoint 1ede026 remains unaccepted. A fresh isolated devnet journey reports the requested 30-second node-loss timeout at 5ea5085; successor gates, default-timeout live coverage, duplicate/resurrection cage refusals, current-main integration and archive acceptance remain open. The original submitted node-loss journal stays unresolved and untouched. E301 selected the existing Conformance unevaluated-fold path for the actual application’s duplicate/resurrection controls, preserving Lean’s accepted booking followed by refused fold. No early booking guard, frozen builder change or reject/retract feature is released. The author has acknowledged and applied A-004; actual paired control evidence remains pending. CLI integration is active in a separate lane at 28dc64d, preserving original 1ede026; its source-only A-004 backend applicability check passed without frozen builder or generic-semantics changes. No integrated acceptance is claimed.

**Acceptance:** Use one reusable permanent preprod registry and a fresh key through ordinary CLI create/reuse, insert, inspect, arbitrary valid PlutusData payload update inside the protected envelope, inspect, terminate and inspect. Token and original protected deposit stay at the application contract through updates; unauthorized update and early withdrawal refuse. Two independent public indexers find the current token UTxO and exact payload. Same-key duplication and post-Terminal resurrection refuse at the intended script boundaries with accepting controls. Termination confirms burn, Terminal and original deposit return, with request deposits/tips/fees accounted separately. Bind exact artifact, scripts, model, transactions and fresh observations; obtain separate live and publication decisions.

**Dependencies:** [demo1-application-contract: Keep Alice’s token and deposit at the application contract](#demo1-application-contract)

**Next:** Complete exact-head remote CI and atomic merge guard for the published builder, then complete CLI refusal/recovery evidence, then complete exact committed integrated/devnet/archive controls before the separately authorized preprod/two-indexer journey.

**Evidence:** No completion evidence claimed.

### demo-name-your-address

**As the demo audience, I want to watch a policy id chosen, a registry set up, Alice register, set and rotate her address, Bob find and lock funds at it, and the quorum request Over, so that the security story is one hash and a policy id, shown live.**

**Tracking:** Ticketed. All listed demo requirements remain in scope. #154 is the registry prerequisite; #174 tracks naming after registry acceptance; #130 is the missed-window repair. The demo date does not override issue or release acceptance. [#141](https://github.com/lambdasistemi/singular/issues/141), [#145](https://github.com/lambdasistemi/singular/issues/145), [#133](https://github.com/lambdasistemi/singular/issues/133), [#142](https://github.com/lambdasistemi/singular/issues/142), [#149](https://github.com/lambdasistemi/singular/issues/149), [#134](https://github.com/lambdasistemi/singular/issues/134), [#150](https://github.com/lambdasistemi/singular/issues/150), [#135](https://github.com/lambdasistemi/singular/issues/135), [#136](https://github.com/lambdasistemi/singular/issues/136), [#137](https://github.com/lambdasistemi/singular/issues/137), [#138](https://github.com/lambdasistemi/singular/issues/138), [#151](https://github.com/lambdasistemi/singular/issues/151), [#140](https://github.com/lambdasistemi/singular/issues/140), [#152](https://github.com/lambdasistemi/singular/issues/152), [#139](https://github.com/lambdasistemi/singular/issues/139), [#153](https://github.com/lambdasistemi/singular/issues/153), [#174 naming on registry mode](https://github.com/lambdasistemi/singular/issues/174), [#130 late retirement completion](https://github.com/lambdasistemi/singular/issues/130), [#154 registry-mode prerequisite](https://github.com/lambdasistemi/singular/issues/154).

**Now — blocked:** The full ordered-name escrow demo #141 remains blocked on its accepted registry/naming/retirement-completion/escrow/preprod prerequisites. It is later than the operator-prioritized Demo1, which proves only one open-registry key Active then Terminal. No naming, recovery, escrow or KERI outcome is accepted by Demo1.

**Acceptance:** Run the ordered-name escrow demonstration from the downloaded release archive on preprod, covering current-address payment, recovery and succession after permanent retirement; record deployed registry, naming and escrow identities.

**Dependencies:** [m1-preprod-close: Run the original registry and naming lifecycle on preprod](#m1-preprod-close); [over-witness: Use registry states and witness tokens across applications](#over-witness)

**Next:** After #154 acceptance, complete #174, the missed-window repair #130, escrow #152, lock/claim #139 and preprod deployment #153; replay the full connected journey from the downloaded release archive before claiming #141.

**Evidence:** No completion evidence claimed.

### over-witness

**As a consumer (the escrow, cardano-keri) that must act on a key being Over, I want a token minted against the registry map proving the key is Over, so I never read the map root at the moment I use the fact, so that consumers stop racing the registry: a proof is built once, at mint, never rebuilt after every fold.**

**Tracking:** Ticketed. Registry mode and its current delivery children. The epic retains its own accepted decisions and bounded runs. [#154](https://github.com/lambdasistemi/singular/issues/154), [#156](https://github.com/lambdasistemi/singular/issues/156), [#157](https://github.com/lambdasistemi/singular/issues/157), [#158](https://github.com/lambdasistemi/singular/issues/158), [#173](https://github.com/lambdasistemi/singular/issues/173), [#177](https://github.com/lambdasistemi/singular/issues/177), [#178](https://github.com/lambdasistemi/singular/issues/178), [#179](https://github.com/lambdasistemi/singular/issues/179), [#183](https://github.com/lambdasistemi/singular/issues/183), [#190](https://github.com/lambdasistemi/singular/issues/190), [#194](https://github.com/lambdasistemi/singular/issues/194), [#195](https://github.com/lambdasistemi/singular/issues/195), [#202](https://github.com/lambdasistemi/singular/issues/202), [#209](https://github.com/lambdasistemi/singular/issues/209), [#211](https://github.com/lambdasistemi/singular/issues/211), [#213](https://github.com/lambdasistemi/singular/issues/213), [#214](https://github.com/lambdasistemi/singular/issues/214), [#218](https://github.com/lambdasistemi/singular/issues/218).

**Now — blocked:** Full registry-mode epic #154 remains open for witnesses, Absent custody/activation and wider conformance. The new Demo1 #301 uses a key-controlled payload/deposit application with insertion, updates and termination and does not accept or require completion of this whole story. #209 has resumed planning and supervision; its remaining conformance work and the connected registry handoff remain open.

**Acceptance:** Verify the registry-mode epic acceptance and its cross-ticket contracts, including witness-rows from the released archive; a release alone does not close the epic.

**Dependencies:** [m1-preprod-close: Run the original registry and naming lifecycle on preprod](#m1-preprod-close)

**Next:** Keep #158/#178/#179 and wider registry acceptance as later distinct work; coordinate exact cross-ticket contracts without blocking Demo1 on the whole programme.

**Evidence:** [v0.7.0 published](https://github.com/lambdasistemi/singular/releases/tag/v0.7.0), [Shared driver draft PR #193](https://github.com/lambdasistemi/singular/pull/193), [Shared driver landed in PR #193](https://github.com/lambdasistemi/singular/pull/193), [Constitution 1.1.0 landed in PR #216](https://github.com/lambdasistemi/singular/pull/216)

### demo1-application-contract

**As Alice, I want to change arbitrary payload with my Cardano key while the token and original protected deposit stay locked until authorized termination, so that payload freedom cannot bypass authorization, custody or deposit release conditions.**

**Tracking:** Ticketed. Concrete encoding, approval/spending duties and reusable builders; model proofs alone do not satisfy this slice. [#310](https://github.com/lambdasistemi/singular/issues/310).

**Now — in-progress:** The corrected current-root consumer model/proofs/docs are accepted and landed through PR #312. The owner-authorized full implementation is active. T1 compiled validator repair d6a135f is independently REVIEW-APPROVED and owner-accepted only for exact-commit validator/component scope: F001 withdrawn as unreachable, F002 actual empty-hash refusal and F003 jointly accepted two-release batch with one-short refusal resolved. Clean-head Aiken 424/424 (application 64/64) and packaged identity/size/format/check/blueprint passed. T2 codec 6164be7 has separate bounded source/component acceptance. T3–T6 forward checkpoint 3ae4b55 is independently REVIEW-APPROVED and owner-accepted for bounded source/component behavior; F299-T6-001 is resolved in build-only controls with normal registry references, and clean-head cage-tests passed 339/339. The operator authorized an ordered merge-and-pause for the two foundation PRs. Split validator/codec [PR #316](https://github.com/lambdasistemi/singular/pull/316) exact head 382aece passed final independent review and 26 exact-head checks (two skipped), then merged to main as 17df0cf on 29 September. Builder [PR #317](https://github.com/lambdasistemi/singular/pull/317) is now ready at reviewed 848e22b, after bounded owner publication acceptance. Its historical adac455 integration/API failures are retained; the current exact-head remote CI is running, and merge requires its successful result plus the atomic guard. Forward repair 848e22b now has bounded independent source/package/API approval and closes F299-PR317-001; its exact clean-clone root CI exited 0, with the earlier worktree failure retained. The owner accepted and published the bounded builder/package/API cut; fresh exact-head remote CI and atomic merge guard remain open. E301’s owner and retained team have acknowledged resumption; unaccepted CLI WIP and partial journey evidence are preserved; the historical node-loss wait exceeded an hour despite its 300-second bound and remains unresolved. A separate fresh devnet fixture reports the requested timeout at 5ea5085; T7 successor1ede026, default-timeout coverage, intended cage refusals, integrated/archive acceptance and independent review remain open. Final integrated gates, builders, ordinary CLI and connected ledger acceptance remain open. E301 selected the existing Conformance unevaluated-fold path for the actual application’s duplicate/resurrection controls, preserving Lean’s accepted booking followed by refused fold. No early booking guard, frozen builder change or reject/retract feature is released. The author has acknowledged and applied A-004; actual paired control evidence remains pending. CLI integration is active in a separate lane at 28dc64d, preserving original 1ede026; its source-only A-004 backend applicability check passed without frozen builder or generic-semantics changes. No integrated acceptance is claimed.

**Acceptance:** Round-trip protected control versus arbitrary payload, pin applied/unapplied script identities and parameter counts, test authorized update/termination and intended script refusals with accepting controls, demonstrate same-identity burn/Terminal and original-deposit release on a connected development ledger.

**Dependencies:** [demo1-current-root-model: Bind application proofs and ledger to the current registry](#demo1-current-root-model)

**Next:** Complete fresh exact-head remote CI and atomic merge guard for PR #317. Complete T7 successor gates, duplicate/resurrection cage controls and current-main/archive integration; preserve unresolved original submission and preprod gaps.

**Evidence:** No completion evidence claimed.

### demo1-seed-publication

**As a registry operator, I want reference-script publication to use eligible alternative funding while preserving the seed chosen for the registry boot, so that preparation cannot consume the input that determines the registry identity.**

**Tracking:** Ticketed. Bounded reference-publication API and regression-test slice; full CLI and archive remain open. Existing draft PR #308 is still planning-only. [#299 preparation API slice](https://github.com/lambdasistemi/singular/issues/299).

**Now — landed:** The narrow boot-seed reference-publication API/test slice landed on main through PR #315 at merge commit c1532385. Its exact candidate had independent audit approval with no required findings, exact-head CI and merge guard before the owner merge. The real builder preserves a caller-selected seed while publishing scripts by consuming eligible alternative funding; component controls cover no eligible alternative, empty reservation and existing reference reuse. This landed enabler does not show that the CLI invokes it, boots a registry or completes a lifecycle.

**Acceptance:** Actual publication transaction consumes eligible alternative funding rather than the reserved boot seed; lack of an alternative refuses before submission. Empty reservation preserves existing funding behavior, and an existing matching reference is reused without submission. Execute a meaningful legacy-control regression, component/style/inventory checks and independent exact-head audit; require green CI and merge guard. Map the preserved input to subsequent boot identity derivation without claiming live boot or CLI wiring.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Consume the landed API in the separately authorized full application/CLI implementation, and verify its actual create/boot path there. Keep the full #299 ticket open until its connected acceptance.

**Evidence:** [Merged PR #315 — narrow seed-publication API/tests](https://github.com/lambdasistemi/singular/pull/315)

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `03524278a74d6acc435efeb5350f45c4f37a07688c2830bd7d36558bbc76cab8`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
