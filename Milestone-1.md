# Permanent two-edge registry for KERI, with Demo 1

Last reconciled: **2026-10-08T15:42:20Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/1).

As a KERI integrator, I want a permanent registry that admits only register (insertActive) and permanent termination (updateTerminal), shown through Demo 1, so that later Singular capabilities never change my instance. Scope settled 8 October 2026; see the [delivery roadmap](Project-roadmap).

**Closing bar:** the open-datum demos are complete: the Demo 1 application runs on preprod against the restricted contract, and protected rejection has landed. KERI's own integration is not a condition of this milestone. Payload updates are application spends, not registry edges. Registries made by earlier releases are abandoned when identities change.

**Rehearsable today on preprod (current broad contract):** create (fragile), register name and payload, token payload update, Bob refused on Alice's payload, Bob joins by token (devnet-proven only), Bob books and folds alone, Alice terminates with deposit returned. **Not yet:** both requests pending at once, protected rejection, the page from chain, and chain refusals through the negative host.

**Sequence:** restricted contract (#505) with the deferred-edge check (#506), then protected rejection with a second identity change, then the two-player rehearsal and packaging.

**Moved out of this milestone on 8 October:** [#449](https://github.com/lambdasistemi/singular/issues/449) and [#517](https://github.com/lambdasistemi/singular/issues/517) to the tooling milestone; [#482](https://github.com/lambdasistemi/singular/issues/482) to assurance refinements. Every open issue in the milestone maps to a story below; none is excluded. The earlier 65-story register is replaced: its delivered naming and simulation history remains in the wiki history and the published releases.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title Permanent two-edge registry for KERI, with Demo 1 - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Permanent two-edge contract
    Keep the broader registry work for a later release [landed] :done, preserve-broader-work, 2025-01-01, 1d
    Run a contract that admits only register and terminate [in-progress] :active, restrict-runnable-contract, 2025-01-02, 1d
    See every deferred edge refused by the packaged contract [planned] :deferred-edges-refuse, 2025-01-03, 1d
    Keep registries made by earlier releases working [superseded] :abandon-earlier-registries, 2025-01-01, 1d
    Integrate Singular inside KERI [superseded] :keri-integration, 2025-01-01, 1d
    Read the registry interface in the documentation [planned] :registry-interface-docs, 2025-01-03, 1d
    section Open-datum application and protected requests
    Register a name with a payload and update it [in-progress] :active, register-and-update-payload, 2025-01-03, 1d
    Terminate permanently and get the deposit back [in-progress] :active, terminate-with-deposit, 2025-01-05, 1d
    Define protected rejection in the Lean model [review] :protected-rejection-model, 2025-01-03, 1d
    Refuse unjustified rejection on chain [blocked] :crit, protected-rejection-enforced, 2025-01-04, 1d
    section Independent actors from public chain data
    Join a registry from its state token alone [landed] :done, join-from-state-token, 2025-01-01, 1d
    Run every command against live Koios [in-progress] :active, live-koios-client, 2025-01-01, 1d
    Publish missing reference scripts safely [in-progress] :active, publish-reference-scripts, 2025-01-02, 1d
    Retire reference carriers I own [planned] :retire-owned-carriers, 2025-01-03, 1d
    Read the registry page generated from chain [planned] :registry-page-from-chain, 2025-01-04, 1d
    Prove two actors share no directory [in-progress] :active, independent-actor-harness, 2025-01-02, 1d
    Fold every settleable pending request at once [planned] :fold-every-settleable, 2025-01-01, 1d
    Admit a request only inside its processing window [planned] :processing-window-admission, 2025-01-02, 1d
    section Demo 1 rehearsal and packaging
    Create a registry without stranded runs [planned] :create-registry-reliably, 2025-01-01, 1d
    Let the chain refuse a forbidden transaction [planned] :negative-host, 2025-01-03, 1d
    Act on the 7 October rehearsal findings [in-progress] :active, rehearsal-findings, 2025-01-01, 1d
    Clean up the preprod registries left by earlier attempts [planned] :clean-up-preprod, 2025-01-01, 1d
    Rehearse Demo 1 with Alice and Bob on preprod [planned] :two-player-rehearsal, 2025-01-06, 1d
    Run Demo 1 on preprod against the restricted contract [planned] :demo1-on-restricted-contract, 2025-01-07, 1d
    section Speed and readable command output
    Wait less for confirmations [landed] :done, reduce-waiting, 2025-01-01, 1d
    Shorten the evidence campaign [review] :faster-evidence-campaign, 2025-01-01, 1d
    Watch commands narrate their protocol activity [planned] :live-narration, 2025-01-01, 1d
    Keep the command journal bounded [planned] :bounded-journal, 2025-01-01, 1d
    Decide whether a failed trace file warns [decision] :crit, trace-warning, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Permanent two-edge contract

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Keep the broader registry work for a later release](#preserve-broader-work) | enabler | Ticketed — [#504 preserve broader work](https://github.com/lambdasistemi/singular/issues/504), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) | landed | Epic #507 owner |
| [Run a contract that admits only register and terminate](#restrict-runnable-contract) | product | Ticketed — [#505 restrict the runnable contract](https://github.com/lambdasistemi/singular/issues/505), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) | in-progress | Epic #507 owner |
| [See every deferred edge refused by the packaged contract](#deferred-edges-refuse) | enabler | Ticketed — [#506 verify deferred-edge refusals](https://github.com/lambdasistemi/singular/issues/506), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) | planned | Epic #507 owner |
| [Keep registries made by earlier releases working](#abandon-earlier-registries) | operation | Decision — [#480 earlier-release registries](https://github.com/lambdasistemi/singular/issues/480) | superseded | Project owner (ruling 8 October 2026) |
| [Integrate Singular inside KERI](#keri-integration) | outcome | Decision | superseded | Project owner (ruling 8 October 2026) |
| [Read the registry interface in the documentation](#registry-interface-docs) | enabler | Ticketed — [#159 interface page](https://github.com/lambdasistemi/singular/issues/159), [#162 align the site](https://github.com/lambdasistemi/singular/issues/162) | planned | Milestone 1 owner |

<a id="preserve-broader-work"></a>

### Keep the broader registry work for a later release

**As a future registry consumer, I want the five deferred edges, their Lean model, validators, candidates and evidence kept on a permanent branch with a recoverable manifest, so that restricting the first contract loses no work the registry-extension milestone will reuse.**

**Tracking:** Ticketed. First of three serial children of the bounded-contract epic. [#504 preserve broader work](https://github.com/lambdasistemi/singular/issues/504), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507).

**Now — landed:** Merged on 8 October. The broader sources, candidates and evidence are preserved and excluded from cleanup.

**Acceptance:** Exact Lean and on-chain source, relevant candidates and evidence retained on a remote branch with a manifest that restores them.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None for this story; the restriction builds on it.

**Evidence:** [PR #510 preserve broader registry sources and candidates](https://github.com/lambdasistemi/singular/pull/510)

<a id="restrict-runnable-contract"></a>

### Run a contract that admits only register and terminate

**As a KERI integrator, I want the deployed registry to admit only insertActive (register) and updateTerminal (permanent termination), so that later Singular capabilities cannot change what my instance accepts.**

**Tracking:** Ticketed. Second serial child. Lean boundary first, then compiled admission, builders, codecs and identities, reusing Demo 1. [#505 restrict the runnable contract](https://github.com/lambdasistemi/singular/issues/505), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507).

**Now — in-progress:** In progress. The restriction produces new script identities, so registries made by earlier releases do not carry over (see the abandonment ruling). Protected rejection lands after this, with a second identity change.

**Acceptance:** Lean admits exactly the two edges; compiled validators, builders and codecs agree; new identities are bound to the release; Demo 1 runs on them.

**Dependencies:** [Keep the broader registry work for a later release](#preserve-broader-work)

**Next:** Finish and merge #505; the deferred-edge refusal check runs in the same cycle.

**Evidence:** No completion evidence claimed.

<a id="deferred-edges-refuse"></a>

### See every deferred edge refused by the packaged contract

**As a KERI integrator, I want packaged evidence that each of the five deferred edges is refused, including independent transactions, alternate paths and mixed batches, so that the two-edge boundary is enforced by the contract, not by a hidden CLI command.**

**Tracking:** Ticketed. Third serial child, delivered in the same cycle as the restriction. [#506 verify deferred-edge refusals](https://github.com/lambdasistemi/singular/issues/506), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507).

**Now — planned:** Waits on the restricted contract.

**Acceptance:** Allowed behaviour reproduced and an intended refusal shown for each deferred edge, with accepting controls, against the packaged artifact.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** Start alongside #505 once its identities are fixed.

**Evidence:** No completion evidence claimed.

<a id="abandon-earlier-registries"></a>

### Keep registries made by earlier releases working

**As an operator of an earlier preprod registry, I want registries made by earlier releases to keep working after the script identities change, so that earlier deployments are not stranded.**

**Tracking:** Decision. Ruled 8 October: registries made by earlier releases are abandoned when identities change; #480 closed as not planned. [#480 earlier-release registries](https://github.com/lambdasistemi/singular/issues/480).

**Now — superseded:** Superseded by ruling. Earlier registries are abandoned rather than migrated; their cleanup on preprod is a rehearsal chore (#481).

**Acceptance:** None; no compatibility work is required for the first milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None.

**Evidence:** No completion evidence claimed.

<a id="keri-integration"></a>

### Integrate Singular inside KERI

**As a KERI integrator, I want a demonstrated KERI integration consuming the two-edge registry, so that KERI itself proves the registry fits.**

**Tracking:** Decision. Ruled 8 October: KERI integration is not a first-milestone condition; the open-datum demos close the milestone.

**Now — superseded:** Not required for this milestone. The milestone closes on the Demo 1 open-datum application against the restricted contract.

**Acceptance:** None in this milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="registry-interface-docs"></a>

### Read the registry interface in the documentation

**As a KERI integrator, I want one documentation page and an aligned site describing the registry interface as delivered, so that I can integrate without following the design conversation.**

**Tracking:** Ticketed. Both tickets were written against the seven-edge interface; they need re-scoping to the two-edge contract and the later extensions. [#159 interface page](https://github.com/lambdasistemi/singular/issues/159), [#162 align the site](https://github.com/lambdasistemi/singular/issues/162).

**Now — planned:** Not started. Ticket text still describes all seven edges as the target.

**Acceptance:** Docs state the two delivered edges, mark the five deferred edges as later, and do not claim unimplemented behaviour.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** Re-scope #159 and #162 after the restricted contract merges.

**Evidence:** No completion evidence claimed.

## Open-datum application and protected requests

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Register a name with a payload and update it](#register-and-update-payload) | product | Ticketed — [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310), [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301) | in-progress | Epic #301 owner |
| [Terminate permanently and get the deposit back](#terminate-with-deposit) | product | Ticketed — [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310) | in-progress | Epic #301 owner |
| [Define protected rejection in the Lean model](#protected-rejection-model) | enabler | Ticketed — [#494 Lean admission](https://github.com/lambdasistemi/singular/issues/494), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498) | review | Milestone 1 owner |
| [Refuse unjustified rejection on chain](#protected-rejection-enforced) | product | Ticketed — [#495 validators](https://github.com/lambdasistemi/singular/issues/495), [#496 evidence through the fold](https://github.com/lambdasistemi/singular/issues/496), [#497 verification](https://github.com/lambdasistemi/singular/issues/497), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498) | blocked | Milestone 1 owner |

<a id="register-and-update-payload"></a>

### Register a name with a payload and update it

**As Alice, I want to register my key with an arbitrary payload and later update that payload with my key, while Bob is refused on my payload, so that my application data stays under my control without any registry edge.**

**Tracking:** Ticketed. Payload updates are application spends, not registry edges. Slice: registration and payload update. [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310), [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301).

**Now — in-progress:** Rehearsable today on preprod against the current broad contract: register name and payload, token payload update, Bob refused on Alice's payload. Must be shown again on the restricted contract identities.

**Acceptance:** On the restricted contract: register, update payload with the controlling key, unauthorized update refused, token and protected fields preserved.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** Re-run on the restricted contract once #505 merges.

**Evidence:** [#484 rehearsal findings, 7 October](https://github.com/lambdasistemi/singular/issues/484)

<a id="terminate-with-deposit"></a>

### Terminate permanently and get the deposit back

**As Alice, I want to terminate my registration permanently and recover the protected deposit, so that termination is final and costs me nothing beyond fees.**

**Tracking:** Ticketed. Slice: termination and protected deposit. The remaining protected-deposit part of #310 follows the same sequence as protected rejection. [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310).

**Now — in-progress:** Rehearsable today on the broad contract: Alice terminates and the deposit returns. The remaining protected-deposit work lands after #505, in the protected rejection sequence.

**Acceptance:** On the restricted contract: token burned through updateTerminal, Terminal observed, original deposit returned, early withdrawal refused.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract); [Refuse unjustified rejection on chain](#protected-rejection-enforced)

**Next:** Follow #505, then protected rejection.

**Evidence:** [#484 rehearsal findings, 7 October](https://github.com/lambdasistemi/singular/issues/484)

<a id="protected-rejection-model"></a>

### Define protected rejection in the Lean model

**As Bob, I want the model to admit a rejection of my request only with proof that it is justified, so that a processor cannot cancel my request and collect its tip without cause.**

**Tracking:** Ticketed. First child of protected rejection; a first-milestone closing condition. [#494 Lean admission](https://github.com/lambdasistemi/singular/issues/494), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498).

**Now — review:** PR #508 is pushed and held from merging; it must not land before #505. Its latest run has failing checks (conformance devnet rows, development shell, theorem coverage).

**Acceptance:** Lean rejection admission requires proof; theorems and conformance rows updated; required checks green.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** Hold until #505 merges, then rebase and repair the failing checks.

**Evidence:** [PR #508 proof-backed rejection in Lean](https://github.com/lambdasistemi/singular/pull/508)

<a id="protected-rejection-enforced"></a>

### Refuse unjustified rejection on chain

**As Bob, I want the state and request validators to refuse an unjustified rejection, shown through the production fold and the packaged CLI, so that the protection holds on chain, not only in the model.**

**Tracking:** Ticketed. Remaining children of protected rejection; brings a second identity change after #505. [#495 validators](https://github.com/lambdasistemi/singular/issues/495), [#496 evidence through the fold](https://github.com/lambdasistemi/singular/issues/496), [#497 verification](https://github.com/lambdasistemi/singular/issues/497), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498).

**Now — blocked:** Blocked: validator work (#495) is barred until #505 merges; evidence and verification follow it.

**Acceptance:** Validators refuse unjustified rejection with accepting controls; evidence built through the production fold; model, validators and packaged CLI agree.

**Dependencies:** [Define protected rejection in the Lean model](#protected-rejection-model)

**Next:** Start #495 after #505 merges and the Lean model lands.

**Evidence:** No completion evidence claimed.

## Independent actors from public chain data

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Join a registry from its state token alone](#join-from-state-token) | product | Ticketed — [#501 join from state token](https://github.com/lambdasistemi/singular/issues/501), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371) | landed | Epic #371 owner |
| [Run every command against live Koios](#live-koios-client) | enabler | Ticketed — [#389 live Koios client](https://github.com/lambdasistemi/singular/issues/389) | in-progress | Epic #371 owner |
| [Publish missing reference scripts safely](#publish-reference-scripts) | product | Ticketed — [#471 publish reference scripts](https://github.com/lambdasistemi/singular/issues/471), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437) | in-progress | Epic #371 owner |
| [Retire reference carriers I own](#retire-owned-carriers) | product | Ticketed — [#502 retire owned carriers](https://github.com/lambdasistemi/singular/issues/502), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437) | planned | Epic #371 owner |
| [Read the registry page generated from chain](#registry-page-from-chain) | product | Ticketed — [#503 page from chain](https://github.com/lambdasistemi/singular/issues/503), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437) | planned | Epic #371 owner |
| [Prove two actors share no directory](#independent-actor-harness) | enabler | Ticketed — [#381 independent-actor harness](https://github.com/lambdasistemi/singular/issues/381), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371) | in-progress | Epic #371 owner |
| [Fold every settleable pending request at once](#fold-every-settleable) | product | Ticketed — [#518 fold every settleable pending](https://github.com/lambdasistemi/singular/issues/518), [#396 original fold-every-pending ticket](https://github.com/lambdasistemi/singular/issues/396) | planned | Epic #371 owner |
| [Admit a request only inside its processing window](#processing-window-admission) | product | Ticketed — [#519 processing-window admission](https://github.com/lambdasistemi/singular/issues/519) | planned | Epic #371 owner |

<a id="join-from-state-token"></a>

### Join a registry from its state token alone

**As Bob, I want to join, book, fold and inspect a registry using only its state token, my wallet and Koios, so that I need no files from the registry creator.**

**Tracking:** Ticketed. First of four serial children of #437. [#501 join from state token](https://github.com/lambdasistemi/singular/issues/501), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371).

**Now — landed:** Merged 8 October. Bob joins by token and books and folds alone; proven on devnet only, not yet on preprod.

**Acceptance:** Join, book, fold and inspect from token, release and public data, with no creator files or reference hints.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Show it on preprod in the next rehearsal.

**Evidence:** [PR #476 join, book, fold and inspect from a state token](https://github.com/lambdasistemi/singular/pull/476)

<a id="live-koios-client"></a>

### Run every command against live Koios

**As Alice, I want to run registry commands with only singular, a wallet and a Koios URL, with every fact reported unverified with its session, so that no node and no shared directory are needed.**

**Tracking:** Ticketed. Reopened; evidence retention for create previews merged 7 October. [#389 live Koios client](https://github.com/lambdasistemi/singular/issues/389).

**Now — in-progress:** Live Koios routing is in use; the ticket was reopened for remaining evidence gaps.

**Acceptance:** Commands read, replay and submit through live Koios, with recorded and live responses sharing one client and decoder.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Close the remaining evidence gaps named on #389.

**Evidence:** [PR #499 preserve session evidence for local-key create previews](https://github.com/lambdasistemi/singular/pull/499)

<a id="publish-reference-scripts"></a>

### Publish missing reference scripts safely

**As Bob, I want to publish or restore missing reference scripts explicitly, funded so my token holdings and carriers are never spent by accident, so that a fold never fails for want of a reference script.**

**Tracking:** Ticketed. Second child of #437. [#471 publish reference scripts](https://github.com/lambdasistemi/singular/issues/471), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437).

**Now — in-progress:** Draft PR #516 open.

**Acceptance:** Explicit publish and restore with protected wallet funding, followed by a successful consuming fold.

**Dependencies:** [Join a registry from its state token alone](#join-from-state-token)

**Next:** Complete the draft.

**Evidence:** [PR #516 publish reference scripts with protected wallet funding (draft)](https://github.com/lambdasistemi/singular/pull/516)

<a id="retire-owned-carriers"></a>

### Retire reference carriers I own

**As Bob, I want to retire reference-script carriers I own and recover their funds, then restore and fold again, so that publication does not lock my funds forever.**

**Tracking:** Ticketed. Third child of #437. [#502 retire owned carriers](https://github.com/lambdasistemi/singular/issues/502), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437).

**Now — planned:** Not started.

**Acceptance:** Owned carriers retired with assets returned; missing, restore and fold demonstrated; ordinary funding protection unchanged.

**Dependencies:** [Publish missing reference scripts safely](#publish-reference-scripts)

**Next:** Start after #471.

**Evidence:** No completion evidence claimed.

<a id="registry-page-from-chain"></a>

### Read the registry page generated from chain

**As Alice, I want the packaged CLI to generate the registry page from public replay, so that Alice and Bob see the same registry with only a web page, Koios and a wallet.**

**Tracking:** Ticketed. Fourth child of #437. [#503 page from chain](https://github.com/lambdasistemi/singular/issues/503), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437).

**Now — planned:** Not started; not yet rehearsable.

**Acceptance:** The packaged CLI generates the release-bound page from public replay and it matches the chain.

**Dependencies:** [Retire reference carriers I own](#retire-owned-carriers)

**Next:** Start after #502.

**Evidence:** No completion evidence claimed.

<a id="independent-actor-harness"></a>

### Prove two actors share no directory

**As a demo reviewer, I want evidence that Alice and Bob rebuild registry state from provider history with no shared directory, so that independence is demonstrated, not asserted.**

**Tracking:** Ticketed. Consumes the joined journey from #501. [#381 independent-actor harness](https://github.com/lambdasistemi/singular/issues/381), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371).

**Now — in-progress:** Draft PR #433, now unblocked by the join-from-token merge.

**Acceptance:** Two actors in separate empty directories rebuild the same tries from provider history, with controls.

**Dependencies:** [Join a registry from its state token alone](#join-from-state-token)

**Next:** Rebase on main and complete PR #433.

**Evidence:** [PR #433 independent actors and public replay (draft)](https://github.com/lambdasistemi/singular/pull/433)

<a id="fold-every-settleable"></a>

### Fold every settleable pending request at once

**As a processor, I want one fold transaction to settle every settleable pending request, whoever booked it, naming each one left out and why, so that two users booking at the same moment do not block each other.**

**Tracking:** Ticketed. #396 was re-cut into #518 then #519; its PR #469 is closed. #396 stays open as the original requirement. [#518 fold every settleable pending](https://github.com/lambdasistemi/singular/issues/518), [#396 original fold-every-pending ticket](https://github.com/lambdasistemi/singular/issues/396).

**Now — planned:** Not yet rehearsable: both requests pending at once is refused today.

**Acceptance:** Fold settles all settleable pending requests in one transaction; receipt names settled and excluded requests with reasons.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Start #518.

**Evidence:** No completion evidence claimed.

<a id="processing-window-admission"></a>

### Admit a request only inside its processing window

**As a processor, I want a fold to include a request only while it is inside its processing window, judged against the transaction validity bound, so that batching never breaks the window rules.**

**Tracking:** Ticketed. Follows #518. [#519 processing-window admission](https://github.com/lambdasistemi/singular/issues/519).

**Now — planned:** Not started.

**Acceptance:** Lean, off-chain builder and validators agree on window admission; a batch never consumes an output it creates.

**Dependencies:** [Fold every settleable pending request at once](#fold-every-settleable)

**Next:** Start after #518.

**Evidence:** No completion evidence claimed.

## Demo 1 rehearsal and packaging

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Create a registry without stranded runs](#create-registry-reliably) | product | Ticketed — [#406 funding checked one script at a time](https://github.com/lambdasistemi/singular/issues/406), [#478 partial run](https://github.com/lambdasistemi/singular/issues/478), [#479 too-small outputs](https://github.com/lambdasistemi/singular/issues/479) | planned | Epic #371 owner |
| [Let the chain refuse a forbidden transaction](#negative-host) | enabler | Ticketed — [#358 singular-negative host](https://github.com/lambdasistemi/singular/issues/358) | planned | Epic #371 owner |
| [Act on the 7 October rehearsal findings](#rehearsal-findings) | operation | Ticketed — [#484 rehearsal findings](https://github.com/lambdasistemi/singular/issues/484) | in-progress | Epic #301 owner |
| [Clean up the preprod registries left by earlier attempts](#clean-up-preprod) | operation | Ticketed — [#481 preprod cleanup](https://github.com/lambdasistemi/singular/issues/481) | planned | Epic #301 owner |
| [Rehearse Demo 1 with Alice and Bob on preprod](#two-player-rehearsal) | operation | Ticketed — [#359 two-player rehearsal](https://github.com/lambdasistemi/singular/issues/359) | planned | Epic #301 owner |
| [Run Demo 1 on preprod against the restricted contract](#demo1-on-restricted-contract) | outcome | Ticketed — [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#300 pinned archive and preprod evidence](https://github.com/lambdasistemi/singular/issues/300) | planned | Epic #301 owner |

<a id="create-registry-reliably"></a>

### Create a registry without stranded runs

**As a demo operator, I want registry create to fund publications from suitable outputs, check funding for all scripts up front, and leave a run that can be used or resumed, so that the next rehearsal starts from a working registry.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October; they block the next rehearsal. [#406 funding checked one script at a time](https://github.com/lambdasistemi/singular/issues/406), [#478 partial run](https://github.com/lambdasistemi/singular/issues/478), [#479 too-small outputs](https://github.com/lambdasistemi/singular/issues/479).

**Now — planned:** Create is fragile on preprod today.

**Acceptance:** Create succeeds from an ordinary wallet or refuses before booting; a partial run is usable or resumable.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Fix before the next rehearsal.

**Evidence:** No completion evidence claimed.

<a id="negative-host"></a>

### Let the chain refuse a forbidden transaction

**As a demo reviewer, I want the singular-negative host to submit transactions the CLI would refuse, so the chain itself refuses them, so that refusals are shown at the contract, not only in the CLI.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October. [#358 singular-negative host](https://github.com/lambdasistemi/singular/issues/358).

**Now — planned:** Not yet rehearsable.

**Acceptance:** Each refused subcommand reaches the chain and is refused by the intended script.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** Schedule after the restricted contract identities are fixed.

**Evidence:** No completion evidence claimed.

<a id="rehearsal-findings"></a>

### Act on the 7 October rehearsal findings

**As a demo operator, I want every finding of the 7 October preprod rehearsal mapped to a ticket or ruled out, so that the next rehearsal does not repeat known failures.**

**Tracking:** Ticketed. Findings record; carries no milestone on GitHub. [#484 rehearsal findings](https://github.com/lambdasistemi/singular/issues/484).

**Now — in-progress:** Findings recorded and mapped to tickets; several are now first-milestone stories here.

**Acceptance:** Every finding resolved or explicitly excluded.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Close as the mapped tickets land.

**Evidence:** No completion evidence claimed.

<a id="clean-up-preprod"></a>

### Clean up the preprod registries left by earlier attempts

**As a demo operator, I want the registries left by the 7 October attempts cleaned up and their funds recovered, so that preprod holds only the registry the demo uses.**

**Tracking:** Ticketed. Earlier-release registries are abandoned by ruling; this recovers what can be recovered. [#481 preprod cleanup](https://github.com/lambdasistemi/singular/issues/481).

**Now — planned:** Not started.

**Acceptance:** Each left-over registry is inventoried and closed or recorded as unrecoverable.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Run before the authorized new preprod registry.

**Evidence:** No completion evidence claimed.

<a id="two-player-rehearsal"></a>

### Rehearse Demo 1 with Alice and Bob on preprod

**As a demo reviewer, I want a recorded two-player rehearsal on preprod with singular and singular-negative, so that the demo is proven end to end before packaging.**

**Tracking:** Ticketed. Rehearsal only; packaging is separate. [#359 two-player rehearsal](https://github.com/lambdasistemi/singular/issues/359).

**Now — planned:** Waits on the restricted contract, independent actors, batch fold and the negative host.

**Acceptance:** Alice and Bob in separate empty directories run the full journey on the restricted contract, with refusals shown by the chain.

**Dependencies:** [Create a registry without stranded runs](#create-registry-reliably); [Let the chain refuse a forbidden transaction](#negative-host); [Clean up the preprod registries left by earlier attempts](#clean-up-preprod); [Prove two actors share no directory](#independent-actor-harness); [Read the registry page generated from chain](#registry-page-from-chain); [Admit a request only inside its processing window](#processing-window-admission); [Register a name with a payload and update it](#register-and-update-payload); [Terminate permanently and get the deposit back](#terminate-with-deposit); [See every deferred edge refused by the packaged contract](#deferred-edges-refuse)

**Next:** Schedule once its dependencies land.

**Evidence:** No completion evidence claimed.

<a id="demo1-on-restricted-contract"></a>

### Run Demo 1 on preprod against the restricted contract

**As a KERI integrator, I want the Demo 1 open-datum application packaged and run on preprod against the two-edge contract, so that the first milestone closes on a demonstrated permanent registry.**

**Tracking:** Ticketed. The milestone closing bar. Protected rejection is also a closing condition. [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#300 pinned archive and preprod evidence](https://github.com/lambdasistemi/singular/issues/300).

**Now — planned:** Not yet: depends on the restricted contract, protected rejection and the rehearsal.

**Acceptance:** Pinned application archive, preprod transactions and readbacks for register, payload update, refusals and termination with deposit return, bound to the restricted contract.

**Dependencies:** [Rehearse Demo 1 with Alice and Bob on preprod](#two-player-rehearsal); [Refuse unjustified rejection on chain](#protected-rejection-enforced); [Read the registry interface in the documentation](#registry-interface-docs)

**Next:** Package after the rehearsal passes.

**Evidence:** No completion evidence claimed.

## Speed and readable command output

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Wait less for confirmations](#reduce-waiting) | product | Ticketed — [#509 reduce waiting](https://github.com/lambdasistemi/singular/issues/509) | landed | Milestone 1 owner |
| [Shorten the evidence campaign](#faster-evidence-campaign) | enabler | Ticketed — [PR #515 speed up evidence copies](https://github.com/lambdasistemi/singular/pull/515) | review | Milestone 1 owner |
| [Watch commands narrate their protocol activity](#live-narration) | product | Ticketed — [#416 live narration](https://github.com/lambdasistemi/singular/issues/416) | planned | Epic #371 owner |
| [Keep the command journal bounded](#bounded-journal) | enabler | Ticketed — [#477 journal growth](https://github.com/lambdasistemi/singular/issues/477) | planned | Epic #371 owner |
| [Decide whether a failed trace file warns](#trace-warning) | operation | Decision — [#483 trace warning](https://github.com/lambdasistemi/singular/issues/483) | decision | Epic #371 owner |

<a id="reduce-waiting"></a>

### Wait less for confirmations

**As a demo reviewer, I want commands to wait less for confirmation, with bounded query overhead, so that the demo runs at a watchable pace.**

**Tracking:** Ticketed. Closed by PR #512. [#509 reduce waiting](https://github.com/lambdasistemi/singular/issues/509).

**Now — landed:** Merged 8 October.

**Acceptance:** Confirmation waiting reduced with measured query overhead.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None.

**Evidence:** [PR #512 reduce confirmation waiting](https://github.com/lambdasistemi/singular/pull/512)

<a id="faster-evidence-campaign"></a>

### Shorten the evidence campaign

**As a Singular developer, I want the evidence campaign to run faster with stable recovery fixtures, so that each change gets its evidence sooner.**

**Tracking:** Ticketed. Pull request only, following #509. [PR #515 speed up evidence copies](https://github.com/lambdasistemi/singular/pull/515).

**Now — review:** PR #515 in CI; reported reduction from 548 s to 398 s.

**Acceptance:** Campaign faster with all required checks green.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Merge when CI is green.

**Evidence:** No completion evidence claimed.

<a id="live-narration"></a>

### Watch commands narrate their protocol activity

**As a demo reviewer, I want commands to narrate live, grouped by registry, request, edge and transaction, so that the audience follows what happens on chain.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October. [#416 live narration](https://github.com/lambdasistemi/singular/issues/416).

**Now — planned:** Not started.

**Acceptance:** Each command narrates its protocol steps live in the stated grouping.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Schedule under epic #371.

**Evidence:** No completion evidence claimed.

<a id="bounded-journal"></a>

### Keep the command journal bounded

**As a demo operator, I want the command journal not to keep every raw provider answer, so that long runs do not grow without bound.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October. [#477 journal growth](https://github.com/lambdasistemi/singular/issues/477).

**Now — planned:** Not started.

**Acceptance:** Journal size bounded while replay evidence is preserved.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Schedule under epic #371.

**Evidence:** No completion evidence claimed.

<a id="trace-warning"></a>

### Decide whether a failed trace file warns

**As a demo operator, I want a decision on whether a failed trace file write warns on stderr, so that trace failures are neither silent nor noisy by accident.**

**Tracking:** Decision. Moved under epic #371 on 8 October. [#483 trace warning](https://github.com/lambdasistemi/singular/issues/483).

**Now — decision:** Open decision.

**Acceptance:** Decision recorded and implemented.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Epic #371 owner decides.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `d8e7318009ba132f3de2600e0224d489d5e77cadb846152b8fb1dbeb1af14bbd`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
