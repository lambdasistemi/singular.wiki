# On-chain Singular support for cardano-keri

Last reconciled: **2026-10-07T09:17:34.649Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/1).

As a KERI integrator, use the [current delivery roadmap](Project-roadmap) for the scope settled on 8 October: the first milestone contains only insertActive and updateTerminal, delivered through the existing Demo 1 and open-datum application. The five additional edges are now in the registry-extension milestone; naming/escrow and optional tooling have their own later milestones. [Preservation and restriction epic](https://github.com/lambdasistemi/singular/issues/507) records the remaining boundary work.

**Retained evidence register:** the detailed story states, owners and dependencies below are the 7 October snapshot, preserved without advancing or deleting evidence. They include historical foundations and outcomes now assigned to later milestones; they are not the new first-milestone completion checklist. The timestamp below reflects that evidence snapshot, not a claim of a fresh execution review. Current scope and issue placement are in the roadmap.

7 October: M1 and Demo 1 remain incomplete. Demo 1 work resumed; E209/#233 remains paused. Main 25c79a01 has successful CI, Registry and Conformance runs after the 6 October replay repairs and CI restructuring. Green covers the checks currently scheduled: ordinary refusal controls and several recovery scenarios remain absent or unresolved (#441/#449/#451). Alice and Bob must start in separate empty directories, using a chain-generated registry page and Koios, with no creator files. Public replay and Koios routing have landed; public fold inputs (#419), joining from the state token (#437), batch folding (#396), separate-actor evidence (#381) and narration (#416) remain in progress. Provider cleanup PR #460 is unmerged with three failed checks; local repair evidence does not replace hosted results. A coordinated breaking release, authorized new preprod registry and recorded two-terminal rehearsal remain ahead. v0.9.0 is the latest published release; #354 proposes v0.10.0. The 8 October review is a target, not a completion promise. Historical naming deliveries do not complete the wider registry, escrow or KERI outcomes.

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
    Agree the consumer boundary [planned] :consumer-contract, 2025-01-05, 1d
    Initialize one canonical registry [planned] :registry-bootstrap, 2025-01-05, 1d
    Use Singular from cardano-keri [planned] :consumer-conformance, 2025-01-12, 1d
    Run the project as a new joiner [landed] :done, joiner-onboarding, 2025-01-13, 1d
    Reject an empty processing attempt [planned] :reject-empty-processing, 2025-01-06, 1d
    Earn from processing batches [standing] :milestone, process-despite-hostile-spo, 2025-01-06, 0d
    Read the settled registry interface consistently across the site [planned] :registry-interface-docs, 2025-01-07, 1d
    Obtain ledger and trie state through an explicit backend interface [in-progress] :active, ledger-provider-interface, 2025-01-01, 1d
    Retrieve ledger data through one shared Koios client [in-progress] :active, koios-shared-client, 2025-01-02, 1d
    Rebuild registry tries from the full public transaction lineage [in-progress] :active, registry-lineage-replay, 2025-01-02, 1d
    section First release simulation stories
    Play a naming claim in the docs [delivered] :done, sim-claim, 2025-01-01, 1d
    Play address maintenance and pending withdrawal [delivered] :done, sim-maintenance, 2025-01-02, 1d
    Play recovery with the next key [delivered] :done, sim-recovery, 2025-01-03, 1d
    Play permanent naming retirement [delivered] :done, sim-retirement, 2025-01-04, 1d
    Obtain the verified simulator and contract release [delivered] :done, m1-simulation-release, 2025-01-06, 1d
    section On-chain naming application stories
    Claim an absent name [delivered] :done, claim-name, 2025-01-07, 1d
    Withdraw an unfulfilled claim [delivered] :done, withdraw-insert, 2025-01-07, 1d
    Set replace or clear a payment destination [delivered] :done, maintain-address, 2025-01-08, 1d
    Recover after losing the everyday key [delivered] :done, recover-control, 2025-01-09, 1d
    Retire personally or with a fixed quorum [delivered] :done, retire-name, 2025-01-10, 1d
    Distinguish pending retirement from permanent Over [delivered] :done, permanent-over, 2025-01-11, 1d
    Fold valid requests and restrict pending retraction [delivered] :done, permissionless-fold-repair, 2025-01-02, 1d
    Complete retirement after a missed processing window [planned] :retirement-completion-window, 2025-01-01, 1d
    section Assurance and reproducibility stories
    Coordinate foundational proof work [delivered] :done, generic-proof, 2025-01-01, 1d
    Reproduce and independently accept the on-chain artifact [delivered] :done, reproducible-onchain, 2025-01-13, 1d
    Maintain honest acceptance boundaries [standing] :milestone, scope-custody, 2025-01-01, 0d
    Obtain the copied source baseline [landed] :done, mpfs-source-baseline, 2025-01-01, 1d
    Match every Lean theorem to executable acceptance [superseded] :lean-acceptance, 2025-01-02, 1d
    Validate the released Aiken programs against Lean invariants [superseded] :compiled-invariants, 2025-01-02, 1d
    Every pull request is audited blind before it merges [standing] :milestone, commit-audit-gate, 2025-01-01, 0d
    Make existing tests fail for missing execution and wrong effects [landed] :done, test-quality, 2025-01-01, 1d
    Bind application proofs and ledger to the current registry [landed] :done, demo1-current-root-model, 2025-01-01, 1d
    Maintain all code under enforced format and lint checks [landed] :done, code-quality-272, 2025-01-01, 1d
    Derive conformance claims from actual interpreted receipts [blocked] :crit, conformance-209, 2025-01-01, 1d
    Keep CI fast while retaining every required recovery outcome [in-progress] :active, ci-coverage-and-recovery, 2025-01-01, 1d
    Make large modules maintainable without changing behavior [planned] :module-responsibility-refactor, 2025-01-01, 1d
    section Delivery scope
    Bound transaction and devnet support [standing] :milestone, offchain-decision, 2025-01-01, 0d
    section Deferred work outside this milestone
    Deferred Scalus experiment outside this milestone [blocked] :crit, scalus-feasibility, 2025-01-01, 1d
    Reuse common MPFS code in a possible later milestone [standing] :milestone, possible-factoring, 2025-01-01, 0d
    Reuse a persistent local index after correctness is established [planned] :persistent-index-later, 2025-01-01, 1d
    Bind node facts and index reads to the same block [planned] :named-point-node-view, 2025-01-01, 1d
    section Historical release and preprod evidence
    Release archive replays without a git checkout [delivered] :done, t91-archive-replay, 2025-01-01, 1d
    Fork absence proofs are accepted on chain [delivered] :done, t81-fork-absence, 2025-01-02, 1d
    External-node mode, joiner wallet and the onboarding runbook [landed] :done, t78-external-node, 2025-01-02, 1d
    Consumer resolution rows and measured limits [superseded] :t71-consumer-rows, 2025-01-02, 1d
    Run the original registry and naming lifecycle on preprod [delivered] :done, m1-preprod-close, 2025-01-05, 1d
    Upstream MPF v2.1.0 replaces the vendored lone-Fork patch [delivered] :done, t93-upstream-mpf, 2025-01-01, 1d
    Rename the registry MPFS is a different product [delivered] :done, t-rename-registry, 2025-01-03, 1d
    One persistent preprod deployment reference scripts and a canonical registry [landed] :done, t102-preprod-deployment, 2025-01-03, 1d
    The rename script re-runs cleanly on any branch [delivered] :done, t108-rename-script, 2025-01-04, 1d
    The representative NFT is computable from the name [delivered] :done, t-rep-name-from-spelling, 2025-01-04, 1d
    section Demo 1 and later application journeys
    Demo 1 key-controlled payload and protected deposit [in-progress] :active, demo1-minimal-preprod, 2025-01-04, 1d
    Locked for Alice the live demo of Name Your Address [blocked] :crit, demo-name-your-address, 2025-01-07, 1d
    Use registry states and witness tokens across applications [blocked] :crit, over-witness, 2025-01-06, 1d
    Keep Alice’s token and deposit at the application contract [blocked] :crit, demo1-application-contract, 2025-01-02, 1d
    Preserve the chosen boot seed when publishing reference scripts [landed] :done, demo1-seed-publication, 2025-01-01, 1d
    Operate one registry without sharing another actor’s files [in-progress] :active, public-history-actors, 2025-01-03, 1d
    Read the demo asset back through the local UTxO indexer [planned] :demo-indexer-readback, 2025-01-01, 1d
    Reach intended chain refusals through the negative command host [planned] :negative-command-host, 2025-01-04, 1d
    Record Alice and Bob operating the preprod application [blocked] :crit, two-player-preprod, 2025-01-04, 1d
    Let Bob fold Alice’s request from public data [in-progress] :active, public-fold-inputs, 2025-01-01, 1d
    Join from the registry page without creator files [in-progress] :active, join-from-state-token, 2025-01-01, 1d
    Settle concurrent bookings in one fold [in-progress] :active, fold-concurrent-requests, 2025-01-01, 1d
    See what a command is doing while it runs [in-progress] :active, command-narration, 2025-01-01, 1d
    Refuse insufficient publication funding before creating a registry [planned] :create-funding-preflight, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Consumer integration stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Agree the consumer boundary](#consumer-contract) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71) | planned | Singular M1 desk; original E17/E18 delivery lanes retired |
| [Initialize one canonical registry](#registry-bootstrap) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#24](https://github.com/lambdasistemi/singular/issues/24), [#69](https://github.com/lambdasistemi/singular/issues/69), [#80 registry conformance slice](https://github.com/lambdasistemi/singular/issues/80) | planned | Singular M1 desk; original E17/E18 delivery lanes retired |
| [Use Singular from cardano-keri](#consumer-conformance) | outcome | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#18](https://github.com/lambdasistemi/singular/issues/18), [#63](https://github.com/lambdasistemi/singular/issues/63), [#68](https://github.com/lambdasistemi/singular/issues/68), [#69](https://github.com/lambdasistemi/singular/issues/69), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#81](https://github.com/lambdasistemi/singular/issues/81), [#80](https://github.com/lambdasistemi/singular/issues/80) | planned | Singular M1 desk; original E17/E18 delivery lanes retired |
| [Run the project as a new joiner](#joiner-onboarding) | enabler | Ticketed — [#78](https://github.com/lambdasistemi/singular/issues/78) | landed | Singular M1 desk; original onboarding lane retired |
| [Reject an empty processing attempt](#reject-empty-processing) | outcome | Ticketed — [#17 on-chain implementation](https://github.com/lambdasistemi/singular/issues/17), [#18 consumer conformance](https://github.com/lambdasistemi/singular/issues/18) | planned | Singular M1 desk; no current implementation commission |
| [Earn from processing batches](#process-despite-hostile-spo) | outcome | Standing obligation | standing | Milestone owner; existing batching and payment requirements in epics #17 and #18 |
| [Read the settled registry interface consistently across the site](#registry-interface-docs) | product | Ticketed — [#159](https://github.com/lambdasistemi/singular/issues/159), [#162](https://github.com/lambdasistemi/singular/issues/162) | planned | Singular M1 desk |
| [Obtain ledger and trie state through an explicit backend interface](#ledger-provider-interface) | enabler | Ticketed — [#383](https://github.com/lambdasistemi/singular/issues/383), [#413](https://github.com/lambdasistemi/singular/issues/413), [#361](https://github.com/lambdasistemi/singular/issues/361) | in-progress | E371 / ticket #383 |
| [Retrieve ledger data through one shared Koios client](#koios-shared-client) | enabler | Ticketed — [#389](https://github.com/lambdasistemi/singular/issues/389) | in-progress | E371 / ticket #389 |
| [Rebuild registry tries from the full public transaction lineage](#registry-lineage-replay) | enabler | Ticketed — [#381](https://github.com/lambdasistemi/singular/issues/381), [#441](https://github.com/lambdasistemi/singular/issues/441), [#451](https://github.com/lambdasistemi/singular/issues/451) | in-progress | E371 / ticket #381 |

<a id="consumer-contract"></a>

### Agree the consumer boundary

**As a cardano-keri maintainer, I want an exact Singular on-chain interface and required transaction shapes, so that consumer readiness has an executable shared contract.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#18](https://github.com/lambdasistemi/singular/issues/18), [#24](https://github.com/lambdasistemi/singular/issues/24), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — planned:** The original E17/E18 tickets are closed and their accepted releases are recorded in the historical artifact and preprod stories. The old in-flight candidate, trunk-CI and tagged-download instructions are superseded. Their compiler-origin/custody and consumer-correspondence limits are retained as historical evidence; they do not establish acceptance of the current registry-mode or KERI consumer. No implementation lane is active for this wider consumer requirement.

**Acceptance:** Bind script/policy identities, datum and redeemer encodings, inputs/outputs, executing witnesses, generic operations actually required by cardano-keri, and rejection cases to a coordinated versioned consumer contract. Missing details remain named decisions. Epic release obligation: a versioned, installable executable contract/model scenario package with the agreed consumer interface, canonical construction and encoding specifications, positive/negative scenarios, proof and gate evidence and replay instructions. An integrator obtains this release, runs its contract/scenario entry point and observes accepted transaction shapes and rejected substitutions against the frozen interface. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [Play permanent naming retirement](#sim-retirement)

**Next:** Bind any future consumer acceptance to the current model, compiled artifact and conformance receipts through a separately commissioned lane. Do not resume a retired E17/E18 seat from this historical record.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [E17 CI-receipt-isolation head cd40fe5](https://github.com/lambdasistemi/singular/commit/cd40fe59cacf782287a89f3b0b2e5afe1e2571bf), [E17 portable inventory-gate head 2321e1b](https://github.com/lambdasistemi/singular/commit/2321e1bbe8e45ca5b07404c8452101cb3a120e68), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498), [E17 merged trunk commit 9c4dee1](https://github.com/lambdasistemi/singular/commit/9c4dee155f8463924fc4e58b6c087e56f9b022c2), [E17 exact-trunk CI run 34782614764](https://github.com/lambdasistemi/singular/actions/runs/34782614764)

<a id="registry-bootstrap"></a>

### Initialize one canonical registry

**As an application operator, I want one canonical registry for my application, so that uniqueness has a concrete ledger boundary.**

**Tracking:** Ticketed. Preserves the full canonical-registry outcome across the original delivery tickets and the ongoing #80 conformance slice. Closed component tickets do not establish authentic registry association. [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#24](https://github.com/lambdasistemi/singular/issues/24), [#69](https://github.com/lambdasistemi/singular/issues/69), [#80 registry conformance slice](https://github.com/lambdasistemi/singular/issues/80).

**Now — planned:** The original E17/E18 tickets are closed and their accepted releases are recorded in the historical artifact and preprod stories. The old in-flight candidate, trunk-CI and tagged-download instructions are superseded. Their compiler-origin/custody and consumer-correspondence limits are retained as historical evidence; they do not establish acceptance of the current registry-mode or KERI consumer. No implementation lane is active for this wider consumer requirement.

**Acceptance:** Executable evidence establishes canonical bootstrap and one initialization, not merely deterministic policy identity; script bindings, authentic root and representative NFT custody are specified and later implemented.

**Dependencies:** [Play permanent naming retirement](#sim-retirement)

**Next:** Bind any future consumer acceptance to the current model, compiled artifact and conformance receipts through a separately commissioned lane. Do not resume a retired E17/E18 seat from this historical record.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0)

<a id="consumer-conformance"></a>

### Use Singular from cardano-keri

**As a cardano-keri maintainer, I want implemented on-chain policies and contracts matching the agreed consumer boundary, so that my application can rely on Singular.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#18](https://github.com/lambdasistemi/singular/issues/18), [#63](https://github.com/lambdasistemi/singular/issues/63), [#68](https://github.com/lambdasistemi/singular/issues/68), [#69](https://github.com/lambdasistemi/singular/issues/69), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#81](https://github.com/lambdasistemi/singular/issues/81), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — planned:** The original E17/E18 tickets are closed and their accepted releases are recorded in the historical artifact and preprod stories. The old in-flight candidate, trunk-CI and tagged-download instructions are superseded. Their compiler-origin/custody and consumer-correspondence limits are retained as historical evidence; they do not establish acceptance of the current registry-mode or KERI consumer. No implementation lane is active for this wider consumer requirement.

**Acceptance:** Reproducible compiled on-chain evidence exercises the exact agreed consumer transaction shapes and attributable negative controls; an independent review confirms compatibility. A naming demo or model simulation alone is insufficient.

**Dependencies:** [Agree the consumer boundary](#consumer-contract); [Initialize one canonical registry](#registry-bootstrap); [Distinguish pending retirement from permanent Over](#permanent-over)

**Next:** Bind any future consumer acceptance to the current model, compiled artifact and conformance receipts through a separately commissioned lane. Do not resume a retired E17/E18 seat from this historical record.

**Evidence:** [Merged PR #64](https://github.com/lambdasistemi/singular/pull/64), [Merged PR #72](https://github.com/lambdasistemi/singular/pull/72), [Merged PR #75](https://github.com/lambdasistemi/singular/pull/75), [Merged Fork investigation instruments; absence repair remains open](https://github.com/lambdasistemi/singular/pull/82), [Merged PR88: bounded consumer execution/reporting; full conformance still open](https://github.com/lambdasistemi/singular/pull/88), [Merged PR89: corrected correspondence dispositions](https://github.com/lambdasistemi/singular/pull/89), [E17 exact-head Conformance run 34757456498](https://github.com/lambdasistemi/singular/actions/runs/34757456498), [E17 merged trunk commit 9c4dee1](https://github.com/lambdasistemi/singular/commit/9c4dee155f8463924fc4e58b6c087e56f9b022c2), [E17 exact-trunk CI run 34782614764](https://github.com/lambdasistemi/singular/actions/runs/34782614764)

<a id="joiner-onboarding"></a>

### Run the project as a new joiner

**As a new project contributor, I want to obtain the release and follow a working node and wallet runbook, so that joining requires reproducible commands and functioning journeys.**

**Tracking:** Ticketed. Required M1 outcome; remains open until the stated acceptance evidence exists. [#78](https://github.com/lambdasistemi/singular/issues/78).

**Now — landed:** External-node mode, joiner wallet and the onboarding runbook are ticket #78, third in the M1 finish order. Unblocked by the re-scope: no canonical-identity ruling is required for the runner mode; the deployment manifest is written by the preprod close from real values.

**Acceptance:** A joiner obtains the exact artifact and follows documented transaction, wallet and node instructions through the real required journey; any public-network use follows explicit operational scope.

**Dependencies:** [Use Singular from cardano-keri](#consumer-conformance); [Match every Lean theorem to executable acceptance](#lean-acceptance)

**Next:** Preserve the landed onboarding evidence and the original preprod closeout; any current artifact replay needs revision-bound checks.

**Evidence:** [PR #101 (docs/consumer-onboarding.md, external-node mode)](https://github.com/lambdasistemi/singular/pull/101)

<a id="reject-empty-processing"></a>

### Reject an empty processing attempt

**As an application user, I want empty processing attempts rejected, so that success requires processing at least one request.**

**Tracking:** Ticketed. Approved by the stakeholder on 2026-09-12; tracked through the existing epics and CG11. [#17 on-chain implementation](https://github.com/lambdasistemi/singular/issues/17), [#18 consumer conformance](https://github.com/lambdasistemi/singular/issues/18).

**Now — planned:** The earlier E17/E18 candidate review is historical. Its mixed, all-rejected, zero-net and funded-custody cases remain required limits for any current compiled-program acceptance; no active review is claimed here. Ticket closure and later source landings do not by themselves discharge this broader evidence statement.

**Acceptance:** Given a valid registry, when a fold processes no requests, it is refused and the registry remains unchanged. Valid nonempty processing still works, including a legitimate zero token net. Verify the revised Lean statement, both implementation layers, and compiled behavior with discriminating controls.

**Dependencies:** [Agree the consumer boundary](#consumer-contract)

**Next:** Rebind the intended empty/unmatched-action refusals and accepting controls to the current model and actual compiled programs before claiming current coverage.

**Evidence:** No completion evidence claimed.

<a id="process-despite-hostile-spo"></a>

### Earn from processing batches

**As an SPO, I want earn from processing useful batches, so that processing requests has an economic incentive.**

**Tracking:** Standing obligation. Stakeholder accepted the SPO selection assumption. Expanded starvation and takeover verification is outside M1 acceptance.

**Now — standing:** SPOs retain selection and inclusion power. The stakeholder accepts reliance on existing batch earnings as an incentive; fairness and eventual inclusion are not claimed. The expanded starvation assessment is no longer required for M1. Existing timing, payment, refund and recovery correctness still apply.

**Acceptance:** Preserve the existing batch payment requirements and the accepted selection assumption. Expanded starvation assessment and universal profitability are not M1 acceptance criteria.

**Dependencies:** [Agree the consumer boundary](#consumer-contract)

**Next:** Focus delivery on correct processing, authentic registry association and promised payments; preserve any diagnostic evidence without expanding the starvation campaign.

**Evidence:** No completion evidence claimed.

<a id="registry-interface-docs"></a>

### Read the settled registry interface consistently across the site

**As an application integrator, I want current registry interface documentation, so that consumer code follows the implemented contract.**

**Tracking:** Ticketed. Open interface-page and site-alignment work. [#159](https://github.com/lambdasistemi/singular/issues/159), [#162](https://github.com/lambdasistemi/singular/issues/162).

**Now — planned:** Both documentation tickets remain open; no active delivery lane was found in recovery.

**Acceptance:** The interface page and site agree with the settled registry model and accepted implementation.

**Dependencies:** [Use registry states and witness tokens across applications](#over-witness)

**Next:** Keep the documentation work mapped and obtain its owning lane when it is scheduled.

**Evidence:** No completion evidence claimed.

<a id="ledger-provider-interface"></a>

### Obtain ledger and trie state through an explicit backend interface

**As a Singular operator, I want obtain ledger and trie state through an explicit backend interface, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Merged interface enablers and an unmerged cleanup candidate; evidence and model/consumer holds retain separate ownership. [#383](https://github.com/lambdasistemi/singular/issues/383), [#413](https://github.com/lambdasistemi/singular/issues/413), [#361](https://github.com/lambdasistemi/singular/issues/361).

**Now — in-progress:** Interface, local evaluation/time and Koios-routing slices are merged. Cleanup and evidence-preservation PR #460 remains unmerged at 6de04fb9, with three failed Registry checks: bounded journey, node/boot/insert/config and the E2E aggregate. Subsequent bounded local checks are reported passing on separate retained source; they do not make the published PR green. Original atomic/node/indexer requirements and complete product acceptance remain held; #413 receipt evidence and #361 refund correspondence stay open.

**Acceptance:** Backend-neutral ledger/TrieState operations expose registry identity, declared view/point, usable state/proofs, root and explicit refusal/coverage. Keep verification/witness types separate; Demo1 is unverified and unbound.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Complete the existing owner’s bounded confirmation/provider repair and acceptance work; publish a reviewed candidate with exact-head CI and retain uncovered requirements.

**Evidence:** [PR #390](https://github.com/lambdasistemi/singular/pull/390), [PR #402](https://github.com/lambdasistemi/singular/pull/402), [PR #410](https://github.com/lambdasistemi/singular/pull/410), [PR #460](https://github.com/lambdasistemi/singular/pull/460)

<a id="koios-shared-client"></a>

### Retrieve ledger data through one shared Koios client

**As a Singular operator, I want retrieve ledger data through one shared Koios client, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#389](https://github.com/lambdasistemi/singular/issues/389).

**Now — in-progress:** The shared HTTP/wire client landed in #392, followed by command provider routing in #410. Attach-window repair #434 is also merged. Issue #389 remains open: current public-provider smoke evidence and the final interface/receipt obligations are not inferred from those source landings.

**Acceptance:** The shared client exposes the declared Koios wire contract, explicit errors and required live provider operations with bounded evidence.

**Dependencies:** [Obtain ledger and trie state through an explicit backend interface](#ledger-provider-interface)

**Next:** Retain the merged client and obtain the remaining candidate-bound read-only provider evidence through its owner.

**Evidence:** [PR #392](https://github.com/lambdasistemi/singular/pull/392), [PR #410](https://github.com/lambdasistemi/singular/pull/410), [PR #434](https://github.com/lambdasistemi/singular/pull/434)

<a id="registry-lineage-replay"></a>

### Rebuild registry tries from the full public transaction lineage

**As a Singular operator, I want rebuild registry tries from the full public transaction lineage, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Merged replay foundation; separate-actor and recovery acceptance remains open. [#381](https://github.com/lambdasistemi/singular/issues/381), [#441](https://github.com/lambdasistemi/singular/issues/441), [#451](https://github.com/lambdasistemi/singular/issues/451).

**Now — in-progress:** The reconstruction backend (#391) and command use of public replay (#411) are merged. The fold-control regression is repaired by #440. Separate-terminal PR #433 remains draft and red on its historical head. The old local-proof refusal witness is still uncovered (#441); the cross-wallet recovery defect is open (#451). A restored archive pass does not close those requirements.

**Acceptance:** Start at creation, decode transactions and spent request data, preserve action ordering, apply accepted actions only and check creation/every-fold roots. Missing, forked or inconsistent history refuses explicitly.

**Dependencies:** [Obtain ledger and trie state through an explicit backend interface](#ledger-provider-interface)

**Next:** Complete the separate-actor controls after public fold inputs and joining are available; resolve the obsolete witness and prove the cross-wallet recovery scenario reaches its intended boundary.

**Evidence:** [PR #391](https://github.com/lambdasistemi/singular/pull/391), [PR #411](https://github.com/lambdasistemi/singular/pull/411), [PR #440](https://github.com/lambdasistemi/singular/pull/440), [PR #433](https://github.com/lambdasistemi/singular/pull/433)

## First release simulation stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Play a naming claim in the docs](#sim-claim) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#20](https://github.com/lambdasistemi/singular/issues/20), [PR #27](https://github.com/lambdasistemi/singular/pull/27) | delivered | Epic #15 owner; accepted by milestone owner |
| [Play address maintenance and pending withdrawal](#sim-maintenance) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#21](https://github.com/lambdasistemi/singular/issues/21) | delivered | Epic #15 owner; accepted by milestone owner |
| [Play recovery with the next key](#sim-recovery) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#22](https://github.com/lambdasistemi/singular/issues/22) | delivered | Epic #15 owner; accepted by milestone owner |
| [Play permanent naming retirement](#sim-retirement) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#23](https://github.com/lambdasistemi/singular/issues/23) | delivered | Epic #15 owner; accepted by milestone owner |
| [Obtain the verified simulator and contract release](#m1-simulation-release) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#25](https://github.com/lambdasistemi/singular/issues/25) | delivered | Epic #15 owner; accepted by milestone owner |

<a id="sim-claim"></a>

### Play a naming claim in the docs

**As a Singular developer or reviewer, I want to submit and fold a naming claim, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#20](https://github.com/lambdasistemi/singular/issues/20), [PR #27](https://github.com/lambdasistemi/singular/pull/27).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Show pending versus registered state, claim uniqueness at fold and duplicate refusal. Enforce naming Delete/reuse refusal in transitions. Distinguish the generic simulator. Publish a candidate-bound docs preview.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

<a id="sim-maintenance"></a>

### Play address maintenance and pending withdrawal

**As a Singular developer or reviewer, I want to change a payment destination and withdraw an unfulfilled claim, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#21](https://github.com/lambdasistemi/singular/issues/21).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Set, replace and clear the optional destination without changing control or registry membership. Model exact authorized withdrawal and settled refund rules; reject unauthorized actions.

**Dependencies:** [Play a naming claim in the docs](#sim-claim)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

<a id="sim-recovery"></a>

### Play recovery with the next key

**As a Singular developer or reviewer, I want to recover control using the precommitted next address, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#22](https://github.com/lambdasistemi/singular/issues/22).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Require the revealed committed next address and its payment key, preserve the NFT and install a fresh commitment. Reject wrong keys and replay.

**Dependencies:** [Play address maintenance and pending withdrawal](#sim-maintenance)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

<a id="sim-retirement"></a>

### Play permanent naming retirement

**As a Singular developer or reviewer, I want to retire with the current controller or fixed quorum, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#23](https://github.com/lambdasistemi/singular/issues/23).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Show irreversible pending retirement and completed Over. Reject withdrawal, insufficient quorum, quorum redirection and name reuse.

**Dependencies:** [Play recovery with the next key](#sim-recovery)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

<a id="m1-simulation-release"></a>

### Obtain the verified simulator and contract release

**As a Singular developer or reviewer, I want one retrievable first release containing playable naming and consumer scenarios with frozen model/contracts, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Delivered and verified in the accepted v0.2.0 design/simulator release. [#15](https://github.com/lambdasistemi/singular/issues/15), [#25](https://github.com/lambdasistemi/singular/issues/25).

**Now — delivered:** Delivered in v0.2.0. The released simulator and artifact-only replay cover this journey and its refusal cases; 44 lifecycle cases execute. This is design evidence, not compiled naming-ledger acceptance.

**Acceptance:** Publish the actual naming-specific simulator in docs, with frozen model/contracts, gate evidence, replay instructions, identities and resolved operator play findings. A browser model is not ledger implementation acceptance.

**Dependencies:** [Play permanent naming retirement](#sim-retirement); [Agree the consumer boundary](#consumer-contract); [Initialize one canonical registry](#registry-bootstrap); [Coordinate foundational proof work](#generic-proof)

**Next:** Preserve this journey when successor epics extend the implementation.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0), [Play the released naming lifecycle](https://lambdasistemi.github.io/singular/simulator/lifecycle-view.html)

## On-chain naming application stories

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Claim an absent name](#claim-name) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Withdraw an unfulfilled claim](#withdraw-insert) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Set replace or clear a payment destination](#maintain-address) | product | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Recover after losing the everyday key](#recover-control) | product | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Retire personally or with a fixed quorum](#retire-name) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Distinguish pending retirement from permanent Over](#permanent-over) | product | Ticketed — [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71) | delivered | Singular M1 desk; original E17/E18 authors retained as historical provenance |
| [Fold valid requests and restrict pending retraction](#permissionless-fold-repair) | enabler | Ticketed — [#79](https://github.com/lambdasistemi/singular/issues/79) | delivered | Singular M1 desk; original E17 delivery retired |
| [Complete retirement after a missed processing window](#retirement-completion-window) | product | Ticketed — [#130](https://github.com/lambdasistemi/singular/issues/130) | planned | Singular M1 desk |

<a id="claim-name"></a>

### Claim an absent name

**As a naming test user, I want to claim alice when Insert folds and the name is absent, so that the registry grants one unique representative.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Historical delivery: absent-name claim was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Certified permitted construction, exact initial application checkpoint and representative NFT output, permissionless fold and duplicate rejection are exercised on-chain. Certification attests neither identity nor spelling entitlement nor payment destination ownership. Approval reserves no name. Epic release obligation: a versioned on-chain script/policy and contract bundle with test-only transaction construction and replay support for certified claim, permissionless fold, authenticated application state, authorized unfulfilled Insert withdrawal and optional address set/replace/clear. An integrator obtains this release and runs the bounded claim/maintenance journey: claim an absent name, reject a duplicate, observe the exact NFT/checkpoint, maintain its optional destination and exercise the settled withdrawal/refund behavior. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [Agree the consumer boundary](#consumer-contract); [Initialize one canonical registry](#registry-bootstrap); [Obtain the verified simulator and contract release](#m1-simulation-release); [Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="withdraw-insert"></a>

### Withdraw an unfulfilled claim

**As a naming test user, I want an authorized withdrawal of an unfulfilled Insert, so that the settled refund contract is enforced.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Historical delivery: unfulfilled claim withdrawal was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Settle refund recipients, values and fees before implementation; observe authorized withdrawal and rejection of unauthorized withdrawal. Completion-only retirement requests remain non-withdrawable.

**Dependencies:** [Agree the consumer boundary](#consumer-contract); [Obtain the verified simulator and contract release](#m1-simulation-release)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="maintain-address"></a>

### Set replace or clear a payment destination

**As a current controller, I want zero or one payment destination in the application checkpoint, so that payment association stays separate from control.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#17](https://github.com/lambdasistemi/singular/issues/17), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — delivered:** Historical delivery: payment-destination maintenance was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Set, replace and clear require current-controller authorization; NFT and recovery fields are preserved; registry is not mutated. A test harness authenticates checkpoint/NFT/registry bindings. No resolver service or wallet product is promised.

**Dependencies:** [Claim an absent name](#claim-name)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="recover-control"></a>

### Recover after losing the everyday key

**As a naming test user, I want to reveal the next committed control address and authorize with its payment key, so that I rotate control without the old controller signature.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#15](https://github.com/lambdasistemi/singular/issues/15), [#17](https://github.com/lambdasistemi/singular/issues/17), [#62](https://github.com/lambdasistemi/singular/issues/62), [#77](https://github.com/lambdasistemi/singular/issues/77), [#80](https://github.com/lambdasistemi/singular/issues/80).

**Now — delivered:** Historical delivery: next-key recovery was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Settle hash and canonical encoding; reveal committed key-controlled address, verify its payment-key authorization, preserve representative NFT and install a fresh next commitment. Wrong key, replay and unauthorized changes fail. Public master xpub plus index is not adopted.

**Dependencies:** [Set replace or clear a payment destination](#maintain-address)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="retire-name"></a>

### Retire personally or with a fixed quorum

**As a current controller or fixed retirement quorum, I want permanent retirement authorized by either route, so that a name can cease permanently without takeover power.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#66](https://github.com/lambdasistemi/singular/issues/66), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Historical delivery: personal or quorum retirement was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Current controller OR fixed-at-registration threshold of public keys authorizes irrevocable representative custody in a completion-only Singular request. Subsequent permissionless fold burns the NFT and marks Over. Insufficient quorum and quorum-only redirection fail. No receiving-script execution is presumed when creating an output. Epic release obligation: a versioned extension of the claim/maintenance on-chain bundle and test-only fixtures covering precommitted control rotation, current-controller OR fixed-quorum permanent retirement, pending custody and completed Over. An integrator starts with a claimed name from the previous release, recovers after losing the everyday key, retires through either authorized route, and observes the permanent refusal of resolution/re-registration after Over. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration.

**Dependencies:** [Recover after losing the everyday key](#recover-control)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="permanent-over"></a>

### Distinguish pending retirement from permanent Over

**As a naming test observer, I want authenticated absent active pending and Over states, so that retired names never resolve or become registrable again.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#17](https://github.com/lambdasistemi/singular/issues/17), [#18](https://github.com/lambdasistemi/singular/issues/18), [#74](https://github.com/lambdasistemi/singular/issues/74), [#77](https://github.com/lambdasistemi/singular/issues/77), [#79](https://github.com/lambdasistemi/singular/issues/79), [#71](https://github.com/lambdasistemi/singular/issues/71).

**Now — delivered:** Historical delivery: permanent Over and no reuse was released in v0.4.0 on 13 September, with the original downloaded-archive/devnet evidence recorded here. The older pre-release candidate and running-CI notes are superseded by that delivery. This establishes the original naming revision only; the later registry-mode, ordered-name escrow and current independent-actor requirements remain separate.

**Acceptance:** Executable on-chain scenarios reject retirement withdrawal, release, reuse, replay and forbidden redirection; distinguish pending custody from completed Over. Naming excludes Delete without removing generic consumer-required behavior. The protocol verifies authorization, not death or inactivity, and cannot stop payment to a separately saved raw address.

**Dependencies:** [Retire personally or with a fixed quorum](#retire-name)

**Next:** Delivered in v0.4.0 on a devnet. Preprod execution belongs to the M1 close story (m1-preprod-close).

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #90 connected claim, recovery and permanent retirement journey](https://github.com/lambdasistemi/singular/pull/90)

<a id="permissionless-fold-repair"></a>

### Fold valid requests and restrict pending retraction

**As a registry participant, I want to fold valid requests without any registry-owner authorization and retract only eligible pending Inserts, so that the implementation honors the five Lean fold conditions.**

**Tracking:** Ticketed. #79 closed after the bounded Modify/retraction repair; residual registry ownership is separately outstanding under active epics #17 and #18. [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — delivered:** Landed in PR #85; #79 is closed. The bounded acceptance checks and CI passed, and three mutations of the repaired behavior were rejected. Valid processing no longer needs the registry owner, and only Insert requests can retract. A later real-node control also passed. This landing does not establish that every registry path is ownerless; remaining authority and final integration checks stay required.

**Acceptance:** Valid owner-unsigned Modify succeeds; all other modeled conditions remain enforced; Insert retraction succeeds and Update/Delete retraction refuses; provenance and compiled identities match.

**Dependencies:** [Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Retain the original accepted fold/retraction evidence. Current generic registry and consumer requirements are tracked separately under #154 and #209.

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [PR #85 permissionless folding and insert-only retraction](https://github.com/lambdasistemi/singular/pull/85)

<a id="retirement-completion-window"></a>

### Complete retirement after a missed processing window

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
| [Coordinate foundational proof work](#generic-proof) | enabler | Ticketed — [#15](https://github.com/lambdasistemi/singular/issues/15), [#10 existing operator-owned foundation](https://github.com/lambdasistemi/singular/issues/10), [#24](https://github.com/lambdasistemi/singular/issues/24) | delivered | paolino, existing operator-owned issue10 |
| [Reproduce and independently accept the on-chain artifact](#reproducible-onchain) | outcome | Ticketed — [#18](https://github.com/lambdasistemi/singular/issues/18), [#17](https://github.com/lambdasistemi/singular/issues/17), [#68](https://github.com/lambdasistemi/singular/issues/68), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#78](https://github.com/lambdasistemi/singular/issues/78), [#80](https://github.com/lambdasistemi/singular/issues/80), [#81](https://github.com/lambdasistemi/singular/issues/81), [#87](https://github.com/lambdasistemi/singular/issues/87) | delivered | Epic #18 owner (Claude Opus) with epic #17 artifact producer |
| [Maintain honest acceptance boundaries](#scope-custody) | operation | Standing obligation | standing | Singular milestone owner |
| [Obtain the copied source baseline](#mpfs-source-baseline) | enabler | Ticketed — [#16](https://github.com/lambdasistemi/singular/issues/16), [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31), [#34](https://github.com/lambdasistemi/singular/issues/34), [#37](https://github.com/lambdasistemi/singular/issues/37), [#39](https://github.com/lambdasistemi/singular/issues/39), [#41](https://github.com/lambdasistemi/singular/issues/41), [#43](https://github.com/lambdasistemi/singular/issues/43), [#79](https://github.com/lambdasistemi/singular/issues/79) | landed | Singular M1 desk; original E16/E17 source delivery retired |
| [Match every Lean theorem to executable acceptance](#lean-acceptance) | enabler | Ticketed — [#80](https://github.com/lambdasistemi/singular/issues/80), [#87](https://github.com/lambdasistemi/singular/issues/87) | superseded | Epic #18 owner (Claude Opus) |
| [Validate the released Aiken programs against Lean invariants](#compiled-invariants) | enabler | Ticketed — [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18) | superseded | Epic #18 owner (Claude Opus); epic #17 supplies repaired artifacts; milestone owner reviews gates |
| [Every pull request is audited blind before it merges](#commit-audit-gate) | operation | Standing obligation | standing | Singular M1 desk; independent audit ownership stays with each commissioned lane |
| [Make existing tests fail for missing execution and wrong effects](#test-quality) | enabler | Ticketed — [#199](https://github.com/lambdasistemi/singular/issues/199), [#196](https://github.com/lambdasistemi/singular/issues/196), [#197](https://github.com/lambdasistemi/singular/issues/197), [#198](https://github.com/lambdasistemi/singular/issues/198), [#205](https://github.com/lambdasistemi/singular/issues/205) | landed | Epic #199 owner |
| [Bind application proofs and ledger to the current registry](#demo1-current-root-model) | enabler | Ticketed — [#310](https://github.com/lambdasistemi/singular/issues/310), [#304](https://github.com/lambdasistemi/singular/issues/304), [#288](https://github.com/lambdasistemi/singular/issues/288) | landed | Epic #301 owner |
| [Maintain all code under enforced format and lint checks](#code-quality-272) | enabler | Ticketed — [#272](https://github.com/lambdasistemi/singular/issues/272), [#278](https://github.com/lambdasistemi/singular/issues/278) | landed | Epic #272 owner |
| [Derive conformance claims from actual interpreted receipts](#conformance-209) | enabler | Ticketed — [#209](https://github.com/lambdasistemi/singular/issues/209), [#281](https://github.com/lambdasistemi/singular/issues/281), [#280](https://github.com/lambdasistemi/singular/issues/280), [#287](https://github.com/lambdasistemi/singular/issues/287), [#232](https://github.com/lambdasistemi/singular/issues/232), [#233](https://github.com/lambdasistemi/singular/issues/233), [#224](https://github.com/lambdasistemi/singular/issues/224), [#230](https://github.com/lambdasistemi/singular/issues/230), [#231](https://github.com/lambdasistemi/singular/issues/231), [#225](https://github.com/lambdasistemi/singular/issues/225), [#291](https://github.com/lambdasistemi/singular/issues/291), [#288](https://github.com/lambdasistemi/singular/issues/288), [#304](https://github.com/lambdasistemi/singular/issues/304), [#385](https://github.com/lambdasistemi/singular/issues/385) | blocked | Epic #209 owner |
| [Keep CI fast while retaining every required recovery outcome](#ci-coverage-and-recovery) | operation | Ticketed — [#441](https://github.com/lambdasistemi/singular/issues/441), [#442](https://github.com/lambdasistemi/singular/issues/442), [#449](https://github.com/lambdasistemi/singular/issues/449), [#451](https://github.com/lambdasistemi/singular/issues/451) | in-progress | M1 delivery owner |
| [Make large modules maintainable without changing behavior](#module-responsibility-refactor) | enabler | Ticketed — [#432](https://github.com/lambdasistemi/singular/issues/432), [#423](https://github.com/lambdasistemi/singular/issues/423), [#424](https://github.com/lambdasistemi/singular/issues/424), [#425](https://github.com/lambdasistemi/singular/issues/425), [#426](https://github.com/lambdasistemi/singular/issues/426), [#427](https://github.com/lambdasistemi/singular/issues/427), [#428](https://github.com/lambdasistemi/singular/issues/428), [#429](https://github.com/lambdasistemi/singular/issues/429), [#430](https://github.com/lambdasistemi/singular/issues/430), [#431](https://github.com/lambdasistemi/singular/issues/431) | planned | M1 delivery owner |

<a id="generic-proof"></a>

### Coordinate foundational proof work

**As the operator owning existing Lean work, I want existing generic proofs to retain their scope and owner, so that new naming and consumer proof obligations stay distinct.**

**Tracking:** Ticketed. Existing operator-owned #10 remains separate; #24 coordinates concrete scope without taking it over. [#15](https://github.com/lambdasistemi/singular/issues/15), [#10 existing operator-owned foundation](https://github.com/lambdasistemi/singular/issues/10), [#24](https://github.com/lambdasistemi/singular/issues/24).

**Now — delivered:** The preserved generic foundation has 41 exact proved identities in the published pinned replay, separate from the 17 naming, 43 lifecycle and 8 wire identities.

**Acceptance:** Refresh issue10 metadata and coordinate new model/theorem scope explicitly; issue closure and merged statements do not establish accepted proof. No duplicate proof lane is commissioned.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve these existing proofs without reopening operator-owned #10.

**Evidence:** [Accepted v0.2.0 release and downloadable replay package](https://github.com/lambdasistemi/singular/releases/tag/v0.2.0)

<a id="reproducible-onchain"></a>

### Reproduce and independently accept the on-chain artifact

**As an on-chain integrator, I want installable scripts policies contract material and test fixtures, so that I can reproduce the consumer and naming checks.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. The new packaging repair is unticketed within epic17 acceptance; epic17 owns the two assembly/checking files temporarily and integrates the fix. [#18](https://github.com/lambdasistemi/singular/issues/18), [#17](https://github.com/lambdasistemi/singular/issues/17), [#68](https://github.com/lambdasistemi/singular/issues/68), [#70](https://github.com/lambdasistemi/singular/issues/70), [#71](https://github.com/lambdasistemi/singular/issues/71), [#78](https://github.com/lambdasistemi/singular/issues/78), [#80](https://github.com/lambdasistemi/singular/issues/80), [#81](https://github.com/lambdasistemi/singular/issues/81), [#87](https://github.com/lambdasistemi/singular/issues/87).

**Now — delivered:** Delivered: v0.5.0 is pipeline-built, verifies against its published checksums and identities, and every runner replays from the downloaded archive with no environment override (register-rows reads RELEASE-COMMIT). #17 closed 2026-09-14.

**Acceptance:** Publish reproducible on-chain artifacts through an explicit usable CI/release path; bind exact candidate, commands and measured resource limits; independent outcome review covers consumer compatibility and naming negative cases. Test-only transaction fixtures are verification support. Browser/model simulation is illustrative only. No release or implementation is claimed by setup. Epic release obligation: the consolidated, installable on-chain release with exact cardano-keri consumer-contract bindings, reproducible conformance fixtures, the bounded naming journey, measured limits and independent outcome-review evidence. A cardano-keri integrator obtains the release and reproduces the exact agreed consumer transaction shapes and rejection cases, plus the complete bounded naming contract demonstration, from its published commands and artifacts. Each release has its own version identity, retrieval/install/replay path, CI checks, owner acceptance under the current no-auditor instruction and explicit limits. The successor consumes its exact accepted artifact; packaging is not deferred wholesale to final integration. M1 acceptance and integrated release additionally require #87 compiled Aiken invariant validation with no unresolved required debt.

**Dependencies:** [Use Singular from cardano-keri](#consumer-conformance); [Distinguish pending retirement from permanent Over](#permanent-over); [Coordinate foundational proof work](#generic-proof); [Validate the released Aiken programs against Lean invariants](#compiled-invariants)

**Next:** Done.

**Evidence:** [Release v0.4.0 (pipeline-built, downloaded archive verified, all runners exit 0)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.0), [Issue #91 archive replay defect (register-rows needs a git checkout)](https://github.com/lambdasistemi/singular/issues/91), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

<a id="scope-custody"></a>

### Maintain honest acceptance boundaries

**As an integrator reviewing progress, I want published stories and evidence to remain reconciled, so that a planning status cannot be mistaken for delivery.**

**Tracking:** Standing obligation. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey.

**Now — standing:** Demo 1 follows the operator-confirmed protected envelope, arbitrary payload and key-controlled custody/deposit story. The 30 September release preserves the existing E301 team and mandates; E209 has resumed with no active child. M1 restores access and publishes the evidence map. Product, live-chain and publication checkpoints retain their own acceptance requirements; M4 remains paused.

**Acceptance:** Map every open milestone issue or explain its exclusion; preserve scope rulings and operator-owned work; independently assess the product outcome before closing the milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the shared board, user story and dependency map aligned with accepted evidence; do not promote wider outcomes from model acceptance or merge alone.

**Evidence:** [Merged PR #76](https://github.com/lambdasistemi/singular/pull/76), [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83)

<a id="mpfs-source-baseline"></a>

### Obtain the copied source baseline

**As a Singular developer or reviewer, I want the existing MPFS validators and Haskell transaction/devnet support in two directories, so that the first release has an observable, reproducible result.**

**Tracking:** Ticketed. Preserves the full user outcome across original delivery tickets and subsequent conformance repairs; a merged component does not establish the connected journey. [#16](https://github.com/lambdasistemi/singular/issues/16), [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31), [#34](https://github.com/lambdasistemi/singular/issues/34), [#37](https://github.com/lambdasistemi/singular/issues/37), [#39](https://github.com/lambdasistemi/singular/issues/39), [#41](https://github.com/lambdasistemi/singular/issues/41), [#43](https://github.com/lambdasistemi/singular/issues/43), [#79](https://github.com/lambdasistemi/singular/issues/79).

**Now — landed:** Copied sources, locks and recorded adaptations shipped in v0.3.0. The copy remains the provenance baseline; explicit local patches repair semantic mismatches without changing Lean or refreshing dependencies.

**Acceptance:** Copy one frozen committed source revision from cardano-mpfs-onchain, preserving licenses, existing locks and file provenance. Exclude the separate service and indexer. No compilation, test execution, factoring, path repair or dependency updates. Record inherited relative paths for later adaptation.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve baseline-plus-patch provenance when checking the current imported source; the original #79 repair is closed.

**Evidence:** [Published bootstrap v0.3.0](https://github.com/lambdasistemi/singular/releases/tag/v0.3.0)

<a id="lean-acceptance"></a>

### Match every Lean theorem to executable acceptance

**As a human reviewer, I want to read the same domain claims in Lean and Given/When/Then acceptance, so that implementation cannot silently substitute a different design.**

**Tracking:** Ticketed. Required M1 outcome; remains open until the stated acceptance evidence exists. [#80](https://github.com/lambdasistemi/singular/issues/80), [#87](https://github.com/lambdasistemi/singular/issues/87).

**Now — superseded:** Moved out of M1 by the product-first re-scope of 2026-09-13. A candidate now proves an arbitrary-list two-way FullCorr relation for processed and rejected batches with explicit timing, funding, refund, custody and post-state hypotheses. Reachable histories from the accepted initial state cover mixed, zero-net and funded-custody cases. A separate orphan-custody negative has every other premise, and erasing only its association guard makes it accept. GPT Sol independently reviewed the focused proofs and controls and preserved the 15 formal paths in local commit b40d6f8; the result remains candidate-internal and unadopted. It does not yet prove either actual implementation layer. The protected #80 ceremony has now adopted E17's exact 196-row source population with the old 192-row file preserved, the exact identity delta reviewed and every coverage control green. Strict completion correctly remains incomplete.

**Acceptance:** Every project declaration accounted; exact clauses and vocabulary mapped; two distinct executable implementation layers per invariant; effective controls and fresh non-vacuous evidence; strict completion debt zero. Mandatory #87 compiled-invariant validation is an additional debt category and M1 blocker.

**Dependencies:** [Coordinate foundational proof work](#generic-proof)

**Next:** Moved to milestone "M1 assurance" (#2) on 2026-09-13. It does not gate the M1 product outcome.

**Evidence:** [Merged PR #83](https://github.com/lambdasistemi/singular/pull/83), [Merged historical correspondence; predates the approved nonempty revision](https://github.com/lambdasistemi/singular/blob/c8000231afc32510fe9851c6727f3e0fe8961c96/conformance/coverage/correspondence/fold_iff.md), [Accepted Lean declaration underlying the candidate reading](https://github.com/lambdasistemi/singular/blob/13231f58833b8feb57f4b0f9b1117bfcfba0c07d/lean/Singular/Statements.lean#L66), [Merged PR #84: bounded cleanup and correspondence slice](https://github.com/lambdasistemi/singular/pull/84), [Merged PR #86: verified publication-boundary preparation; activation outstanding](https://github.com/lambdasistemi/singular/pull/86)

<a id="compiled-invariants"></a>

### Validate the released Aiken programs against Lean invariants

**As a Singular integrator, I want traceable Blaster validation of each applicable invariant against the exact compiled release programs, so that implementation or compilation divergence prevents M1 acceptance.**

**Tracking:** Ticketed. Operator-added mandatory M1 blocker on 2026-09-12; additional to both existing implementation acceptance layers. [#87](https://github.com/lambdasistemi/singular/issues/87), [#80](https://github.com/lambdasistemi/singular/issues/80), [#18](https://github.com/lambdasistemi/singular/issues/18).

**Now — superseded:** Moved out of M1 by the product-first re-scope of 2026-09-13. The protected source-population record lists 196 obligations after the reviewed 192-to-196 ceremony. Its exact two-removed/six-added identity delta, 61-test suite, snapshot, inventory, ratchet and named failure controls are green; strict completion remains incomplete with 196 mapping rows, 196 implementation-layer rows and 83 unclassified definitions still open. The first production-built Blaster tranche has reviewed finite boundary tips, a one-line rebuilt source mutant, pin-drift rejection and a byte-identical clean rebuild. The explicit PV10 variant-C bridge is preserved in local commit ec69636e and its bounded ground controls reject the default-E identity mutant. The one quantified attempt ended COULD-NOT-EVALUATE before any solver or Lean symbolic build because Z3 was absent; an out-of-authority Nix realization was stopped. Zero universal results are accepted, so no fuzzer row is retired. Actual Aiken correspondence, all quantified rows and authentic KERI instantiation remain open. The tag publication workflow's coverage release job is still disabled and refers to denominator 192; final E18 publication must update and activate it only after the 196-row strict completion gate genuinely passes.

**Acceptance:** Validate actual production-built UPLC with pinned source/compiler/blueprint/parameters and explicit builtin semantics. Preserve Lean quantifiers and clauses with readable story correspondence. A fully quantified compiled-program proof can replace fuzzing as acceptance evidence for that exact invariant; fuzzing remains a discovery tool and rebuilt-source mutants must prove the verification route can detect a broken guard. Retain reproducible ESTABLISHED/REFUTED/COULD-NOT-EVALUATE outcomes. Keep finite TESTED results distinct from quantified claims. Missing, unknown, unsupported, stale, vacuous or failing checks remain debt. Strict M1 completion and integrated publication require zero required compiled-invariant debt alongside all existing acceptance categories.

**Dependencies:** [Coordinate foundational proof work](#generic-proof); [Obtain the copied source baseline](#mpfs-source-baseline)

**Next:** Moved to milestone "M1 assurance" (#2) on 2026-09-13. It does not gate the M1 product outcome.

**Evidence:** [Operator-authorized acceptance contract](https://github.com/lambdasistemi/singular/issues/87), [Primary protocol-aware V3 evaluator mapping](https://github.com/IntersectMBO/plutus/blob/e5bec6ae0caa8de4c2d33d518ce2cfd4bdc34cbf/plutus-ledger-api/src/PlutusLedgerApi/V3/EvaluationContext.hs#L45), [Source-only crypto support candidate, compatibility unverified](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/BuiltinFunctions/Evaluate.lean), [Pinned symbolic UPLC preprocessing mechanism; default-variant binding under review](https://github.com/input-output-hk/PlutusCoreBlaster/blob/ed3126b6a2f5cc32bd151fdefb26e66dcf514888/PlutusCore/UPLC/PreProcess.lean)

<a id="commit-audit-gate"></a>

### Every pull request is audited blind before it merges

**As the operator, I want no code reaches main without an independent reader from another model family, so that small horizons stay small because each diff is checked, not trusted.**

**Tracking:** Standing obligation. Operator ruling 2026-09-15 reverting the 2026-09-14 practice of merging unaudited (product-first does not drop the audit). Retroactive audits of #122 #112 #106 #121 #109 run now; defects become fix tickets.

**Now — standing:** Independent audits and exact-candidate evidence remain delivery obligations. Three indexer PRs are active, #384 is paused, and the remaining maintenance/release PRs have explicit dispositions. No single historical auditor seat is the current repository-wide roster.

**Acceptance:** No PR in this milestone merges without an audit-<N>-PASS report; five retroactive reports exist.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Preserve each lane’s existing audit cadence and final candidate/CI/merge duties. This metadata cleanup adds no audit or implementation seat.

**Evidence:** [PR #147 record single-asset invariant (audited)](https://github.com/lambdasistemi/singular/pull/147)

<a id="test-quality"></a>

### Make existing tests fail for missing execution and wrong effects

**As a Singular contributor, I want precise assertions and honest coverage reports, so that green checks establish the behavior they claim.**

**Tracking:** Ticketed. Active maintenance epic coordinated alongside registry mode. #196 and #197 are independent; #198 depends on accepted merged #190. This does not add a release-wide assurance blocker. [#199](https://github.com/lambdasistemi/singular/issues/199), [#196](https://github.com/lambdasistemi/singular/issues/196), [#197](https://github.com/lambdasistemi/singular/issues/197), [#198](https://github.com/lambdasistemi/singular/issues/198), [#205](https://github.com/lambdasistemi/singular/issues/205).

**Now — landed:** The bounded test-quality repairs have landed: #196/#197/#198 and #205 are closed; #205 PR292 merged on 26 September. The former constitutional Q-003 hold is resolved. This is bounded repair evidence, not whole-registry or release-wide conformance acceptance.

**Acceptance:** Land the bounded repairs with rejecting controls and preserved case mappings through the existing entry points; reports name their evidence boundary and gaps.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Retain the landed repair receipts; current broader conformance work continues independently under #209.

**Evidence:** [#199](https://github.com/lambdasistemi/singular/issues/199), [Simulator checks merged](https://github.com/lambdasistemi/singular/pull/201), [Aiken restructuring merged](https://github.com/lambdasistemi/singular/pull/206), [Off-chain effects PR #219 merged](https://github.com/lambdasistemi/singular/pull/219), [Retraction-phase repair PR292 merged](https://github.com/lambdasistemi/singular/pull/292)

<a id="demo1-current-root-model"></a>

### Bind application proofs and ledger to the current registry

**As an application implementer, I want exact proved application statements and a generated evidence ledger that correspond to the registry revision I consume, so that historical proofs cannot silently stand in for changed root behavior.**

**Tracking:** Ticketed. Application-model slice of #310; #288/#304 landed producer changes are enablers, not consumer acceptance. [#310](https://github.com/lambdasistemi/singular/issues/310), [#304](https://github.com/lambdasistemi/singular/issues/304), [#288](https://github.com/lambdasistemi/singular/issues/288).

**Now — landed:** The corrected current-root consumer model/proof/codec/corpus/docs slice landed on main through PR #312 at merge commit de343005. It had an independent consolidated exact-SHA verdict with zero required findings, narrow owner acceptance, exact-head CI and merge guard. The source-pin finding is resolved, and retained proof evidence binds 35 statements and seven equality laws to the current imported root. This landed consumer enabler does not accept full #304 producer behavior or a compiled validator, builder, CLI, archive or chain journey.

**Acceptance:** Independently accept the exact new-root application model, all required proofs and generated evidence, preserving arbitrary payload freedom, protected fields, unconditional additive payments and consistency-conditioned spent disappearance. Demonstrate connected inline delivery and no-datum refusal; preserve producer review limits.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Retain the landed model and proof bindings; judge the current public-datum, provider and independent-actor changes against their exact accepted model revisions. This historical enabler does not release later behavior or live execution.

**Evidence:** [Merged PR #312 — accepted current-root consumer model](https://github.com/lambdasistemi/singular/pull/312), [Merged registry root PR #313 — full producer acceptance separate](https://github.com/lambdasistemi/singular/pull/313)

<a id="code-quality-272"></a>

### Maintain all code under enforced format and lint checks

**As a maintainer, I want clear module boundaries and executable format/lint/inventory checks over the codebase, so that changes remain reviewable and quality checks have a declared extent.**

**Tracking:** Ticketed. Completed structure/quality epic; mapped residuals do not imply release or full conformance acceptance. [#272](https://github.com/lambdasistemi/singular/issues/272), [#278](https://github.com/lambdasistemi/singular/issues/278).

**Now — landed:** Epic #272 is complete with all ten children closed. Format and lint were enforced over the recorded 395-code-file extent at its accepted main revision; later main changes must pass their own checks. Residual executable/conformance work remains mapped separately.

**Acceptance:** Completed epic acceptance and source-bound checks; future integration retains and reruns required quality controls.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the landed checks in subsequent main/application integration; do not reopen the completed epic for unrelated conformance work.

**Evidence:** [Completed epic #272](https://github.com/lambdasistemi/singular/issues/272), [All-code lint/format integration PR #311](https://github.com/lambdasistemi/singular/pull/311)

<a id="conformance-209"></a>

### Derive conformance claims from actual interpreted receipts

**As a reviewer, I want shared executable descriptions and truthful refusal, budget and lifecycle evidence, so that a passing harness or merged observer does not silently prove a product journey.**

**Tracking:** Ticketed. Landed enablers remain distinct from the paused #233 outcome and open model/consumer debt. [#209](https://github.com/lambdasistemi/singular/issues/209), [#281](https://github.com/lambdasistemi/singular/issues/281), [#280](https://github.com/lambdasistemi/singular/issues/280), [#287](https://github.com/lambdasistemi/singular/issues/287), [#232](https://github.com/lambdasistemi/singular/issues/232), [#233](https://github.com/lambdasistemi/singular/issues/233), [#224](https://github.com/lambdasistemi/singular/issues/224), [#230](https://github.com/lambdasistemi/singular/issues/230), [#231](https://github.com/lambdasistemi/singular/issues/231), [#225](https://github.com/lambdasistemi/singular/issues/225), [#291](https://github.com/lambdasistemi/singular/issues/291), [#288](https://github.com/lambdasistemi/singular/issues/288), [#304](https://github.com/lambdasistemi/singular/issues/304), [#385](https://github.com/lambdasistemi/singular/issues/385).

**Now — blocked:** Blocked by the explicit E209/#233 pause. Bounded observer/root, finite-wait, budget/refusal, traced-refusal and generic-registry migration work has landed. #287, #232 and #291 are closed; their former in-flight build/capture/migration instructions are superseded. #233 remains paused with public draft #384; local fd35d372 is unpushed and unaccepted. Outcome/size/publication reviews, task stamps, candidate gates, push and exact public CI remain owed. #385 records the constructor refusal exceeding the maximum transaction size (20189 > 16384); that witness is uncovered. Partial Modify/Contribute/Retract evidence does not prove End/Sweep or full constructor coverage. #224/#230/#231/#225 and carried model/consumer obligations remain open.

**Acceptance:** Close remaining conformance requirements with intended positive/refusal controls, actual elapsed-time/budget/reason observations, shared description consumers and receipt-derived reporting. Resolve carried review obligations before dependent acceptance.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Await explicit E209/#233 release, then finish the retained reviews and exact-candidate delivery. Preserve uncovered rows and model/consumer holds; cleanup grants no resume.

**Evidence:** [PR #313](https://github.com/lambdasistemi/singular/pull/313), [PR #314](https://github.com/lambdasistemi/singular/pull/314), [PR #318](https://github.com/lambdasistemi/singular/pull/318), [PR #373](https://github.com/lambdasistemi/singular/pull/373), [PR #378](https://github.com/lambdasistemi/singular/pull/378), [PR #384](https://github.com/lambdasistemi/singular/pull/384), [#385](https://github.com/lambdasistemi/singular/issues/385)

<a id="ci-coverage-and-recovery"></a>

### Keep CI fast while retaining every required recovery outcome

**As a maintainer, I want bounded independent checks and explicit coverage gaps, so that green CI tells me exactly what was exercised.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#441](https://github.com/lambdasistemi/singular/issues/441), [#442](https://github.com/lambdasistemi/singular/issues/442), [#449](https://github.com/lambdasistemi/singular/issues/449), [#451](https://github.com/lambdasistemi/singular/issues/451).

**Now — in-progress:** Main 25c79a01 has green CI, Conformance and Registry runs. Parallel conformance, archive/readback, attach and E2E jobs are restored with selection/receipt checks. Recovery currently runs accepting, lost-acknowledgement and killed-process parts. Cross-wallet folds, never-sent, whole-journal, rollback and the trie clause remain unmet or unverified; the ordinary refusal suite’s obsolete witness is unresolved. #449’s complete redesign is not delivered.

**Acceptance:** Preserve all required outcomes and receipt-derived uncovered states; prove each scheduled part actually ran; resolve the witness and cross-wallet failure and restore omitted recovery coverage with bounded checks.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Resolve #441’s description ruling and #451’s reached-boundary failure; complete #449’s offline failure modes and parallel edge smokes.

**Evidence:** [Hosted run 37514830845](https://github.com/lambdasistemi/singular/actions/runs/37514830845), [Hosted run 37514831000](https://github.com/lambdasistemi/singular/actions/runs/37514831000), [Hosted run 37514830806](https://github.com/lambdasistemi/singular/actions/runs/37514830806), [PR #452](https://github.com/lambdasistemi/singular/pull/452), [PR #456](https://github.com/lambdasistemi/singular/pull/456), [PR #457](https://github.com/lambdasistemi/singular/pull/457), [PR #458](https://github.com/lambdasistemi/singular/pull/458), [PR #459](https://github.com/lambdasistemi/singular/pull/459), [PR #461](https://github.com/lambdasistemi/singular/pull/461), [PR #462](https://github.com/lambdasistemi/singular/pull/462)

<a id="module-responsibility-refactor"></a>

### Make large modules maintainable without changing behavior

**As a contributor, I want focused modules and visible size growth, so that I can change one responsibility without obscuring product evidence.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#432](https://github.com/lambdasistemi/singular/issues/432), [#423](https://github.com/lambdasistemi/singular/issues/423), [#424](https://github.com/lambdasistemi/singular/issues/424), [#425](https://github.com/lambdasistemi/singular/issues/425), [#426](https://github.com/lambdasistemi/singular/issues/426), [#427](https://github.com/lambdasistemi/singular/issues/427), [#428](https://github.com/lambdasistemi/singular/issues/428), [#429](https://github.com/lambdasistemi/singular/issues/429), [#430](https://github.com/lambdasistemi/singular/issues/430), [#431](https://github.com/lambdasistemi/singular/issues/431).

**Now — planned:** The refactor epic and nine children are filed; no implementation is claimed. Conformance stories, process backend, live execution and replay/receipts are sequenced around active owners; production adapter extractions require disjoint scope. Old unavailable journeys retain their original owners and coverage limits.

**Acceptance:** Named callers and public behavior remain compatible; discovered case/statement inventories, receipt schema and row states remain equal; before/after size reports and effective failure controls are published.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Schedule after overlap checks with active delivery; do not release paused conformance or silently delete old journeys.

**Evidence:** [#432](https://github.com/lambdasistemi/singular/issues/432), [#423](https://github.com/lambdasistemi/singular/issues/423), [#424](https://github.com/lambdasistemi/singular/issues/424), [#425](https://github.com/lambdasistemi/singular/issues/425), [#426](https://github.com/lambdasistemi/singular/issues/426), [#427](https://github.com/lambdasistemi/singular/issues/427), [#428](https://github.com/lambdasistemi/singular/issues/428), [#429](https://github.com/lambdasistemi/singular/issues/429), [#430](https://github.com/lambdasistemi/singular/issues/430), [#431](https://github.com/lambdasistemi/singular/issues/431)

## Delivery scope

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Bound transaction and devnet support](#offchain-decision) | operation | Standing obligation — [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31) | standing | Operator through Singular project owner |

<a id="offchain-decision"></a>

### Bound transaction and devnet support

**As the product owner, I want existing transaction builders and devnet support without an indexer, so that planning does not silently promise a product SDK or service.**

**Tracking:** Standing obligation. Settled operator scope, maintained during implementation. [#19](https://github.com/lambdasistemi/singular/issues/19), [#31](https://github.com/lambdasistemi/singular/issues/31).

**Now — standing:** The original restriction to existing transaction/devnet support applied to the first release. It is superseded for the current explicitly authorized #371 provider/history/TrieState lane. A persistent store (#377), shared service and state offloading remain later work.

**Acceptance:** Reuse the Haskell support in cardano-mpfs-onchain. The separate service and indexer are excluded. No production SDK, wallet integration or resolver service is adopted. Copy source and locks first without compilation; later transaction and devnet execution belongs to the relevant ledger slices.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Enforce the current #371 scope and explicit provider guarantees; do not use the old no-indexer ruling to block authorized lineage reconstruction.

**Evidence:** No completion evidence claimed.

## Deferred work outside this milestone

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Deferred Scalus experiment outside this milestone](#scalus-feasibility) | enabler | Ticketed — [#14 Scalus feasibility spike](https://github.com/lambdasistemi/singular/issues/14) | blocked | paolino; deferred, no execution owner commissioned |
| [Reuse common MPFS code in a possible later milestone](#possible-factoring) | operation | Standing obligation | standing | Operator through Singular project owner |
| [Reuse a persistent local index after correctness is established](#persistent-index-later) | enabler | Ticketed — [#377](https://github.com/lambdasistemi/singular/issues/377), [#436](https://github.com/lambdasistemi/singular/issues/436) | planned | Singular M1 desk; no active #377 lane |
| [Bind node facts and index reads to the same block](#named-point-node-view) | enabler | Ticketed — [#376](https://github.com/lambdasistemi/singular/issues/376) | planned | Singular M1 desk |

<a id="scalus-feasibility"></a>

### Deferred Scalus experiment outside this milestone

**As a Singular on-chain developer, I want a bounded Scala/Scalus feasibility experiment, so that toolchain selection follows measured registry compatibility and turnaround.**

**Tracking:** Ticketed. Open deferred backlog experiment #14, deliberately excluded from this milestone and its critical path. No date or future milestone assigned; bounded Haskell interoperability criteria retained. [#14 Scalus feasibility spike](https://github.com/lambdasistemi/singular/issues/14).

**Now — blocked:** Deferred by operator ruling outside this milestone. Blocker: a new explicit decision is required before reconsideration. The experiment remains open and unexecuted; no technical disproof or permanent rejection is claimed.

**Acceptance:** FIRST GATE: inspect the actual Haskell cardano-keri consumer contract, then consume a small Scalus-produced script through a Haskell transaction/serialization harness aligned with that consumer. Match datum, redeemer and parameter encodings and demonstrate positive and negative compiled execution. A Scala-only emulator does not pass. Reuse existing Haskell tooling where possible; measure adapter and duplicated encoder/builder/type burden. Do not invent a full final registry ABI for this spike. Isolate a pinned Scala/Scalus module in Singular with Nix reproduction; compile a representative validator/policy path to actual Plutus V3/UPLC; test positive and negative request/NFT coupling with an actual MPF proof compatibility probe. Measure cold and incremental edit-compile-test turnaround, script size and execution budget. Distinguish source execution, compiled UPLC, emulator and real-ledger observations. Use frozen semantics/vectors; report bounded MPF blockers and effort estimates instead of rewriting a library. Return reproducible evidence and proceed/change/stop recommendation, without production adoption or benchmarking superiority claims. Judge end-to-end delivery effort, Haskell integration and future common-code reuse alongside Scala turnaround; stop or recommend Haskell if duplication is substantial or consumer requirements fail.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Remain deferred outside M1. Reconsider only under a later explicit instruction; do not start it when epics #17 and #18 finish.

**Evidence:** No completion evidence claimed.

<a id="possible-factoring"></a>

### Reuse common MPFS code in a possible later milestone

**As a maintainer, I want shared MPFS code that can be maintained in one place, so that future applications can reuse fixes consistently.**

**Tracking:** Standing obligation. Deferred possible future work; no active delivery or pending M1 decision.

**Now — standing:** A possible later milestone only, outside M1. No extraction work or next epic is commissioned.

**Acceptance:** Any future extraction requires separately approved scope and compatibility evidence. It is not a prerequisite for M1.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Remain deferred when epics #17 and #18 finish; stop without starting extraction.

**Evidence:** No completion evidence claimed.

<a id="persistent-index-later"></a>

### Reuse a persistent local index after correctness is established

**As a Singular operator, I want reuse a persistent local index after correctness is established, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Separate persistent-index and replay-cache requirements; neither blocks the current demo. [#377](https://github.com/lambdasistemi/singular/issues/377), [#436](https://github.com/lambdasistemi/singular/issues/436).

**Now — planned:** Persistent indexing #377 and replay checkpoint caching #436 are later work, explicitly outside the Demo 1 path. The replay cache is a performance improvement, not authority for a read; deleting it must change only time, not outcome. The withdrawn socket-indexer plan does not satisfy either requirement.

**Acceptance:** A future authorized persistent-store lane meets its own sequential catch-up, lock, rollback and coverage requirements.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep both improvements planned after Demo 1; preserve correctness and root checks in any future cache.

**Evidence:** [PR #379](https://github.com/lambdasistemi/singular/pull/379)

<a id="named-point-node-view"></a>

### Bind node facts and index reads to the same block

**As a Singular operator, I want bind node facts and index reads to the same block, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#376](https://github.com/lambdasistemi/singular/issues/376).

**Now — planned:** Deferred behind upstream named-point acquisition and snapshot reporting. The accepted interim node/indexer mismatch remains a stated limit; node-less unverified Koios does not satisfy this stronger contract.

**Acceptance:** Acquire node facts at the snapshot block or explicitly refuse; advancing the chain must falsify mixed-block reads.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Schedule only under an explicit later scope; retain the interim guarantee.

**Evidence:** No completion evidence claimed.

## Historical release and preprod evidence

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Release archive replays without a git checkout](#t91-archive-replay) | product | Ticketed — [#91 Release archive replays without a git checkout](https://github.com/lambdasistemi/singular/issues/91) | delivered | paolino (desk); GLM worker |
| [Fork absence proofs are accepted on chain](#t81-fork-absence) | product | Ticketed — [#81 Fork absence proofs are accepted on chain](https://github.com/lambdasistemi/singular/issues/81) | delivered | paolino (desk); one worker per ticket |
| [External-node mode, joiner wallet and the onboarding runbook](#t78-external-node) | product | Ticketed — [#78 External-node mode, joiner wallet and the onboarding runbook](https://github.com/lambdasistemi/singular/issues/78) | landed | Singular M1 desk; historical external-node lane retired |
| [Consumer resolution rows and measured limits](#t71-consumer-rows) | product | Ticketed — [#71 Consumer resolution rows and measured limits](https://github.com/lambdasistemi/singular/issues/71) | superseded | paolino (desk); one worker per ticket |
| [Run the original registry and naming lifecycle on preprod](#m1-preprod-close) | product | Ticketed — [#18 M1 closes on a recorded preprod run](https://github.com/lambdasistemi/singular/issues/18) | delivered | paolino (desk); GLM 5.3 close lane (Codex lane retired on its usage limit) |
| [Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf) | product | Ticketed — [#93 Replace the vendored lone-Fork MPF patch with upstream v2.1.0](https://github.com/lambdasistemi/singular/issues/93) | delivered | paolino (desk); Astra (Codex gpt-6) after #81 |
| [Rename the registry: MPFS is a different product](#t-rename-registry) | product | Ticketed — [#96 Rename the registry](https://github.com/lambdasistemi/singular/issues/96) | delivered | paolino (desk); Muse worker, parked for re-runs |
| [One persistent preprod deployment: reference scripts and a canonical registry](#t102-preprod-deployment) | product | Ticketed — [#102 Attach the runners to a persistent preprod deployment](https://github.com/lambdasistemi/singular/issues/102) | landed | Singular M1 desk; original deployment lane retired |
| [The rename script re-runs cleanly on any branch](#t108-rename-script) | enabler | Ticketed — [#108 rename-registry.sh: gate fails on a clean main and shell scripts are not scanned](https://github.com/lambdasistemi/singular/issues/108) | delivered | paolino (desk); GLM 5.3 worker |
| [The representative NFT is computable from the name](#t-rep-name-from-spelling) | product | Ticketed — [#110 The representative NFT is computable from the name](https://github.com/lambdasistemi/singular/issues/110) | delivered | paolino (desk); Codex gpt-6-astra worker |

<a id="t91-archive-replay"></a>

### Release archive replays without a git checkout

**As a cardano-keri integrator, I want to replay every runner from the downloaded archive with no environment override, so that the released artifact is self-contained.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#91 Release archive replays without a git checkout](https://github.com/lambdasistemi/singular/issues/91).

**Now — delivered:** candidateFromRepo in offchain/journey/register/Main.hs shells out to git rev-parse; the archive is not a checkout. Fix: read a RELEASE-COMMIT file written into the archive by nix/release.nix, after CANDIDATE_SHA and git.

**Acceptance:** From a fresh download of 0.4.1, verify-published-release.sh and all eight runners exit 0 with no environment variable. Closes #17.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Done. #91 and #17 closed.

**Evidence:** [PR #99 carry RELEASE-COMMIT so the archive replays without a checkout (merged 2026-09-14 08:38Z, 88fe3d2)](https://github.com/lambdasistemi/singular/pull/99), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

<a id="t81-fork-absence"></a>

### Fork absence proofs are accepted on chain

**As a cardano-keri integrator, I want folds whose absence proof has a lone Fork root step to be accepted, so that the registry keeps working past a handful of keys on preprod.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#81 Fork absence proofs are accepted on chain](https://github.com/lambdasistemi/singular/issues/81).

**Now — delivered:** Resolved on the on-chain side already: Aiken merkle-patricia-forestry v2.0.0 ignored skip in its lone-Fork exclusion arm; haskell-mts was right (QuickCheck-verified, upstream vectors round-trip). Singular main vendors the v2.1.0 arm as a patch, shipped in v0.4.0 (state hash 3f627925…). Remaining for #81: row CS07 executed with a receipt in CI. Worker Astra (Codex gpt-6) is on it. Follow-up chore filed to replace the patch with upstream v2.1.0 after M1. CS07 executed on the v2.1.0 base with a CI receipt; released in v0.4.1; #81 closed.

**Acceptance:** The C-over-{A,B} fold from the CS07 finding is accepted on devnet; row CS07 has a receipt in CI; the Aiken library vectors pass in the Haskell prover.

**Dependencies:** [Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf)

**Next:** Done.

**Evidence:** [PR #94 execute CS07 proof variants with devnet receipts (merged 2026-09-14 08:18Z)](https://github.com/lambdasistemi/singular/pull/94), [Release v0.4.1 (upstream MPF v2.1.0, CS07 receipt; published bytes verified)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.1)

<a id="t78-external-node"></a>

### External-node mode, joiner wallet and the onboarding runbook

**As a cardano-keri integrator, I want to run the journeys against my own preprod node with my own wallet, so that I can use the registry without the factory devnet.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#78 External-node mode, joiner wallet and the onboarding runbook](https://github.com/lambdasistemi/singular/issues/78).

**Now — landed:** Every runner calls withCardanoNode and owns a devnet. Add --node-socket, --network-magic and --wallet-skey building the same N2C provider; devnet stays the default; funds and collateral checked first with a named diagnostic; docs/consumer-onboarding.md. Operator ruling 2026-09-14: external mode is first-class for the naming runners too; done when register, recovery and retirement rows complete on preprod with the joiner key.

**Acceptance:** nix run .#li01 -- --node-socket … --network-magic 1 --wallet-skey … completes against a preprod node, or exits with the named funding diagnostic.

**Dependencies:** [Release archive replays without a git checkout](#t91-archive-replay)

**Next:** Original #78 and #102 are closed. Retain the v0.5.0 onboarding evidence; current node-less provider delivery is separate.

**Evidence:** [PR #101 external-node mode, joiner wallet and the onboarding runbook (merged 2026-09-14 08:49Z, dd88246)](https://github.com/lambdasistemi/singular/pull/101), [Release v0.5.0 — replays clean from the downloaded archive, all seven runners exit 0, no override](https://github.com/lambdasistemi/singular/releases/tag/v0.5.0)

<a id="t71-consumer-rows"></a>

### Consumer resolution rows and measured limits

**As a cardano-keri integrator, I want the consumer checklist rows CK01–CK05 executed and the fold batch limit measured, so that cardano-keri can rely on fail-closed resolution and known limits.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#71 Consumer resolution rows and measured limits](https://github.com/lambdasistemi/singular/issues/71).

**Now — superseded:** Closed 2026-09-14 by operator ruling. The five lookup rows are subsumed by the registry supply invariant: a key is active iff exactly one representative NFT exists for it, so the NFT in hand is the proof. The batch limit is not a number: a folder must loop and size batches by trial, filed as #104 in the Off-chain optimizations milestone (with #107, the registry follower). The environment record is written into docs/preprod.md at the close.

**Acceptance:** conformance run CK01 CK02 CK03 CK04 CK05 CL02 CL03 exits 0 in CI; list shows no owned row uncovered except CS07 until #81 lands.

**Dependencies:** [Release archive replays without a git checkout](#t91-archive-replay)

**Next:** Nothing in M1.

**Evidence:** No completion evidence claimed.

<a id="m1-preprod-close"></a>

### Run the original registry and naming lifecycle on preprod

**As a cardano-keri integrator, I want to register, resolve, recover and retire a key on preprod from the downloaded release, so that M1 is proven on the network I will use.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Progress is this row's state. [#18 M1 closes on a recorded preprod run](https://github.com/lambdasistemi/singular/issues/18).

**Now — delivered:** DELIVERED 2026-09-15. On the redeployed preprod registry bb41081f… (10-min process window): alice claimed and folded (03933597…), recovery with the committed next key (99afbeff…), retirement and permissionless completion to Over with the representative burned (c8c5be03…). docs/preprod.md, docs/preprod.json and the mirror are on main (PR #144, audited); v0.6.1 published (tag 41861a66, publish run green); the downloaded archive verifies (sha256, identities) and its own deployment verifier agrees with docs/preprod.json 14/14 on the preprod node. Runner fixes on the way, each audited before merge: #122, #124, #125, #127, #131. The first registry (e82f5e34…, 120 s window) remains as history with one stranded retirement, filed as #130. Desk re-derived alice/rc-main active and rt-over Over via Koios before closing #18.

**Acceptance:** docs/preprod.md merged with the recorded values; register, recovery and retirement complete on preprod attached to the recorded deployment; the released archive verifier agrees with docs/preprod.json on the preprod node.

**Dependencies:** [Release archive replays without a git checkout](#t91-archive-replay); [Fork absence proofs are accepted on chain](#t81-fork-absence); [External-node mode, joiner wallet and the onboarding runbook](#t78-external-node); [Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf); [One persistent preprod deployment: reference scripts and a canonical registry](#t102-preprod-deployment); [The representative NFT is computable from the name](#t-rep-name-from-spelling)

**Next:** Historical outcome delivered in v0.6.1; the expanded ordered-name escrow outcome remains open.

**Evidence:** [joiner funded 2,000 tADA on preprod (tx b434a70b…)](https://preprod.cardanoscan.io/transaction/b434a70bfdc2c534b11c35ec08cd8b7013ffebf87c3d9c9a7eae39159156eb5e), [v0.6.0 published, publish run green, downloaded bytes verified](https://github.com/lambdasistemi/singular/releases/tag/v0.6.0), [preprod bootstrap transaction b0838299…](https://preprod.cardanoscan.io/transaction/b08382995ad98a433a81822e4efdd588a61e34ad4e0399a1575fd21a653616b2), [pending alice claim on preprod: request 79906007…#0 live, fold f48b6686… expired unincluded](https://preprod.cardanoscan.io/transaction/799060074593b35577ffa5840fa1cfc59317d12da92082f5f5d4c56824902e86), [alice fold on preprod 8229fa5d… (mint of e11d8149… under e457c864…)](https://preprod.cardanoscan.io/transaction/8229fa5ddc673d01c09eca15870b71f6a3b1e9ab068fd239f896d338f2cd164e), [PR #124 (validity-bound polling, resume pending claim) and PR #125 (phase-aware resume), both audited](https://github.com/lambdasistemi/singular/pull/125), [retirement completion on preprod c8c5be03… (rt-over permanently Over)](https://preprod.cardanoscan.io/transaction/c8c5be03023b828cffd1dc623b345c3ef061f73b0d7ddb1b8b4d924d2a1c57a3), [PR #131 deploy window parameters + completion right after retire (audited)](https://github.com/lambdasistemi/singular/pull/131), [v0.6.1 release (downloaded archive verifier 14/14 against docs/preprod.json)](https://github.com/lambdasistemi/singular/releases/tag/v0.6.1), [docs/preprod.md — the recorded deployment](https://github.com/lambdasistemi/singular/blob/main/docs/preprod.md)

<a id="t93-upstream-mpf"></a>

### Upstream MPF v2.1.0 replaces the vendored lone-Fork patch

**As a cardano-keri integrator, I want the registry validators built from the unmodified upstream Merkle Patricia Forestry library, so that no vendored patch or build guard to audit; script identities derive from a released upstream.**

**Tracking:** Ticketed. One ticket, one PR, merged and released. Changes every applied script hash; the release that carries them is part of the ticket. [#93 Replace the vendored lone-Fork MPF patch with upstream v2.1.0](https://github.com/lambdasistemi/singular/issues/93).

**Now — delivered:** Aiken MPF v2.0.0 ignored skip in its lone-Fork exclusion arm; upstream v2.1.0 fixed it. Singular v0.4.0 carries that arm as a vendored patch. This ticket bumps to v2.1.0, deletes the patch and its guards, keeps the C-over-{A,B} regression vector, re-pins every applied identity and releases.

**Acceptance:** aiken-check green with no vendored patch; lone_fork.tests.ak passes against upstream; identities re-pinned by the repository checks; the release replays from the downloaded archive.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Done. #93 closed.

**Evidence:** [PR #95 replace the vendored MPF patch with upstream v2.1.0 (merged 2026-09-14 07:55Z)](https://github.com/lambdasistemi/singular/pull/95), [Release v0.4.1 (upstream MPF v2.1.0, CS07 receipt; published bytes verified)](https://github.com/lambdasistemi/singular/releases/tag/v0.4.1)

<a id="t-rename-registry"></a>

### Rename the registry: MPFS is a different product

**As a Singular contributor, I want the package, modules, workflow, environment variables and Aiken project to name Singular's registry, so that the repository names its own product; MPFS remains only as prior art and provenance.**

**Tracking:** Ticketed. One mechanical PR, no behaviour change, no script hash may change. Abstracting the code shared with MPFS is out of M1. [#96 Rename the registry](https://github.com/lambdasistemi/singular/issues/96).

**Now — delivered:** cardano-mpfs-cage becomes singular-registry, Cardano.MPFS.Cage.* becomes Singular.Registry.*, MPFS_* env vars become REGISTRY_*, mpfs.yml becomes registry.yml, hal/mpf becomes singular/registry. Provenance, prior art and upstream issue citations stay.

**Acceptance:** git grep -iw mpfs finds only provenance, prior art and the two upstream citations; script-identity files byte-identical; CI green on the renamed workflow.

**Dependencies:** [Upstream MPF v2.1.0 replaces the vendored lone-Fork patch](#t93-upstream-mpf); [Fork absence proofs are accepted on chain](#t81-fork-absence); [Release archive replays without a git checkout](#t91-archive-replay)

**Next:** Done. #96 closed.

**Evidence:** [PR #100 rename the registry (merged 2026-09-14 11:41Z, a0b6eca); identity files byte-identical; gate clean](https://github.com/lambdasistemi/singular/pull/100)

<a id="t102-preprod-deployment"></a>

### One persistent preprod deployment: reference scripts and a canonical registry

**As a cardano-keri integrator, I want the registry and the naming application deployed once on preprod, with runners that attach to that deployment, so that the demo and cardano-keri use the same registry instance, not a throwaway booted per run.**

**Tracking:** Ticketed. One ticket, one PR. Today every runner publishes its own reference scripts and boots its own registry per run. [#102 Attach the runners to a persistent preprod deployment](https://github.com/lambdasistemi/singular/issues/102).

**Now — landed:** A deployment manifest with real values (seed outRef, cage token, applied hashes for both blueprints, reference-script UTxOs, bootstrap tx ids) and its verifier; a deploy command run once from the joiner wallet; a --deployment flag on every runner to attach instead of boot. The trie travels as a mirror file beside the manifest (ruling A-002); rebuilding it from the chain is #107 in the Off-chain optimizations milestone.

**Acceptance:** deploy run once on preprod; docs/preprod.md merged; register, recovery and retirement rows complete on preprod with --deployment and no fresh boot; verifier confirms node state.

**Dependencies:** [External-node mode, joiner wallet and the onboarding runbook](#t78-external-node)

**Next:** Original #102 is closed. Preserve its reference-script/registry deployment identities; it does not authorize a new live transaction.

**Evidence:** [PR #106 merged 2026-09-14 15:09Z (f558d0e): manifest, deploy/verify, --deployment attach, mirror file, --spelling parameter; attach gate: three journeys attached, no boot, no publication](https://github.com/lambdasistemi/singular/pull/106)

<a id="t108-rename-script"></a>

### The rename script re-runs cleanly on any branch

**As a Singular contributor, I want tools/rename-registry.sh to scan every tracked text file kind and to pass its own gate on a clean main, so that a branch cut before the rename rebases by running the script, with no hand edits.**

**Tracking:** Ticketed. Found by the #106 rebase. One PR under tools/ and the justfile; not a gate for the preprod close. [#108 rename-registry.sh: gate fails on a clean main and shell scripts are not scanned](https://github.com/lambdasistemi/singular/issues/108).

**Now — delivered:** Two defects: the final gate lists eight legitimate upstream citation lines as residue and so fails on main itself; *.sh (and *.py) are not scanned, so a tracked script kept MPFS_BLUEPRINT. The fix derives the allowlist from the same git grep the gate runs, scans shell and Python files, and adds a twice-run test with a planted negative control wired into just ci.

**Acceptance:** The script runs twice on a scratch worktree of main: the second run is a no-op and the gate passes; the gate fails when a stray MPFS_BLUEPRINT line is planted in a .sh file.

**Dependencies:** [Rename the registry: MPFS is a different product](#t-rename-registry)

**Next:** Done. #108 closed.

**Evidence:** [PR #109 merged 2026-09-14 (fc2ad9e): *.sh/*.py scanned, grep-derived allowlist, twice-run test with planted negative control in just ci](https://github.com/lambdasistemi/singular/pull/109)

<a id="t-rep-name-from-spelling"></a>

### The representative NFT is computable from the name

**As a demo audience member with a policy id and a hashing CLI, I want to find alice with the policy id and blake2b_256("alice"), no history, no trie, so that the security of the demo is one hash anyone can check.**

**Tracking:** Ticketed. Operator ruling 2026-09-14 at the desk. Validator change: new applied hashes, so it lands before the preprod deploy. [#110 The representative NFT is computable from the name](https://github.com/lambdasistemi/singular/issues/110).

**Now — delivered:** Today the representative asset name is Rep‖blake2b_224(registry‖controlKeyHash)‖incarnation, so the spelling-to-NFT link lives only in the trie and in request history. Ruling: the name is blake2b_256(spelling) under the representative policy id, nothing else; the policy id already scopes the registry. Lean is unchanged: Model.lean representative is keyed by the registry key. Mint and burn bind to the folded request key; Haskell mirror, fixtures and docs follow; docs and register-rows print the same b2sum line. Registry binding moves into the policy id (parameterized with the registry asset id) and retirement carries the policy's withdraw witness; devnet acceptance complete, deploy site pending the rebase onto #106.

**Acceptance:** just ci green; register-rows prints a representative equal to blake2b_256("alice") and exits 0; a planted wrong preimage fails; an on-chain fold minting another name is refused. Merged before the preprod deploy.

**Dependencies:** [Rename the registry: MPFS is a different product](#t-rename-registry)

**Next:** Done. #110 closed. The preprod deploy uses these hashes.

**Evidence:** [PR #112 merged 2026-09-14 16:07Z (b4a36ea): blake2b_256(spelling) names, per-registry representative policy, retire withdraw witness, deploy site, docs "Finding alice"; 28/28 required checks](https://github.com/lambdasistemi/singular/pull/112)

## Demo 1 and later application journeys

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Demo 1: key-controlled payload and protected deposit](#demo1-minimal-preprod) | outcome | Ticketed — [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#310 application model/contracts/builders](https://github.com/lambdasistemi/singular/issues/310), [#299 ordinary CLI and archive proof](https://github.com/lambdasistemi/singular/issues/299), [#300 pinned preprod delivery](https://github.com/lambdasistemi/singular/issues/300), [#261 October 8 review card](https://github.com/lambdasistemi/singular/issues/261) | in-progress | Epic #301 owner |
| [Locked for Alice: the live demo of Name Your Address](#demo-name-your-address) | outcome | Ticketed — [#141](https://github.com/lambdasistemi/singular/issues/141), [#145](https://github.com/lambdasistemi/singular/issues/145), [#133](https://github.com/lambdasistemi/singular/issues/133), [#142](https://github.com/lambdasistemi/singular/issues/142), [#149](https://github.com/lambdasistemi/singular/issues/149), [#134](https://github.com/lambdasistemi/singular/issues/134), [#150](https://github.com/lambdasistemi/singular/issues/150), [#135](https://github.com/lambdasistemi/singular/issues/135), [#136](https://github.com/lambdasistemi/singular/issues/136), [#137](https://github.com/lambdasistemi/singular/issues/137), [#138](https://github.com/lambdasistemi/singular/issues/138), [#151](https://github.com/lambdasistemi/singular/issues/151), [#140](https://github.com/lambdasistemi/singular/issues/140), [#152](https://github.com/lambdasistemi/singular/issues/152), [#139](https://github.com/lambdasistemi/singular/issues/139), [#153](https://github.com/lambdasistemi/singular/issues/153), [#174 naming on registry mode](https://github.com/lambdasistemi/singular/issues/174), [#130 late retirement completion](https://github.com/lambdasistemi/singular/issues/130), [#154 registry-mode prerequisite](https://github.com/lambdasistemi/singular/issues/154) | blocked | Singular M1 desk |
| [Use registry states and witness tokens across applications](#over-witness) | product | Ticketed — [#154](https://github.com/lambdasistemi/singular/issues/154), [#156](https://github.com/lambdasistemi/singular/issues/156), [#157](https://github.com/lambdasistemi/singular/issues/157), [#158](https://github.com/lambdasistemi/singular/issues/158), [#173](https://github.com/lambdasistemi/singular/issues/173), [#177](https://github.com/lambdasistemi/singular/issues/177), [#178](https://github.com/lambdasistemi/singular/issues/178), [#179](https://github.com/lambdasistemi/singular/issues/179), [#183](https://github.com/lambdasistemi/singular/issues/183), [#190](https://github.com/lambdasistemi/singular/issues/190), [#194](https://github.com/lambdasistemi/singular/issues/194), [#195](https://github.com/lambdasistemi/singular/issues/195), [#202](https://github.com/lambdasistemi/singular/issues/202), [#209](https://github.com/lambdasistemi/singular/issues/209), [#211](https://github.com/lambdasistemi/singular/issues/211), [#213](https://github.com/lambdasistemi/singular/issues/213), [#214](https://github.com/lambdasistemi/singular/issues/214), [#218](https://github.com/lambdasistemi/singular/issues/218) | blocked | Singular M1 desk; no current #154 owner pane |
| [Keep Alice’s token and deposit at the application contract](#demo1-application-contract) | product | Ticketed — [#310](https://github.com/lambdasistemi/singular/issues/310) | blocked | Epic #301 owner |
| [Preserve the chosen boot seed when publishing reference scripts](#demo1-seed-publication) | enabler | Ticketed — [#299](https://github.com/lambdasistemi/singular/issues/299) | landed | Epic #301 owner |
| [Operate one registry without sharing another actor’s files](#public-history-actors) | outcome | Ticketed — [#371](https://github.com/lambdasistemi/singular/issues/371) | in-progress | E371 owner, under E301 |
| [Read the demo asset back through the local UTxO indexer](#demo-indexer-readback) | enabler | Ticketed — [#351](https://github.com/lambdasistemi/singular/issues/351) | planned | Singular M1 desk |
| [Reach intended chain refusals through the negative command host](#negative-command-host) | product | Ticketed — [#358](https://github.com/lambdasistemi/singular/issues/358) | planned | E301 scheduling; no active #358 lane |
| [Record Alice and Bob operating the preprod application](#two-player-preprod) | outcome | Ticketed — [#359](https://github.com/lambdasistemi/singular/issues/359) | blocked | E301 scheduling; no active preprod take |
| [Let Bob fold Alice’s request from public data](#public-fold-inputs) | product | Ticketed — [#419](https://github.com/lambdasistemi/singular/issues/419) | in-progress | Demo 1 owner |
| [Join from the registry page without creator files](#join-from-state-token) | product | Ticketed — [#437](https://github.com/lambdasistemi/singular/issues/437) | in-progress | Demo 1 owner |
| [Settle concurrent bookings in one fold](#fold-concurrent-requests) | product | Ticketed — [#396](https://github.com/lambdasistemi/singular/issues/396) | in-progress | Demo 1 owner |
| [See what a command is doing while it runs](#command-narration) | product | Ticketed — [#416](https://github.com/lambdasistemi/singular/issues/416) | in-progress | Demo 1 owner |
| [Refuse insufficient publication funding before creating a registry](#create-funding-preflight) | product | Ticketed — [#406](https://github.com/lambdasistemi/singular/issues/406) | planned | Demo 1 owner |

<a id="demo1-minimal-preprod"></a>

### Demo 1: key-controlled payload and protected deposit

**As a demo reviewer, I want to use the ordinary packaged CLI to insert and update arbitrary data while my token and protected deposit stay at the application contract, then terminate the same key, so that the demonstration shows authorization, custody, discoverability and permanent termination on one registry.**

**Tracking:** Ticketed. Current revised application story; the open payload does not make token custody or protected fields open. Wider registry/naming/KERI outcomes remain separate. [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#310 application model/contracts/builders](https://github.com/lambdasistemi/singular/issues/310), [#299 ordinary CLI and archive proof](https://github.com/lambdasistemi/singular/issues/299), [#300 pinned preprod delivery](https://github.com/lambdasistemi/singular/issues/300), [#261 October 8 review card](https://github.com/lambdasistemi/singular/issues/261).

**Now — in-progress:** The ordinary CLI, application foundations, Koios routing and public-history replay are on main. The revised demonstration starts Alice and Bob in independent empty directories from the registry page and Koios. Neither receives registry.json, an envelope file or another actor’s local state. Public datum delivery (#419), state-token discovery/page (#437), folding concurrent requests (#396) and separate-actor controls remain incomplete. Main’s restored archive and attach jobs pass, but incomplete refusal/recovery coverage is retained explicitly. No completed recording or acceptance of this revised preprod journey is claimed.

**Acceptance:** Use one reusable permanent preprod registry and a fresh key through ordinary CLI create/reuse, insert, inspect, arbitrary valid PlutusData payload update inside the protected envelope, inspect, terminate and inspect. Token and original protected deposit stay at the application contract through updates; unauthorized update and early withdrawal refuse. Two independent public indexers find the current token UTxO and exact payload. Same-key duplication and post-Terminal resurrection refuse at the intended script boundaries with accepting controls. Termination confirms burn, Terminal and original deposit return, with request deposits/tips/fees accounted separately. Bind exact artifact, scripts, model, transactions and fresh observations; obtain separate live and publication decisions.

**Dependencies:** [Keep Alice’s token and deposit at the application contract](#demo1-application-contract); [Operate one registry without sharing another actor’s files](#public-history-actors); [Let Bob fold Alice’s request from public data](#public-fold-inputs); [Join from the registry page without creator files](#join-from-state-token); [Settle concurrent bookings in one fold](#fold-concurrent-requests); [See what a command is doing while it runs](#command-narration)

**Next:** Complete and integrate the current actor, datum, join and batch work; resolve evidence gaps; bind one breaking release and obtain authorization for the new preprod registry before the two-terminal rehearsal.

**Evidence:** [PR #319](https://github.com/lambdasistemi/singular/pull/319), [PR #410](https://github.com/lambdasistemi/singular/pull/410), [PR #411](https://github.com/lambdasistemi/singular/pull/411), [PR #434](https://github.com/lambdasistemi/singular/pull/434), [PR #440](https://github.com/lambdasistemi/singular/pull/440), [Hosted run 37514830806](https://github.com/lambdasistemi/singular/actions/runs/37514830806)

<a id="demo-name-your-address"></a>

### Locked for Alice: the live demo of Name Your Address

**As the demo audience, I want to watch a policy id chosen, a registry set up, Alice register, set and rotate her address, Bob find and lock funds at it, and the quorum request Over, so that the security story is one hash and a policy id, shown live.**

**Tracking:** Ticketed. All listed demo requirements remain in scope. #154 is the registry prerequisite; #174 tracks naming after registry acceptance; #130 is the missed-window repair. The demo date does not override issue or release acceptance. [#141](https://github.com/lambdasistemi/singular/issues/141), [#145](https://github.com/lambdasistemi/singular/issues/145), [#133](https://github.com/lambdasistemi/singular/issues/133), [#142](https://github.com/lambdasistemi/singular/issues/142), [#149](https://github.com/lambdasistemi/singular/issues/149), [#134](https://github.com/lambdasistemi/singular/issues/134), [#150](https://github.com/lambdasistemi/singular/issues/150), [#135](https://github.com/lambdasistemi/singular/issues/135), [#136](https://github.com/lambdasistemi/singular/issues/136), [#137](https://github.com/lambdasistemi/singular/issues/137), [#138](https://github.com/lambdasistemi/singular/issues/138), [#151](https://github.com/lambdasistemi/singular/issues/151), [#140](https://github.com/lambdasistemi/singular/issues/140), [#152](https://github.com/lambdasistemi/singular/issues/152), [#139](https://github.com/lambdasistemi/singular/issues/139), [#153](https://github.com/lambdasistemi/singular/issues/153), [#174 naming on registry mode](https://github.com/lambdasistemi/singular/issues/174), [#130 late retirement completion](https://github.com/lambdasistemi/singular/issues/130), [#154 registry-mode prerequisite](https://github.com/lambdasistemi/singular/issues/154).

**Now — blocked:** The full ordered-name escrow demo #141 remains blocked on its accepted registry/naming/retirement-completion/escrow/preprod prerequisites. It is later than the operator-prioritized Demo1, which proves only one open-registry key Active then Terminal. No naming, recovery, escrow or KERI outcome is accepted by Demo1.

**Acceptance:** Run the ordered-name escrow demonstration from the downloaded release archive on preprod, covering current-address payment, recovery and succession after permanent retirement; record deployed registry, naming and escrow identities.

**Dependencies:** [Run the original registry and naming lifecycle on preprod](#m1-preprod-close); [Use registry states and witness tokens across applications](#over-witness)

**Next:** After #154 acceptance, complete #174, the missed-window repair #130, escrow #152, lock/claim #139 and preprod deployment #153; replay the full connected journey from the downloaded release archive before claiming #141.

**Evidence:** No completion evidence claimed.

<a id="over-witness"></a>

### Use registry states and witness tokens across applications

**As a consumer (the escrow, cardano-keri) that must act on a key being Over, I want a token minted against the registry map proving the key is Over, so I never read the map root at the moment I use the fact, so that consumers stop racing the registry: a proof is built once, at mint, never rebuilt after every fold.**

**Tracking:** Ticketed. Registry mode and its current delivery children. The epic retains its own accepted decisions and bounded runs. [#154](https://github.com/lambdasistemi/singular/issues/154), [#156](https://github.com/lambdasistemi/singular/issues/156), [#157](https://github.com/lambdasistemi/singular/issues/157), [#158](https://github.com/lambdasistemi/singular/issues/158), [#173](https://github.com/lambdasistemi/singular/issues/173), [#177](https://github.com/lambdasistemi/singular/issues/177), [#178](https://github.com/lambdasistemi/singular/issues/178), [#179](https://github.com/lambdasistemi/singular/issues/179), [#183](https://github.com/lambdasistemi/singular/issues/183), [#190](https://github.com/lambdasistemi/singular/issues/190), [#194](https://github.com/lambdasistemi/singular/issues/194), [#195](https://github.com/lambdasistemi/singular/issues/195), [#202](https://github.com/lambdasistemi/singular/issues/202), [#209](https://github.com/lambdasistemi/singular/issues/209), [#211](https://github.com/lambdasistemi/singular/issues/211), [#213](https://github.com/lambdasistemi/singular/issues/213), [#214](https://github.com/lambdasistemi/singular/issues/214), [#218](https://github.com/lambdasistemi/singular/issues/218).

**Now — blocked:** Full registry-mode epic #154 remains open for witnesses, Absent custody/activation and wider conformance. Demo1 #301 is narrower and does not accept this whole story. E209/#233 is paused; other conformance follow-ups and the connected registry handoff remain open.

**Acceptance:** Verify the registry-mode epic acceptance and its cross-ticket contracts, including witness-rows from the released archive; a release alone does not close the epic.

**Dependencies:** [Run the original registry and naming lifecycle on preprod](#m1-preprod-close)

**Next:** Keep #158/#178/#179 and wider registry acceptance as later distinct work; coordinate exact cross-ticket contracts without blocking Demo1 on the whole programme.

**Evidence:** [v0.7.0 published](https://github.com/lambdasistemi/singular/releases/tag/v0.7.0), [Shared driver draft PR #193](https://github.com/lambdasistemi/singular/pull/193), [Shared driver landed in PR #193](https://github.com/lambdasistemi/singular/pull/193), [Constitution 1.1.0 landed in PR #216](https://github.com/lambdasistemi/singular/pull/216)

<a id="demo1-application-contract"></a>

### Keep Alice’s token and deposit at the application contract

**As Alice, I want to change arbitrary payload with my Cardano key while the token and original protected deposit stay locked until authorized termination, so that payload freedom cannot bypass authorization, custody or deposit release conditions.**

**Tracking:** Ticketed. Concrete encoding, approval/spending duties and reusable builders; model proofs alone do not satisfy this slice. [#310](https://github.com/lambdasistemi/singular/issues/310).

**Now — blocked:** Application model, validators, builders and ordinary CLI foundations remain landed. Complete acceptance is blocked on current provider/receipt correspondence, public fold data and the independent-actor journey. CI on main exercises the extracted archive and existing-registry refusals, but the ordinary refusal suite and several recovery scenarios are not currently covered. #310 remains open; no whole-application or live preprod acceptance follows from green main.

**Acceptance:** Round-trip protected control versus arbitrary payload, pin applied/unapplied script identities and parameter counts, test authorized update/termination and intended script refusals with accepting controls, demonstrate same-identity burn/Terminal and original-deposit release on a connected development ledger.

**Dependencies:** [Bind application proofs and ledger to the current registry](#demo1-current-root-model)

**Next:** Preserve landed application semantics; complete the public datum and provider integration and its positive/refusal evidence before the revised live checkpoint.

**Evidence:** [PR #312](https://github.com/lambdasistemi/singular/pull/312), [PR #316](https://github.com/lambdasistemi/singular/pull/316), [PR #317](https://github.com/lambdasistemi/singular/pull/317), [PR #319](https://github.com/lambdasistemi/singular/pull/319), [PR #380](https://github.com/lambdasistemi/singular/pull/380), [PR #382](https://github.com/lambdasistemi/singular/pull/382)

<a id="demo1-seed-publication"></a>

### Preserve the chosen boot seed when publishing reference scripts

**As a registry operator, I want reference-script publication to use eligible alternative funding while preserving the seed chosen for the registry boot, so that preparation cannot consume the input that determines the registry identity.**

**Tracking:** Ticketed. Landed boot-seed preservation slice, consumed by the merged ordinary CLI. The old planning draft #308 is closed. [#299](https://github.com/lambdasistemi/singular/issues/299).

**Now — landed:** The narrow boot-seed reference-publication API/test slice landed on main through PR #315 at merge commit c1532385. Its exact candidate had independent audit approval with no required findings, exact-head CI and merge guard before the owner merge. The real builder preserves a caller-selected seed while publishing scripts by consuming eligible alternative funding; component controls cover no eligible alternative, empty reservation and existing reference reuse. This landed enabler does not show that the CLI invokes it, boots a registry or completes a lifecycle.

**Acceptance:** Actual publication transaction consumes eligible alternative funding rather than the reserved boot seed; lack of an alternative refuses before submission. Empty reservation preserves existing funding behavior, and an existing matching reference is reused without submission. Execute a meaningful legacy-control regression, component/style/inventory checks and independent exact-head audit; require green CI and merge guard. Map the preserved input to subsequent boot identity derivation without claiming live boot or CLI wiring.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** The boot-seed API is consumed by the landed #299 CLI, now closed. Preserve the exact original boot identity; current full application and independent-history acceptance remain separate.

**Evidence:** [Merged PR #315 — narrow seed-publication API/tests](https://github.com/lambdasistemi/singular/pull/315)

<a id="public-history-actors"></a>

### Operate one registry without sharing another actor’s files

**As a Singular operator, I want operate one registry without sharing another actor’s files, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#371](https://github.com/lambdasistemi/singular/issues/371).

**Now — in-progress:** Public-lineage reconstruction and command routing landed through #390/#391/#392/#402/#410/#411; #434/#440 repaired the unevaluated-fold control path. The complete independent-actor outcome remains open: #419 removes the private datum dependency, #437 removes creator-file onboarding, and #396 handles concurrent bookings. Koios facts remain explicitly Unverified and sessions Unbound. Matching a replay root to a provider-supplied root is not independent ledger verification.

**Acceptance:** Rebuild usable trie/proofs from complete public lineage, resolve request data and ordered fold actions, apply accepted actions only, check each root and refuse missing/forked/inconsistent history. Demonstrate the scoped CLI journey across independent actors; do not claim ledger authentication from an unverified provider.

**Dependencies:** [Obtain ledger and trie state through an explicit backend interface](#ledger-provider-interface); [Retrieve ledger data through one shared Koios client](#koios-shared-client); [Rebuild registry tries from the full public transaction lineage](#registry-lineage-replay); [Let Bob fold Alice’s request from public data](#public-fold-inputs); [Join from the registry page without creator files](#join-from-state-token); [Settle concurrent bookings in one fold](#fold-concurrent-requests)

**Next:** Integrate the remaining public inputs and joining behavior, then demonstrate Alice and Bob on one registry with independent directories and a pinned artifact.

**Evidence:** [PR #390](https://github.com/lambdasistemi/singular/pull/390), [PR #391](https://github.com/lambdasistemi/singular/pull/391), [PR #392](https://github.com/lambdasistemi/singular/pull/392), [PR #410](https://github.com/lambdasistemi/singular/pull/410), [PR #411](https://github.com/lambdasistemi/singular/pull/411), [PR #434](https://github.com/lambdasistemi/singular/pull/434), [PR #440](https://github.com/lambdasistemi/singular/pull/440)

<a id="demo-indexer-readback"></a>

### Read the demo asset back through the local UTxO indexer

**As a Singular operator, I want read the demo asset back through the local UTxO indexer, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#351](https://github.com/lambdasistemi/singular/issues/351).

**Now — planned:** Open additional local-indexer readback work, separate from #371’s current node-less Koios backend. No preprod daemon or accepted readback is claimed.

**Acceptance:** Record exact output/datum/point and lag with honest/tampered controls; a same-node indexer is not an independent public provider.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep mapped for later intake and do not block current #371 on this additional readback.

**Evidence:** No completion evidence claimed.

<a id="negative-command-host"></a>

### Reach intended chain refusals through the negative command host

**As a Singular operator, I want reach intended chain refusals through the negative command host, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#358](https://github.com/lambdasistemi/singular/issues/358).

**Now — planned:** Open executable/refusal matrix; no active implementation lane is asserted. Source safeguards and a polite client refusal cannot substitute for the named on-chain refusal.

**Acceptance:** The same commands plus bounded attack forms reach their intended script refusal with accepting controls and truthful verdict/context evidence.

**Dependencies:** [Operate one registry without sharing another actor’s files](#public-history-actors)

**Next:** Re-intake through E301 when explicitly released and bind to the current provider/CLI interface.

**Evidence:** No completion evidence claimed.

<a id="two-player-preprod"></a>

### Record Alice and Bob operating the preprod application

**As a Singular operator, I want record Alice and Bob operating the preprod application, so that the capability and its evidence limits are explicit.**

**Tracking:** Ticketed. Current issue inventory; ticket state does not imply parent outcome acceptance. [#359](https://github.com/lambdasistemi/singular/issues/359).

**Now — blocked:** Blocked on public fold inputs, state-token onboarding, concurrent booking/fold behavior, complete independent-actor evidence and a pinned breaking release. The required rehearsal uses separate terminals, homes and initially empty registry directories. No accepted recording of that revised journey is claimed.

**Acceptance:** Run the published positive/refusal sequence from the downloaded archive with distinct actors, confirmed receipts, provider readbacks, correct costs and explicit live GO.

**Dependencies:** [Operate one registry without sharing another actor’s files](#public-history-actors); [Keep Alice’s token and deposit at the application contract](#demo1-application-contract); [Let Bob fold Alice’s request from public data](#public-fold-inputs); [Join from the registry page without creator files](#join-from-state-token); [Settle concurrent bookings in one fold](#fold-concurrent-requests); [See what a command is doing while it runs](#command-narration)

**Next:** Integrate the prerequisites, publish only through the release checkpoint, then authorize the new registry and record the two-terminal rehearsal.

**Evidence:** No completion evidence claimed.

<a id="public-fold-inputs"></a>

### Let Bob fold Alice’s request from public data

**As a registry participant, I want any folder to obtain the destination datum from the public request, so that I do not have to share a private envelope file.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#419](https://github.com/lambdasistemi/singular/issues/419).

**Now — in-progress:** The current request carries only a datum hash; another actor lacks its preimage. PR #421 remains draft, with the public model/design slice and red checks. Its development-shell failure names an upstream citation not recognized by the rename test. The complete on-chain, builder and independent-folder change has not landed.

**Acceptance:** Bob builds and submits the same admitted fold using chain data alone, with no file from Alice; bind model, encoding, validators and CLI in the same breaking release.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Complete the current owner’s implementation and checks, then integrate with joining and the actor harness.

**Evidence:** [#419](https://github.com/lambdasistemi/singular/issues/419)

<a id="join-from-state-token"></a>

### Join from the registry page without creator files

**As a new participant, I want to identify and join a registry from its state token and published release, so that I can start with an empty directory.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#437](https://github.com/lambdasistemi/singular/issues/437).

**Now — in-progress:** The current creator-file requirement is being removed. The required change makes reference scripts unspendable and discoverable and generates the registry page from chain data. No completed public onboarding outcome is claimed.

**Acceptance:** From the state token alone, derive and check the registry settings and reference scripts, render its rules/state/limits, and operate with only the participant’s wallet and Koios.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Finish the existing slice and any outstanding failure-semantics ruling; integrate in the same breaking release as public request data.

**Evidence:** [#437](https://github.com/lambdasistemi/singular/issues/437)

<a id="fold-concurrent-requests"></a>

### Settle concurrent bookings in one fold

**As a registry processor, I want to fold all pending foldable requests in one transaction, so that Alice and Bob do not block each other by booking together.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#396](https://github.com/lambdasistemi/singular/issues/396).

**Now — in-progress:** The current CLI rejects multiple pending requests as concurrent-writer. The model and implementation work is active; complete batch journal, settlement and interruption recovery evidence has not landed.

**Acceptance:** One fold settles two actors’ requests with owner-bound payouts, excludes and names expired requests, and reconciles every included request after interruption.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Complete the current model/implementation mapping and the batch recovery controls.

**Evidence:** [#396](https://github.com/lambdasistemi/singular/issues/396)

<a id="command-narration"></a>

### See what a command is doing while it runs

**As a demo participant, I want live protocol narration with identities and elapsed time, so that I can distinguish a wait, a refusal and a completed transaction.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#416](https://github.com/lambdasistemi/singular/issues/416).

**Now — in-progress:** PR #418 remains a draft on its older public head while the existing lane develops typed tracing. The required levels, text/JSON renderers and stderr/file/socket sinks are not claimed delivered.

**Acceptance:** All eight commands expose the agreed tracing controls; rendered facts agree with receipts and disclose no key material or provider credentials.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Complete the typed event integration and exact-head checks; use the accepted narration in the rehearsal.

**Evidence:** [#416](https://github.com/lambdasistemi/singular/issues/416)

<a id="create-funding-preflight"></a>

### Refuse insufficient publication funding before creating a registry

**As a registry creator, I want preview and create to detect insufficient publication funding before boot, so that I do not leave a permanent partly published registry.**

**Tracking:** Ticketed. Current delivery scope, including related issues without a GitHub milestone assignment. Ticket status is not outcome acceptance. [#406](https://github.com/lambdasistemi/singular/issues/406).

**Now — planned:** The open defect records create booting before a later reference-script publication finds insufficient funding; preview can incorrectly report no refusal. No repair is claimed.

**Acceptance:** Preview and execution reject the same insufficient funding before irreversible boot, with an accepting funded control.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Coordinate this open funding obligation with state-token creation and reference-script publication.

**Evidence:** [#406](https://github.com/lambdasistemi/singular/issues/406)

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `ca689022b083f2623d58d5e2a0fcb48c015fb47fd076650defe14feb3fe72117`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
