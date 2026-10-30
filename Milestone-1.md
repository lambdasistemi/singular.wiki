# Permanent two-edge registry for KERI, with Demo 1

Last reconciled: **2026-10-28T17:00:00Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/1).

As a KERI integrator, I want a permanent registry of unique keys that admits only registration and permanent termination, shown through Demo 1, so that later Singular capabilities never change my instance.

**The design changed on 22–26 October.** Singular is now the state of one application's keys and acts only at the fold: it creates a registry, and it folds registrations and terminations into it, minting or burning one token per key. Everything about a request belongs to the application: booking, deposits, the fold window, reclaim, cleanup, termination and who is paid what. The registry no longer carries pinned policies. Open datum is the application that ships with Singular. On 26 October the milestone was narrowed to this design alone: protected rejection, request tags and the policy-pin work were closed as superseded, and the ledger-level history guarantees ship as a stated limit of the M1 release instead of a proof ([#747](https://github.com/lambdasistemi/singular/issues/747)); their proofs moved to the assurance milestone.

**Closing bar:** the M1 release (#747) delivers the new contract line from the installed artifact: create, register, update, terminate, read a key back, shared script publications and measured batch folds, each with its refusals, and Demo 1 playing it. KERI's own integration is not a condition of this milestone.

**State on 28 October:** the new contract line is on main (epic [#731](https://github.com/lambdasistemi/singular/issues/731), [PR 763](https://github.com/lambdasistemi/singular/pull/763)) and shipped as the **0.17.0** pre-release, whose release page explains the change for users. Its commands: `singular registry create`, `singular wallet create`, `wallet address`, `wallet sign` and `singular submit`; `open-datum create`, `insert`, `fold`, `reclaim`, `cleanup`, `update` and `terminate`. A key cannot be read back yet: the reader is #744, in progress. The update and termination work (#743) is closing: the old contract line is being removed from main. Demo 1 plays 0.19.0 (singular-demo kit v0.19.0-1): every fold is a bare `open-datum fold` that finds what is pending on the chain, and it reads the key back after each change; its annotated script can pause before each step. The end-to-end checks retired with the old command line are listed for porting in #764, the negative host first. Singular is not ready for mainnet until on-chain verification and an independent audit are complete.

**Releases since 20 October:** 0.14.0 (21 October: Linux packages and a Homebrew formula with the development node, settings and the vault from the environment), 0.15.0 (21 October: payloads as plain JSON, create keeps the registry's name in the settings file), 0.16.0 (22 October: a registry address, the last release of the earlier contract) and 0.17.0 (28 October: the new contract line, pre-release).

**Moved out on 8 and 26 October:** the conformance-bible epic and the ledger-level proofs to assurance; shared scripts and reference restoration to M1.5; the registry-interface page to M2; capacity, narration, journal, cache and harness work to tooling.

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
    section Registry without pinned policies
    Prove the registry without pinned policies before building it [landed] :done, no-pin-design-proved, 2025-01-01, 1d
    Create a registry and register a key on the new design [landed] :done, no-pin-create-and-register, 2025-01-02, 1d
    Update a key's payload and terminate it permanently [in-progress] :active, no-pin-update-and-terminate, 2025-01-03, 1d
    Read a key back from the registry address [in-progress] :active, no-pin-read-a-key, 2025-01-04, 1d
    Create more registries reusing the shared script publications [planned] :no-pin-shared-publications, 2025-01-04, 1d
    Fold a batch of requests within measured network limits [planned] :no-pin-batch-fold-limits, 2025-01-04, 1d
    Bring back the end-to-end checks retired with the old command line [planned] :no-pin-port-retired-checks, 2025-01-04, 1d
    Install the M1 release of the new contract line [in-progress] :active, no-pin-m1-release, 2025-01-05, 1d
    Know that Singular is not ready for mainnet [landed] :done, not-ready-for-mainnet, 2025-01-01, 1d
    section Permanent two-edge contract
    Keep the broader registry work for a later release [landed] :done, preserve-broader-work, 2025-01-01, 1d
    Run a contract that admits only register and terminate [superseded] :restrict-runnable-contract, 2025-01-02, 1d
    See every deferred edge refused by the packaged contract [superseded] :deferred-edges-refuse, 2025-01-01, 1d
    Keep registries made by earlier releases working [superseded] :abandon-earlier-registries, 2025-01-01, 1d
    Integrate Singular inside KERI [superseded] :keri-integration, 2025-01-01, 1d
    Read the registry interface in the documentation [superseded] :registry-interface-docs, 2025-01-03, 1d
    Prove the minting policies and asset names at the ledger level [superseded] :ledger-level-guarantees, 2025-01-03, 1d
    Publish no staking validator that accepts everything [planned] :no-staking-surface, 2025-01-01, 1d
    section Open-datum application and protected requests
    Register a name with a payload and update it [superseded] :register-and-update-payload, 2025-01-03, 1d
    Terminate permanently and get the deposit back [superseded] :terminate-with-deposit, 2025-01-03, 1d
    Define protected rejection in the Lean model [superseded] :protected-rejection-model, 2025-01-03, 1d
    Refuse unjustified rejection on chain [superseded] :protected-rejection-enforced, 2025-01-01, 1d
    Every request carries a Singular-minted tag and has an exit [superseded] :request-tag, 2025-01-01, 1d
    Create a registry whose payload is written once [superseded] :write-once-registry, 2025-01-01, 1d
    Booking refuses a key the registry already holds [planned] :booking-refuses-ruled-out, 2025-01-05, 1d
    section Independent actors from public chain data
    Join a registry from its state token alone [superseded] :join-from-state-token, 2025-01-01, 1d
    Run every command against live Koios [superseded] :live-koios-client, 2025-01-01, 1d
    Publish missing reference scripts safely [superseded] :publish-reference-scripts, 2025-01-02, 1d
    Retire reference carriers I own [superseded] :retire-owned-carriers, 2025-01-03, 1d
    Read the registry page generated from chain [planned] :registry-page-from-chain, 2025-01-05, 1d
    Join from the state token alone and prove two actors share no directory [superseded] :independent-actor-harness, 2025-01-02, 1d
    Fold every settleable pending request at once [superseded] :fold-every-settleable, 2025-01-01, 1d
    Admit a request only inside its processing window [superseded] :processing-window-admission, 2025-01-02, 1d
    A command refuses a provider that serves another network [planned] :provider-network-check, 2025-01-01, 1d
    section Demo 1 rehearsal and packaging
    Create a registry without a stranded partial run [landed] :done, create-registry-reliably, 2025-01-03, 1d
    Let the chain refuse a forbidden transaction [superseded] :negative-host, 2025-01-03, 1d
    Act on the 7 October rehearsal findings [superseded] :rehearsal-findings, 2025-01-01, 1d
    Clean up the preprod registries left by earlier attempts [superseded] :clean-up-preprod, 2025-01-01, 1d
    Rehearse Demo 1 with Alice and Bob on preprod [planned] :two-player-rehearsal, 2025-01-04, 1d
    Run Demo 1 on preprod against the restricted contract [in-progress] :active, demo1-on-restricted-contract, 2025-01-05, 1d
    Every test the repository declares runs in hosted CI [landed] :done, main-tests-are-real, 2025-01-01, 1d
    Read the test suite in the documentation [superseded] :test-suite-in-docs, 2025-01-01, 1d
    Record the Demo 1 play with one command [superseded] :one-command-rehearsal, 2025-01-02, 1d
    Install the commands without Nix [delivered] :done, install-without-nix, 2025-01-01, 1d
    Follow Demo 1 on preprod literally from the docs [delivered] :done, demo1-runbook-on-preprod, 2025-01-01, 1d
    Understand a release from its page [delivered] :done, readable-release-pages, 2025-01-01, 1d
    Follow Demo 1 without jq [planned] :demo1-without-jq, 2025-01-06, 1d
    section Speed, recovery and readable command output
    Wait less for confirmations [landed] :done, reduce-waiting, 2025-01-01, 1d
    Shorten the evidence campaign [superseded] :faster-evidence-campaign, 2025-01-01, 1d
    Watch commands narrate their protocol activity [superseded] :live-narration, 2025-01-01, 1d
    Keep the command journal bounded [superseded] :bounded-journal, 2025-01-01, 1d
    Decide whether a failed trace file warns [superseded] :trace-warning, 2025-01-01, 1d
    Reuse the reconstructed registry between commands [superseded] :cached-replay, 2025-01-02, 1d
    Receipts name the right party and every transaction expires [planned] :truthful-receipts, 2025-01-01, 1d
    The Koios retry-ceiling test passes under full-suite load [landed] :done, koios-retry-flake, 2025-01-01, 1d
    The negative host and its devnets clean up after themselves and check every mutant [superseded] :negative-host-hardening, 2025-01-01, 1d
    Hosted journeys and controls fail only for product reasons [superseded] :harness-reliability, 2025-01-01, 1d
    section Registry command line and application binaries
    The registry command line is five commands applications are their own executables [superseded] :command-line-split, 2025-01-03, 1d
    The documented invocations are derived from the binaries [superseded] :documented-flags-from-binaries, 2025-01-01, 1d
    Know which release and commit I am running [delivered] :done, know-which-build, 2025-01-01, 1d
    Read help that says what each command does [landed] :done, readable-help, 2025-01-01, 1d
    Give the chain, contract and registry settings once [delivered] :done, settings-once, 2025-01-02, 1d
    section Wallets and signing
    Create a wallet and sign from an encrypted vault [landed] :done, wallet-in-a-vault, 2025-01-01, 1d
    Sign a write elsewhere and submit it without sending anything twice [landed] :done, sign-externally, 2025-01-01, 1d
    Retire the plaintext key file [planned] :retire-key-file, 2025-01-02, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Registry without pinned policies

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Prove the registry without pinned policies before building it](#no-pin-design-proved) | enabler | Ticketed — [#741 bind the identities and witness laws](https://github.com/lambdasistemi/singular/issues/741), [#731 epic: registry without pinned policies](https://github.com/lambdasistemi/singular/issues/731) | landed | Epic #731 owner |
| [Create a registry and register a key on the new design](#no-pin-create-and-register) | product | Ticketed — [#742 create a registry and register a key](https://github.com/lambdasistemi/singular/issues/742) | landed | Epic #731 owner |
| [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate) | product | Ticketed — [#743 update a holding and terminate its key](https://github.com/lambdasistemi/singular/issues/743) | in-progress | Epic #731 owner |
| [Read a key back from the registry address](#no-pin-read-a-key) | product | Ticketed — [#744 read a key from the registry address](https://github.com/lambdasistemi/singular/issues/744) | in-progress | Epic #731 owner |
| [Create more registries reusing the shared script publications](#no-pin-shared-publications) | product | Ticketed — [#745 shared application and state script publications](https://github.com/lambdasistemi/singular/issues/745) | planned | Epic #731 owner |
| [Fold a batch of requests within measured network limits](#no-pin-batch-fold-limits) | product | Ticketed — [#746 batch folds within measured limits](https://github.com/lambdasistemi/singular/issues/746) | planned | Epic #731 owner |
| [Bring back the end-to-end checks retired with the old command line](#no-pin-port-retired-checks) | enabler | Ticketed — [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764) | planned | Epic #731 owner |
| [Install the M1 release of the new contract line](#no-pin-m1-release) | outcome | Ticketed — [#747 integrate and release the new contract line](https://github.com/lambdasistemi/singular/issues/747) | in-progress | Epic #731 owner |
| [Know that Singular is not ready for mainnet](#not-ready-for-mainnet) | operation | Unticketed work | landed | Milestone 1 owner |

<a id="no-pin-design-proved"></a>

### Prove the registry without pinned policies before building it

**As a registry user, I want the redesigned registry and the open-datum lifecycle to be stated and proved in the Lean model before any validator follows them, so that the simpler design is the correctness argument, and the code has a proved model to follow.**

**Tracking:** Ticketed. First child of #731; every implementation child depends on it. [#741 bind the identities and witness laws](https://github.com/lambdasistemi/singular/issues/741), [#731 epic: registry without pinned policies](https://github.com/lambdasistemi/singular/issues/731).

**Now — landed:** Closed on 24 October: the Singular state model and the open-datum lifecycle and money models are stated and proved, with the identity and history statements the implementation binds. The history guarantees assume Cardano's script-execution rule; that assumption is published as a stated limit of the M1 release.

**Acceptance:** Model statements and proofs for genesis, registration and termination folds, the open-datum lifecycle and money, bound by exact revisions.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None; the children bind it.

**Evidence:** [#741 closed 24 October](https://github.com/lambdasistemi/singular/issues/741)

<a id="no-pin-create-and-register"></a>

### Create a registry and register a key on the new design

**As an open-datum user, I want to create a registry for open datum, book a key with its payload and deposit, and see anyone fold it into a new holding from the chain alone, or take it back myself if nobody does, so that registration needs no trusted creator file and no pinned policy, and my deposit always has a way back.**

**Tracking:** Ticketed. Child of #731. [#742 create a registry and register a key](https://github.com/lambdasistemi/singular/issues/742).

**Now — landed:** On main since 28 October through PR 763 and in the 0.17.0 pre-release: `open-datum create` (with the processing and reclaim windows fixed once), `open-datum insert`, `open-datum fold` from public chain data, `open-datum reclaim` inside the reclaim window and `open-datum cleanup` by anyone afterwards; `singular registry create` for any application policy. The issue stays open for its acceptance walk.

**Acceptance:** A devnet journey through the packaged commands: create, book, fold by another wallet from chain data alone, reclaim and cleanup, with the refusals of each phase.

**Dependencies:** [Prove the registry without pinned policies before building it](#no-pin-design-proved)

**Next:** Acceptance walk of #742 against the merged line.

**Evidence:** [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0), [registry command guide](https://lambdasistemi.github.io/singular/docs/registry-commands/)

<a id="no-pin-update-and-terminate"></a>

### Update a key's payload and terminate it permanently

**As an open-datum user, I want to replace my key's payload without any registry fold, then book its permanent termination, with my deposit going to the treasury and any folder burning the token, so that payload changes stay the application's business, and a terminated key can never be registered again.**

**Tracking:** Ticketed. Child of #731; also removes the old contract line from main. [#743 update a holding and terminate its key](https://github.com/lambdasistemi/singular/issues/743).

**Now — in-progress:** `open-datum update` and `open-datum terminate` ship in 0.17.0, and a termination is folded with `open-datum fold`. Still in progress: removing the old contract line's remaining modules, hosted jobs and models from main, the CI warnings fix, the address-level model statement and the acceptance walk.

**Acceptance:** Update and termination journeys on devnet through the packaged commands; refusals for a burn without a fold, a fold moving another key, a termination fold without its approval; the old line removed in the same change set.

**Dependencies:** [Create a registry and register a key on the new design](#no-pin-create-and-register)

**Next:** Finish the removal slices and walk the acceptance.

**Evidence:** [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="no-pin-read-a-key"></a>

### Read a key back from the registry address

**As a reader, I want to give a registry's address and a key and learn whether the key is live, which application it belongs to and what its holding says, with one asset lookup, so that I trust nothing a creator wrote, and I can tell never registered from terminated.**

**Tracking:** Ticketed. Child of #731. 0.17.0 has no reader: the earlier inspect and describe commands left with the old line. [#744 read a key from the registry address](https://github.com/lambdasistemi/singular/issues/744).

**Now — in-progress:** Started on 28 October, model first: the Lean reader is stated before the command, in a library shared by the commands.

**Acceptance:** Live, terminated and never registered answered on devnet from the address alone; wrong network, unknown state policy, a parked token and provider failure each refused, never reported as never registered; query work measured.

**Dependencies:** [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** The Lean reader, then the command.

**Evidence:** No completion evidence claimed.

<a id="no-pin-shared-publications"></a>

### Create more registries reusing the shared script publications

**As a registry creator, I want my second registry for the same application release to reuse the scripts the first one published, so that only registry-specific costs repeat.**

**Tracking:** Ticketed. Child of #731. [#745 shared application and state script publications](https://github.com/lambdasistemi/singular/issues/745).

**Now — planned:** The 0.17.0 create already finds live script copies and publishes only what is missing; the measured first-versus-later receipts and the acceptance of #745 are not started.

**Acceptance:** First and later registry receipts showing reuse by exact identity, with the costs measured.

**Dependencies:** [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** After #743.

**Evidence:** No completion evidence claimed.

<a id="no-pin-batch-fold-limits"></a>

### Fold a batch of requests within measured network limits

**As a folder, I want to find a registry's pending requests from public data, fold as many as fit, and know from measurement how large a batch the network accepts, so that folding is a market anyone can serve, with known limits.**

**Tracking:** Ticketed. Child of #731; general capacity work stays in tooling. [#746 batch folds within measured limits](https://github.com/lambdasistemi/singular/issues/746).

**Now — planned:** Not started. 0.17.0 folds the requests the folder names; discovery and the measured batch limit are this story.

**Acceptance:** A mixed batch folded on devnet by a wallet that booked none of it; refusals for another registry's request, a duplicate key and any other movement under the state policy; a measurement receipt.

**Dependencies:** [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** After #743.

**Evidence:** No completion evidence claimed.

<a id="no-pin-port-retired-checks"></a>

### Bring back the end-to-end checks retired with the old command line

**As a reviewer of a release, I want every end-to-end check the old command line had to exist again for the new commands, or be recorded as a non-goal, so that the new line proves at least what the old one proved, starting with refusals by the deployed validators.**

**Tracking:** Ticketed. Opened when the epic merged and the old checks left main's required checks. [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764).

**Now — planned:** Retired: the negative host, the Demo 1 and closed-datum journeys from the release archive, two independent actors, the public-indexer readback, one-output create, the Demo 1 refusals on one registry, the recovery hold points, the KERI-shaped consumer and the narrated registry journey. The new line keeps its packaged journey, devnet refusals, four recovery partitions and conformance devnet rows.

**Acceptance:** Each retired row ported to the new commands or recorded as a non-goal; the negative host first.

**Dependencies:** [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** The negative host on the new commands.

**Evidence:** No completion evidence claimed.

<a id="no-pin-m1-release"></a>

### Install the M1 release of the new contract line

**As an M1 user, I want to install one release that carries the approved new contract line, with existing registry addresses given an explicit compatible release, so that I move to the new line once, without an intermediate migration.**

**Tracking:** Ticketed. Child of #731. Its body still names protected rejection as a precondition; the 26 October narrowing removed it and added the stated ledger limit, so the body needs rewriting. [#747 integrate and release the new contract line](https://github.com/lambdasistemi/singular/issues/747).

**Now — in-progress:** 0.17.0 was published on 28 October as a pre-release from the merged line, with a user-facing release page. The M1 release acceptance waits for #743–#746 and #764, the stated ledger limit, and Demo 1 on the new line.

**Acceptance:** From the installed artifact: the whole new lifecycle with its refusals, contract recognition for known and unknown contracts, aggregated conformance and measurements, and the stated ledger limit.

**Dependencies:** [Read a key back from the registry address](#no-pin-read-a-key); [Create more registries reusing the shared script publications](#no-pin-shared-publications); [Fold a batch of requests within measured network limits](#no-pin-batch-fold-limits); [Bring back the end-to-end checks retired with the old command line](#no-pin-port-retired-checks)

**Next:** Rewrite #747 for the 26 October scope; then acceptance after its dependencies.

**Evidence:** [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="not-ready-for-mainnet"></a>

### Know that Singular is not ready for mainnet

**As anyone reading the documentation or a release page, I want the documentation and every release page to say plainly that Singular and open datum are not for mainnet yet, so that nobody deploys it on mainnet before on-chain verification and an independent audit are complete.**

**Tracking:** Unticketed work. Documentation change made with the epic; no ticket. Disposition: kept as a standing statement until the audit.

**Now — landed:** The documentation and the 0.17.0 release page open with the statement.

**Acceptance:** The statement appears in the README, the documentation and each release page.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep it until on-chain verification and an independent audit are complete.

**Evidence:** [documentation states it](https://github.com/lambdasistemi/singular/commit/e433152b2d3ff2e0bd39581160dd2cc78756f6e7), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

## Permanent two-edge contract

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Keep the broader registry work for a later release](#preserve-broader-work) | enabler | Ticketed — [#504 preserve broader work](https://github.com/lambdasistemi/singular/issues/504), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) | landed | Epic #507 owner |
| [Run a contract that admits only register and terminate](#restrict-runnable-contract) | product | Ticketed — [#505 restrict the runnable contract](https://github.com/lambdasistemi/singular/issues/505), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) | superseded | Epic #507 owner |
| [See every deferred edge refused by the packaged contract](#deferred-edges-refuse) | enabler | Ticketed — [#506 verify deferred-edge refusals](https://github.com/lambdasistemi/singular/issues/506), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764) | superseded | Epic #507 owner |
| [Keep registries made by earlier releases working](#abandon-earlier-registries) | operation | Decision — [#480 earlier-release registries](https://github.com/lambdasistemi/singular/issues/480) | superseded | Project owner (ruling 8 October 2026) |
| [Integrate Singular inside KERI](#keri-integration) | outcome | Decision | superseded | Project owner (ruling 8 October 2026) |
| [Read the registry interface in the documentation](#registry-interface-docs) | enabler | Ticketed — [#159 interface page (M2)](https://github.com/lambdasistemi/singular/issues/159) | superseded | Milestone 1 owner |
| [Prove the minting policies and asset names at the ledger level](#ledger-level-guarantees) | enabler | Ticketed — [#676 epic: ledger-level guarantees](https://github.com/lambdasistemi/singular/issues/676), [#678 genesis checks the policy pins (1.x)](https://github.com/lambdasistemi/singular/issues/678), [#679 ledger boundary model](https://github.com/lambdasistemi/singular/issues/679), [#680 registry identity over ledger histories](https://github.com/lambdasistemi/singular/issues/680), [#681 correspondence with the compiled policy](https://github.com/lambdasistemi/singular/issues/681), [#682 no staking surface](https://github.com/lambdasistemi/singular/issues/682) | superseded | Epic #676 owner |
| [Publish no staking validator that accepts everything](#no-staking-surface) | enabler | Ticketed — [#682 no staking surface](https://github.com/lambdasistemi/singular/issues/682) | planned | Milestone 1 owner |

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

**Now — superseded:** The earlier two-edge contract; the new line keeps the same two edges (see the new group). Merged 9 October 10:16 UTC as e3c9ab01 (PR 523, all 69 checks green): the runnable contract admits only insertActive and updateTerminal.

**Acceptance:** Lean admits exactly the two edges; compiled validators, builders and codecs agree; new identities are bound to the release; Demo 1 runs on them.

**Dependencies:** [Keep the broader registry work for a later release](#preserve-broader-work)

**Next:** None in this milestone.

**Evidence:** [PR 523 merged e3c9ab01](https://github.com/lambdasistemi/singular/pull/523), [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763)

<a id="deferred-edges-refuse"></a>

### See every deferred edge refused by the packaged contract

**As a KERI integrator, I want packaged evidence that each of the five deferred edges is refused, including independent transactions, alternate paths and mixed batches, so that the two-edge boundary is enforced by the contract, not by a hidden CLI command.**

**Tracking:** Ticketed. Third serial child, delivered in the same cycle as the restriction. [#506 verify deferred-edge refusals](https://github.com/lambdasistemi/singular/issues/506), [#507 bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764).

**Now — superseded:** Superseded by the registry without pinned policies (26 October). #506 closed as not planned; refusals by deployed validators come back through #764. After #505; last of the validator and Lean sequence.

**Acceptance:** Allowed behaviour reproduced and an intended refusal shown for each deferred edge, with accepting controls, against the packaged artifact.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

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

**Now — superseded:** Not required for this milestone. The milestone closes on the Demo 1 open-datum application against the restricted contract. cardano-keri now pins its Lean model to the merged new line, in its own milestone.

**Acceptance:** None in this milestone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="registry-interface-docs"></a>

### Read the registry interface in the documentation

**As a KERI integrator, I want one documentation page and an aligned site describing the registry interface as delivered, so that I can integrate without following the design conversation.**

**Tracking:** Ticketed. Not a first-milestone deliverable; the site was reconciled by PR #353. [#159 interface page (M2)](https://github.com/lambdasistemi/singular/issues/159).

**Now — superseded:** Moved to milestone M2 on 8 October: the page documents the seven-edge interface.

**Acceptance:** Docs state the two delivered edges, mark the five deferred edges as later, and do not claim unimplemented behaviour.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [PR #353 site reconciled with registry mode](https://github.com/lambdasistemi/singular/pull/353)

<a id="ledger-level-guarantees"></a>

### Prove the minting policies and asset names at the ledger level

**As a KERI integrator, I want the model to prove that the state token is unique and that the compiled policies and names agree with it, so that a fold I see is this registry's and no other.**

**Tracking:** Ticketed. Epic #676. [#676 epic: ledger-level guarantees](https://github.com/lambdasistemi/singular/issues/676), [#678 genesis checks the policy pins (1.x)](https://github.com/lambdasistemi/singular/issues/678), [#679 ledger boundary model](https://github.com/lambdasistemi/singular/issues/679), [#680 registry identity over ledger histories](https://github.com/lambdasistemi/singular/issues/680), [#681 correspondence with the compiled policy](https://github.com/lambdasistemi/singular/issues/681), [#682 no staking surface](https://github.com/lambdasistemi/singular/issues/682).

**Now — superseded:** On 26 October the ledger-level proofs moved to the assurance milestone (#676, #679, #680) and the pin checks (#678, #681) closed; the M1 release states the ledger assumption as a limit instead. #682 stays in M1 as its own story. Paused since 16 October; the first model pull request (PR 683) is a draft.

**Acceptance:** Lean theorems for the mint guarantees and identity; correspondence with the compiled policy; required checks green.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [#747 the stated limit](https://github.com/lambdasistemi/singular/issues/747)

<a id="no-staking-surface"></a>

### Publish no staking validator that accepts everything

**As a registry user, I want the published blueprint to carry no always-true staking validator, so that the contract has no surface that admits anything.**

**Tracking:** Ticketed. Kept in M1 when the other ledger-level tickets moved to assurance on 26 October. [#682 no staking surface](https://github.com/lambdasistemi/singular/issues/682).

**Now — planned:** Open; check it against the new line's blueprint before work starts.

**Acceptance:** The published blueprint has no staking validator, checked by a hosted gate that can fail.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Re-read against the 0.17.0 blueprint.

**Evidence:** No completion evidence claimed.

## Open-datum application and protected requests

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Register a name with a payload and update it](#register-and-update-payload) | product | Ticketed — [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310), [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301) | superseded | Epic #301 owner |
| [Terminate permanently and get the deposit back](#terminate-with-deposit) | product | Ticketed — [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310) | superseded | Epic #301 owner |
| [Define protected rejection in the Lean model](#protected-rejection-model) | enabler | Ticketed — [#494 Lean admission](https://github.com/lambdasistemi/singular/issues/494), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498), [#618 rejection and termination economics](https://github.com/lambdasistemi/singular/issues/618) | superseded | Milestone 1 owner |
| [Refuse unjustified rejection on chain](#protected-rejection-enforced) | product | Ticketed — [#495 validators](https://github.com/lambdasistemi/singular/issues/495), [#496 production fold path](https://github.com/lambdasistemi/singular/issues/496), [#497 verify across layers](https://github.com/lambdasistemi/singular/issues/497), [#487 fold rejects justified requests in the same transaction](https://github.com/lambdasistemi/singular/issues/487), [#532 a reject refunds the owner, not the folder](https://github.com/lambdasistemi/singular/issues/532), [#668 retire the first-stage rejection from the model](https://github.com/lambdasistemi/singular/issues/668) | superseded | Milestone 1 owner |
| [Every request carries a Singular-minted tag and has an exit](#request-tag) | product | Ticketed — [#529 request tag, bond and forfeit](https://github.com/lambdasistemi/singular/issues/529), [#500 pollution research (evidence)](https://github.com/lambdasistemi/singular/issues/500) | superseded | Epic #498 owner |
| [Create a registry whose payload is written once](#write-once-registry) | product | Ticketed — [#650 closed-datum epic](https://github.com/lambdasistemi/singular/issues/650), [#651 closed-datum validator](https://github.com/lambdasistemi/singular/issues/651) | superseded | Milestone 1 owner |
| [Booking refuses a key the registry already holds](#booking-refuses-ruled-out) | product | Ticketed — [#486 booking accepts a request the state rules out](https://github.com/lambdasistemi/singular/issues/486) | planned | Milestone 1 owner |

<a id="register-and-update-payload"></a>

### Register a name with a payload and update it

**As Alice, I want to register my key with an arbitrary payload and later update that payload with my key, while Bob is refused on my payload, so that my application data stays under my control without any registry edge.**

**Tracking:** Ticketed. Payload updates are application spends, not registry edges. Slice: registration and payload update. [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310), [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301).

**Now — superseded:** Superseded by the registry without pinned policies (26 October). #310 closed as not planned; the outcome is delivered by the new create, register and update stories. Rehearsable today on preprod against the current broad contract: register name and payload, token payload update, Bob refused on Alice's payload. Must be shown again on the restricted contract identities.

**Acceptance:** On the restricted contract: register, update payload with the controlling key, unauthorized update refused, token and protected fields preserved.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="terminate-with-deposit"></a>

### Terminate permanently and get the deposit back

**As Alice, I want to terminate my registration permanently and recover the protected deposit, so that termination is final and costs me nothing beyond fees.**

**Tracking:** Ticketed. Slice: termination and protected deposit. The remaining protected-deposit part of #310 follows the same sequence as protected rejection. [#310 open-datum application](https://github.com/lambdasistemi/singular/issues/310).

**Now — superseded:** Superseded by the registry without pinned policies (26 October). #310 closed as not planned. Decided difference: on the new line the deposit goes to the treasury when termination is booked, and the folder takes the request's value. Rehearsable today on the broad contract: Alice terminates and the deposit returns. The remaining protected-deposit work lands after #505, in the protected rejection sequence.

**Acceptance:** On the restricted contract: token burned through updateTerminal, Terminal observed, original deposit returned, early withdrawal refused.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract); [Refuse unjustified rejection on chain](#protected-rejection-enforced)

**Next:** None in this milestone.

**Evidence:** [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="protected-rejection-model"></a>

### Define protected rejection in the Lean model

**As Bob, I want the model to admit a rejection of my request only with proof that it is justified, so that a processor cannot cancel my request and collect its tip without cause.**

**Tracking:** Ticketed. First child of protected rejection; a first-milestone closing condition. [#494 Lean admission](https://github.com/lambdasistemi/singular/issues/494), [#498 protected rejection](https://github.com/lambdasistemi/singular/issues/498), [#618 rejection and termination economics](https://github.com/lambdasistemi/singular/issues/618).

**Now — superseded:** The Lean model of protected rejection for the earlier line; protected rejection left M1 on 26 October and the model leaves main with the old line. The Lean admission rule landed on 16 October (PR 615, #494 closed): a rejection needs bound evidence that the request is unjustified. The rejection and termination economics were ruled in the 13 October hearing (#618 closed). Implementing it is the 1.x line (operator, 15 October).

**Acceptance:** Lean rejection admission requires proof; theorems and conformance rows updated; required checks green.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [PR #508 proof-backed rejection in Lean](https://github.com/lambdasistemi/singular/pull/508), [PR 615 merged: protected rejection admission in the Lean model (#494)](https://github.com/lambdasistemi/singular/pull/615)

<a id="protected-rejection-enforced"></a>

### Refuse unjustified rejection on chain

**As Bob, I want the state and request validators to refuse an unjustified rejection, shown through the production fold and the packaged CLI, so that the protection holds on chain, not only in the model.**

**Tracking:** Ticketed. Children of epic #498. [#495 validators](https://github.com/lambdasistemi/singular/issues/495), [#496 production fold path](https://github.com/lambdasistemi/singular/issues/496), [#497 verify across layers](https://github.com/lambdasistemi/singular/issues/497), [#487 fold rejects justified requests in the same transaction](https://github.com/lambdasistemi/singular/issues/487), [#532 a reject refunds the owner, not the folder](https://github.com/lambdasistemi/singular/issues/532), [#668 retire the first-stage rejection from the model](https://github.com/lambdasistemi/singular/issues/668).

**Now — superseded:** Protected rejection left M1 on 26 October: the request lifecycle now belongs to the application, which has no rejection. #495–#498, #487, #532 and #668 closed as not planned. The 1.x line, merged after the 22 October review as 1.0.0 (operator, 15 October). #495 to #497 are paused; the request tag (#529) is being built first.

**Acceptance:** Validators refuse unjustified rejection with accepting controls; evidence built through the production fold; model, validators and packaged CLI agree.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [#498 closed as not planned](https://github.com/lambdasistemi/singular/issues/498)

<a id="request-tag"></a>

### Every request carries a Singular-minted tag and has an exit

**As a registry user and a processor, I want a request to exist only with a tag minted by the registry's request policy with a bond, untagged outputs at the request address spendable by anyone, and every tagged request promised an exit by fold, proof-backed rejection, owner reclaim or expiry, so that pollution of the request address is collectible rather than permanent, and a rejection flood costs its author more than the fold capacity it consumes.**

**Tracking:** Ticketed. Child of epic #498 since 8 October; the forfeit destination is an open decision. [#529 request tag, bond and forfeit](https://github.com/lambdasistemi/singular/issues/529), [#500 pollution research (evidence)](https://github.com/lambdasistemi/singular/issues/500).

**Now — superseded:** Closed as not planned on 26 October (#529, #500): requests are the application's, carrying its approval token instead of a Singular tag. The one ticket of the 1.x line, built on its own branch (draft PR 692). Paused by the operator on 19 October; chunk 3 is approved through the identities step and not pushed. Nothing of it merges before the review.

**Acceptance:** Mint refuses an unauthenticated request; untagged outputs spent by a stranger; a tagged request exited permissionlessly after expiry with its refund.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [#529 closed as not planned](https://github.com/lambdasistemi/singular/issues/529)

<a id="write-once-registry"></a>

### Create a registry whose payload is written once

**As Alice, I want a closed-datum registry where a payload, once inserted, cannot be updated, so that a reader trusts that the value never changed.**

**Tracking:** Ticketed. A flag over open-datum; no Lean model (declared limit). [#650 closed-datum epic](https://github.com/lambdasistemi/singular/issues/650), [#651 closed-datum validator](https://github.com/lambdasistemi/singular/issues/651).

**Now — superseded:** Delivered on the earlier line; the closed-datum journey was retired with the old command line and is listed in #764. `open-datum create --closed` creates a registry whose updates the chain refuses; a journey from the release archive and a negative-host part show it.

**Acceptance:** An update on a closed registry is refused by the node; the journey from the release archive is green.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR 653 merged: the closed validator](https://github.com/lambdasistemi/singular/pull/653), [PR 657 merged: closed mode](https://github.com/lambdasistemi/singular/pull/657), [PR 662 merged: closed-datum journey](https://github.com/lambdasistemi/singular/pull/662), [PR 664 merged: negative host refuses the update](https://github.com/lambdasistemi/singular/pull/664)

<a id="booking-refuses-ruled-out"></a>

### Booking refuses a key the registry already holds

**As a registry user, I want a booking for a key that is already active to be refused before signing, naming why, so that I pay no booking fee for a request no fold can accept.**

**Tracking:** Ticketed. Found in the 7 October rehearsal on the earlier line; check it against `open-datum insert`. [#486 booking accepts a request the state rules out](https://github.com/lambdasistemi/singular/issues/486).

**Now — planned:** Open since the earlier line; whether `open-datum insert` on 0.17.0 still books an already active key is not yet checked.

**Acceptance:** Booking an active key is refused before signing, with a control that shows the refusal can fail.

**Dependencies:** [Read a key back from the registry address](#no-pin-read-a-key)

**Next:** Reproduce on 0.17.0, after the reader (#744).

**Evidence:** No completion evidence claimed.

## Independent actors from public chain data

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Join a registry from its state token alone](#join-from-state-token) | product | Ticketed — [#501 join from state token](https://github.com/lambdasistemi/singular/issues/501), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371) | superseded | Epic #371 owner |
| [Run every command against live Koios](#live-koios-client) | enabler | Ticketed — [#389 live Koios client](https://github.com/lambdasistemi/singular/issues/389) | superseded | Epic #371 owner |
| [Publish missing reference scripts safely](#publish-reference-scripts) | product | Ticketed — [#471 publish reference scripts](https://github.com/lambdasistemi/singular/issues/471), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#603 fold refused naming the missing script](https://github.com/lambdasistemi/singular/issues/603), [#604 preview what is missing](https://github.com/lambdasistemi/singular/issues/604), [#605 publish and read back](https://github.com/lambdasistemi/singular/issues/605), [#606 another actor folds after restoration](https://github.com/lambdasistemi/singular/issues/606), [#607 recover an interrupted publication](https://github.com/lambdasistemi/singular/issues/607), [#608 ordinary writes never spend a carrier](https://github.com/lambdasistemi/singular/issues/608), [#609 funding views only](https://github.com/lambdasistemi/singular/issues/609), [#610 raw ledger kernel in its own component](https://github.com/lambdasistemi/singular/issues/610), [#611 hosted check against raw ledger access](https://github.com/lambdasistemi/singular/issues/611), [#612 public controls](https://github.com/lambdasistemi/singular/issues/612) | superseded | Epic #371 owner |
| [Retire reference carriers I own](#retire-owned-carriers) | product | Ticketed — [#502 retire owned carriers](https://github.com/lambdasistemi/singular/issues/502), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437) | superseded | Epic #371 owner |
| [Read the registry page generated from chain](#registry-page-from-chain) | product | Ticketed — [#503 page from chain](https://github.com/lambdasistemi/singular/issues/503), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437) | planned | Milestone 1 owner |
| [Join from the state token alone and prove two actors share no directory](#independent-actor-harness) | enabler | Ticketed — [#485 CLI-managed state, no per-registry directory](https://github.com/lambdasistemi/singular/issues/485), [#381 independent-actor journey](https://github.com/lambdasistemi/singular/issues/381), [#492 inspect shows the registry](https://github.com/lambdasistemi/singular/issues/492), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764) | superseded | Epic #371 owner |
| [Fold every settleable pending request at once](#fold-every-settleable) | product | Ticketed — [#518 fold every settleable pending](https://github.com/lambdasistemi/singular/issues/518), [#488 no stuck request blocks the others](https://github.com/lambdasistemi/singular/issues/488), [#396 epic: several users book concurrently](https://github.com/lambdasistemi/singular/issues/396), [#545 epic (M4): command effects ownership, lands first](https://github.com/lambdasistemi/singular/issues/545) | superseded | Epic #396 owner |
| [Admit a request only inside its processing window](#processing-window-admission) | product | Ticketed — [#519 processing-window admission](https://github.com/lambdasistemi/singular/issues/519) | superseded | Epic #396 owner |
| [A command refuses a provider that serves another network](#provider-network-check) | product | Ticketed — [#729 refuse a provider of another network](https://github.com/lambdasistemi/singular/issues/729) | planned | Milestone 1 owner |

<a id="join-from-state-token"></a>

### Join a registry from its state token alone

**As Bob, I want to join, book, fold and inspect a registry using only its state token, my wallet and Koios, so that I need no files from the registry creator.**

**Tracking:** Ticketed. First of four serial children of #437. [#501 join from state token](https://github.com/lambdasistemi/singular/issues/501), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#371 independent actors epic](https://github.com/lambdasistemi/singular/issues/371).

**Now — superseded:** Delivered on the earlier line; on the new line anyone folds from public chain data alone (see the new create and register story). Landed with PR #476 (#501): join, book, fold and inspect from a state token on a devnet.

**Acceptance:** Join, book, fold and inspect from token, release and public data, with no creator files or reference hints.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR #476 join, book, fold and inspect from a state token](https://github.com/lambdasistemi/singular/pull/476), [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763)

<a id="live-koios-client"></a>

### Run every command against live Koios

**As Alice, I want to run registry commands with only singular, a wallet and a Koios URL, with every fact reported unverified with its session, so that no node and no shared directory are needed.**

**Tracking:** Ticketed. Reopened; evidence retention for create previews merged 7 October. [#389 live Koios client](https://github.com/lambdasistemi/singular/issues/389).

**Now — superseded:** Moved out of M1 to tooling (#389) on 26 October. Live Koios routing is in use; the ticket was reopened for remaining evidence gaps.

**Acceptance:** Commands read, replay and submit through live Koios, with recorded and live responses sharing one client and decoder.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR #499 preserve session evidence for local-key create previews](https://github.com/lambdasistemi/singular/pull/499)

<a id="publish-reference-scripts"></a>

### Publish missing reference scripts safely

**As Bob, I want to publish or restore missing reference scripts explicitly, funded so my token holdings and carriers are never spent by accident, so that a fold never fails for want of a reference script.**

**Tracking:** Ticketed. Second child of #437. Re-cut 13 October into slices #603 to #612. [#471 publish reference scripts](https://github.com/lambdasistemi/singular/issues/471), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437), [#603 fold refused naming the missing script](https://github.com/lambdasistemi/singular/issues/603), [#604 preview what is missing](https://github.com/lambdasistemi/singular/issues/604), [#605 publish and read back](https://github.com/lambdasistemi/singular/issues/605), [#606 another actor folds after restoration](https://github.com/lambdasistemi/singular/issues/606), [#607 recover an interrupted publication](https://github.com/lambdasistemi/singular/issues/607), [#608 ordinary writes never spend a carrier](https://github.com/lambdasistemi/singular/issues/608), [#609 funding views only](https://github.com/lambdasistemi/singular/issues/609), [#610 raw ledger kernel in its own component](https://github.com/lambdasistemi/singular/issues/610), [#611 hosted check against raw ledger access](https://github.com/lambdasistemi/singular/issues/611), [#612 public controls](https://github.com/lambdasistemi/singular/issues/612).

**Now — superseded:** Moved out of M1 to M1.5 and tooling on 26 October. Off the Demo 1 path (checked 13 October against the review card and the Demo 1 epic). Re-cut into small slices; the first slice is planned; the lane is parked until after the 22 October review. The old work is kept on the pushed backup branch.

**Acceptance:** Explicit publish and restore with protected wallet funding, followed by a successful consuming fold.

**Dependencies:** [Join a registry from its state token alone](#join-from-state-token)

**Next:** None in this milestone.

**Evidence:** [PR #516 publish reference scripts with protected wallet funding (draft)](https://github.com/lambdasistemi/singular/pull/516)

<a id="retire-owned-carriers"></a>

### Retire reference carriers I own

**As Bob, I want to retire reference-script carriers I own and recover their funds, then restore and fold again, so that publication does not lock my funds forever.**

**Tracking:** Ticketed. Third child of #437. [#502 retire owned carriers](https://github.com/lambdasistemi/singular/issues/502), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437).

**Now — superseded:** Moved out of M1 to M1.5 (#502) on 26 October. Not started.

**Acceptance:** Owned carriers retired with assets returned; missing, restore and fold demonstrated; ordinary funding protection unchanged.

**Dependencies:** [Publish missing reference scripts safely](#publish-reference-scripts)

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="registry-page-from-chain"></a>

### Read the registry page generated from chain

**As Alice, I want the packaged CLI to generate the registry page from public replay, so that Alice and Bob see the same registry with only a web page, Koios and a wallet.**

**Tracking:** Ticketed. Fourth child of #437. [#503 page from chain](https://github.com/lambdasistemi/singular/issues/503), [#437 join-by-token feature epic](https://github.com/lambdasistemi/singular/issues/437).

**Now — planned:** The page command (`registry describe`) belonged to the earlier line and left with it; 0.17.0 has none. #503 stays open for a page generated from public replay on the new line, which needs the reader first.

**Acceptance:** The packaged CLI generates the release-bound page from public replay and it matches the chain.

**Dependencies:** [Read a key back from the registry address](#no-pin-read-a-key)

**Next:** After the reader (#744).

**Evidence:** [PR 628 merged (7dbe3568): archive version, create prints the describe command, Demo 1 reads the page from the archive](https://github.com/lambdasistemi/singular/pull/628), [PR 628 merged: the registry page from the extracted archive](https://github.com/lambdasistemi/singular/pull/628)

<a id="independent-actor-harness"></a>

### Join from the state token alone and prove two actors share no directory

**As a demo reviewer, I want evidence that Alice and Bob rebuild registry state from provider history with no shared directory, so that independence is demonstrated, not asserted.**

**Tracking:** Ticketed. Children of epic #371, Bob joins and operates independently. [#485 CLI-managed state, no per-registry directory](https://github.com/lambdasistemi/singular/issues/485), [#381 independent-actor journey](https://github.com/lambdasistemi/singular/issues/381), [#492 inspect shows the registry](https://github.com/lambdasistemi/singular/issues/492), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764).

**Now — superseded:** Delivered on the earlier line; its two-actor checks were retired with the old command line and are listed for porting in #764. #485 merged on 9 October (PR 525). #381 merged on 11 October 11:03 UTC (f6783383, PR 433): two actors on separate machines join, book and fold from the state token alone, the public replay rebuilds the registry, and the journey runs the open-datum executable after the command-line split. #492 (inspect shows the whole registry) stays open in the same epic, paused.

**Acceptance:** Two actors in separate empty directories rebuild the same tries from provider history, with controls.

**Dependencies:** [Join a registry from its state token alone](#join-from-state-token)

**Next:** None in this milestone.

**Evidence:** [PR 433 merged (f6783383)](https://github.com/lambdasistemi/singular/pull/433)

<a id="fold-every-settleable"></a>

### Fold every settleable pending request at once

**As a processor, I want one fold transaction to settle every settleable pending request, whoever booked it, naming each one left out and why, so that two users booking at the same moment do not block each other.**

**Tracking:** Ticketed. Children of epic #396, several users book concurrently. #489 closed into the epic; #486 moved to the command-line split, #487 to protected rejection (9 October). [#518 fold every settleable pending](https://github.com/lambdasistemi/singular/issues/518), [#488 no stuck request blocks the others](https://github.com/lambdasistemi/singular/issues/488), [#396 epic: several users book concurrently](https://github.com/lambdasistemi/singular/issues/396), [#545 epic (M4): command effects ownership, lands first](https://github.com/lambdasistemi/singular/issues/545).

**Now — superseded:** Delivered on the earlier line. On the new line the folder names the requests; discovery and batch limits are #746. Landed on 14 October: #518 closed by PR 627 (38c7fbc1) after pull requests 556, 569, 591, 622 and 626. One fold settles every settleable pending request up to nine; journal, reconciliation and replay bind every transition; the receipt names settled and excluded requests; devnet evidence covers two actors in one fold, an excluded request named, and an interrupted two-request fold recovered. Epic #396 stays open for its remaining children.

**Acceptance:** Fold settles all settleable pending requests in one transaction; receipt names settled and excluded requests with reasons.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR 556 merged (9d5f4c7a)](https://github.com/lambdasistemi/singular/pull/556), [PR 569 merged (e3af83c1): receipts carry the settled list](https://github.com/lambdasistemi/singular/pull/569), [PR 622 merged (71fd4547): fold, builder and journal carry a selection of any size](https://github.com/lambdasistemi/singular/pull/622), [PR 626 merged (33ed29fc): recovery reads every transition, bound nine, receipt readers, Demo 1 with two actors in one fold](https://github.com/lambdasistemi/singular/pull/626), [PR 627 merged (38c7fbc1): an interrupted two-request fold reconciles both keys on a devnet; #518 closed](https://github.com/lambdasistemi/singular/pull/627)

<a id="processing-window-admission"></a>

### Admit a request only inside its processing window

**As a processor, I want a fold to include a request only while it is inside its processing window, judged against the transaction validity bound, so that batching never breaks the window rules.**

**Tracking:** Ticketed. Follows #518. [#519 processing-window admission](https://github.com/lambdasistemi/singular/issues/519).

**Now — superseded:** Superseded by the registry without pinned policies (26 October). #519 closed as not planned; on the new line only a fold can spend a registration until its processing deadline, enforced by the open-datum validator. Pull requests 1 to 3 merged (14 and 15 October): the model refuses a batch terminating a key it just registered, admits a fold only inside every request window, and the builder and receipt refuse a late fold in the model's words (PR 646). Blocked: part 4, tests against the compiled validator, waits for #495 and #529 in the 1.x line.

**Acceptance:** Lean, off-chain builder and validators agree on window admission; a batch never consumes an output it creates.

**Dependencies:** [Fold every settleable pending request at once](#fold-every-settleable)

**Next:** None in this milestone.

**Evidence:** [PR 763 registry without pinned policies](https://github.com/lambdasistemi/singular/pull/763)

<a id="provider-network-check"></a>

### A command refuses a provider that serves another network

**As a user given a registry address, I want a command pointed at a provider of another network to refuse in one sentence, naming both networks, before reading anything else, so that a misconfigured provider never looks like a missing registry.**

**Tracking:** Ticketed. Split from the registry address work. [#729 refuse a provider of another network](https://github.com/lambdasistemi/singular/issues/729).

**Now — planned:** Not started.

**Acceptance:** Every chain command reads the provider's network once before anything else; a mismatch is refused by name; a hosted devnet check with a matching control.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** After the reader (#744), which shares the provider layer.

**Evidence:** No completion evidence claimed.

## Demo 1 rehearsal and packaging

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Create a registry without a stranded partial run](#create-registry-reliably) | product | Ticketed — [#406 funding judged before the first submission](https://github.com/lambdasistemi/singular/issues/406), [#478 no stranded partial creation](https://github.com/lambdasistemi/singular/issues/478), [#479 covering funding output](https://github.com/lambdasistemi/singular/issues/479), [#491 wallet outputs prepared by the command](https://github.com/lambdasistemi/singular/issues/491), [#520 epic: Carl creates a usable registry](https://github.com/lambdasistemi/singular/issues/520) | landed | Epic #520 owner |
| [Let the chain refuse a forbidden transaction](#negative-host) | enabler | Ticketed — [#358 singular-negative host](https://github.com/lambdasistemi/singular/issues/358), [#521 epic: forbidden actions refused by the chain](https://github.com/lambdasistemi/singular/issues/521), [#559 a mutant for the registry-insertion pairs](https://github.com/lambdasistemi/singular/issues/559), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764) | superseded | Epic #521 owner |
| [Act on the 7 October rehearsal findings](#rehearsal-findings) | operation | Ticketed — [#484 rehearsal findings](https://github.com/lambdasistemi/singular/issues/484) | superseded | Epic #301 owner |
| [Clean up the preprod registries left by earlier attempts](#clean-up-preprod) | operation | Ticketed — [#481 preprod cleanup](https://github.com/lambdasistemi/singular/issues/481) | superseded | Epic #301 owner |
| [Rehearse Demo 1 with Alice and Bob on preprod](#two-player-rehearsal) | operation | Ticketed — [#359 two-player rehearsal](https://github.com/lambdasistemi/singular/issues/359) | planned | Epic #301 owner |
| [Run Demo 1 on preprod against the restricted contract](#demo1-on-restricted-contract) | outcome | Ticketed — [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#300 pinned archive and preprod evidence](https://github.com/lambdasistemi/singular/issues/300), [#261 review card, 22 October](https://github.com/lambdasistemi/singular/issues/261), [#671 measure costs on the target network](https://github.com/lambdasistemi/singular/issues/671) | in-progress | Epic #301 owner |
| [Every test the repository declares runs in hosted CI](#main-tests-are-real) | enabler | Ticketed — [#562](https://github.com/lambdasistemi/singular/issues/562), [#563](https://github.com/lambdasistemi/singular/issues/563), [#564](https://github.com/lambdasistemi/singular/issues/564), [#565](https://github.com/lambdasistemi/singular/issues/565) | landed | Milestone 1 owner |
| [Read the test suite in the documentation](#test-suite-in-docs) | product | Ticketed — [#576 test suite in the documentation](https://github.com/lambdasistemi/singular/issues/576) | superseded | Milestone 1 owner |
| [Record the Demo 1 play with one command](#one-command-rehearsal) | operation | Ticketed — [#656 one-command rehearsal](https://github.com/lambdasistemi/singular/issues/656) | superseded | Ticket #656 owner |
| [Install the commands without Nix](#install-without-nix) | product | Ticketed — [#695 Linux and macOS executables](https://github.com/lambdasistemi/singular/issues/695) | delivered | Ticket #695 owner |
| [Follow Demo 1 on preprod literally from the docs](#demo1-runbook-on-preprod) | product | Ticketed — [#694 Demo 1 docs](https://github.com/lambdasistemi/singular/issues/694) | delivered | Ticket #694 owner |
| [Understand a release from its page](#readable-release-pages) | operation | Unticketed work | delivered | Milestone 1 owner |
| [Follow Demo 1 without jq](#demo1-without-jq) | product | Ticketed — [#717 Demo 1 steps need no jq](https://github.com/lambdasistemi/singular/issues/717) | planned | Milestone 1 owner |

<a id="create-registry-reliably"></a>

### Create a registry without a stranded partial run

**As a demo operator, I want registry create to fund publications from suitable outputs, check funding for all scripts up front, and leave a run that can be used or resumed, so that the next rehearsal starts from a working registry.**

**Tracking:** Ticketed. Children of epic #520, Carl creates a usable registry. [#406 funding judged before the first submission](https://github.com/lambdasistemi/singular/issues/406), [#478 no stranded partial creation](https://github.com/lambdasistemi/singular/issues/478), [#479 covering funding output](https://github.com/lambdasistemi/singular/issues/479), [#491 wallet outputs prepared by the command](https://github.com/lambdasistemi/singular/issues/491), [#520 epic: Carl creates a usable registry](https://github.com/lambdasistemi/singular/issues/520).

**Now — landed:** Epic #520 closed as completed on 26 October with #406, #478, #479 and #491. On the new line, create finds live script copies and an interrupted publication resumes with only the missing script.

**Acceptance:** Create succeeds from an ordinary wallet or refuses before booting; a partial run is usable or resumable.

**Dependencies:** [Publish missing reference scripts safely](#publish-reference-scripts)

**Next:** None.

**Evidence:** [#520 closed as completed](https://github.com/lambdasistemi/singular/issues/520), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="negative-host"></a>

### Let the chain refuse a forbidden transaction

**As a demo reviewer, I want the singular-negative host to submit transactions the CLI would refuse, so the chain itself refuses them, so that refusals are shown at the contract, not only in the CLI.**

**Tracking:** Ticketed. Sole child of epic #521, Bob attempts forbidden actions. [#358 singular-negative host](https://github.com/lambdasistemi/singular/issues/358), [#521 epic: forbidden actions refused by the chain](https://github.com/lambdasistemi/singular/issues/521), [#559 a mutant for the registry-insertion pairs](https://github.com/lambdasistemi/singular/issues/559), [#764 port the retired end-to-end checks](https://github.com/lambdasistemi/singular/issues/764).

**Now — superseded:** Delivered on the earlier line; retired with the old command line and listed first for porting in #764. Slices 1 and 2 merged on 9 October. Slice 3 part A merged on 11 October 14:04 UTC (d8bc7dbc, PR 550): a stranger or owner registering a taken key, reviving a terminated key, and a fold paying the controller short are each refused by the chain beside their accepted control, all thirteen pairs green from the release archive. Part B1 merged on 11 October 17:51 UTC (403b4800, PR 558): each of the nine application pairs has a mutant validator job that turns its row red when the rule is removed, with a control pair that stays green, and two aggregate checks gather the pair and mutant jobs. Part B2 merged on 12 October 08:56 UTC (1d9f8b0d, PR 567): the reclaim of a booking a refused insertion strands, with the ordinary singular registry reclaim, and the documentation page "What singular-negative shows". #358 is closed. Follow-ups, each its own issue: the update-deposit pair (#552), shared crafting (#551), a finished local part run leaving its devnet (#560), the two-actor job timing (#573). The registry-insertion pairs got their mutant on 12 October 13:19 UTC (3bff7e6c, PR 577): one mutant removes both layers of the occupied-key defence and all four pairs turn red, so every one of the 13 pairs is shown able to fail.

**Acceptance:** Each refused subcommand reaches the chain and is refused by the intended script.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [PR 550 merged (d8bc7dbc)](https://github.com/lambdasistemi/singular/pull/550), [PR 558 merged (403b4800): a mutant job per application pair](https://github.com/lambdasistemi/singular/pull/558), [PR 567 merged (1d9f8b0d): reclaim and docs page](https://github.com/lambdasistemi/singular/pull/567), [PR 577 merged (3bff7e6c): the registry occupied-key mutant](https://github.com/lambdasistemi/singular/pull/577)

<a id="rehearsal-findings"></a>

### Act on the 7 October rehearsal findings

**As a demo operator, I want every finding of the 7 October preprod rehearsal mapped to a ticket or ruled out, so that the next rehearsal does not repeat known failures.**

**Tracking:** Ticketed. Findings record; carries no milestone on GitHub. [#484 rehearsal findings](https://github.com/lambdasistemi/singular/issues/484).

**Now — superseded:** #484 closed as not planned on 26 October with the earlier line; its open finding #486 is its own story. Every finding placed on 8 October: joining, batching and inspect under their journey epics; wallet and vault to tooling; replay cache under recovery.

**Acceptance:** Every finding resolved or explicitly excluded.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [#484 placement table](https://github.com/lambdasistemi/singular/issues/484)

<a id="clean-up-preprod"></a>

### Clean up the preprod registries left by earlier attempts

**As a demo operator, I want the registries left by the 7 October attempts cleaned up and their funds recovered, so that preprod holds only the registry the demo uses.**

**Tracking:** Ticketed. Earlier-release registries are abandoned by ruling; this recovers what can be recovered. [#481 preprod cleanup](https://github.com/lambdasistemi/singular/issues/481).

**Now — superseded:** Moved out of M1 to tooling (#481) on 26 October. Not started.

**Acceptance:** Each left-over registry is inventoried and closed or recorded as unrecoverable.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="two-player-rehearsal"></a>

### Rehearse Demo 1 with Alice and Bob on preprod

**As a demo reviewer, I want a recorded two-player rehearsal on preprod with singular and singular-negative, so that the demo is proven end to end before packaging.**

**Tracking:** Ticketed. Rehearsal only; packaging is separate. [#359 two-player rehearsal](https://github.com/lambdasistemi/singular/issues/359).

**Now — planned:** Ran on preprod on 18 October from 0.12.0 on the earlier contract: Alice signed from her vault, Bob externally, fourteen transactions landed, the expected refusals appeared. On the new line it waits for Demo 1 on 0.17.0.

**Acceptance:** Alice and Bob in separate empty directories run the full journey on the restricted contract, with refusals shown by the chain.

**Dependencies:** [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** A preprod pass on the new line after Demo 1 moves to 0.17.0, on the operator's go.

**Evidence:** [Play Demo 1 on preprod (runbook, with the table of what has run)](https://lambdasistemi.github.io/singular/docs/demo1-on-preprod/)

<a id="demo1-on-restricted-contract"></a>

### Run Demo 1 on preprod against the restricted contract

**As a KERI integrator, I want the Demo 1 open-datum application packaged and run on preprod against the two-edge contract, so that the first milestone closes on a demonstrated permanent registry.**

**Tracking:** Ticketed. The milestone closing bar, now on the new contract line. #671 closed as not planned on 26 October. [#301 Demo 1 epic](https://github.com/lambdasistemi/singular/issues/301), [#300 pinned archive and preprod evidence](https://github.com/lambdasistemi/singular/issues/300), [#261 review card, 22 October](https://github.com/lambdasistemi/singular/issues/261), [#671 measure costs on the target network](https://github.com/lambdasistemi/singular/issues/671).

**Now — in-progress:** On the earlier contract: the runbook is published (#694) and steps 3 to 16 ran on preprod with 0.12.0 on 18 October. The review date of 22 October has passed with #261 still open. Demo 1 is moving to 0.17.0 in singular-demo; protected rejection is no longer a closing condition.

**Acceptance:** Pinned application archive, preprod transactions and readbacks for create, register, payload update, refusals and termination on the new contract line. Public readback uses Koios only.

**Dependencies:** [Rehearse Demo 1 with Alice and Bob on preprod](#two-player-rehearsal); [Update a key's payload and terminate it permanently](#no-pin-update-and-terminate)

**Next:** Demo 1 on 0.17.0 in singular-demo, then a preprod pass.

**Evidence:** [v0.13.1 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.1), [Play Demo 1 on preprod](https://lambdasistemi.github.io/singular/docs/demo1-on-preprod/)

<a id="main-tests-are-real"></a>

### Every test the repository declares runs in hosted CI

**As a maintainer, I want every test, control and check that the repository declares, and that anyone cites as evidence, to run in a hosted job and pass on main, so that a green main means what it says, and a broken check is seen the day it breaks.**

**Tracking:** Ticketed. Opened 2026-10-11 after an audit found four recovery parts and seven checks run by no hosted job, and three red on main; the operator paused other work to fix main first. [#562](https://github.com/lambdasistemi/singular/issues/562), [#563](https://github.com/lambdasistemi/singular/issues/563), [#564](https://github.com/lambdasistemi/singular/issues/564), [#565](https://github.com/lambdasistemi/singular/issues/565).

**Now — landed:** Landed 12 October. PR 571 hosted seven unhosted checks; PR 572 added the census of declared checks; PR 575 (758897ae) runs the recovery parts in parallel partitions and closed #563 and #564; PR 578 (d1a97a31) made the release review archive check pass and hosted it, closing #565; #562 closed 12 October. Follow-ups #587 (a release control discards the verifier output when no refusal line is printed) and #590 (the mutant self-check runs for one mutant of eight, outside the aggregate) are open under the negative-host hardening and release story.

**Acceptance:** Every declared check either runs in a hosted job or is a marked tool never cited as evidence; rollback and trie-capability pass on main; the release review archive check passes and is hosted.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None for this story; follow-ups are tracked in their own stories.

**Evidence:** [PR 571 merged (2c61a1c2): seven checks get hosted jobs](https://github.com/lambdasistemi/singular/pull/571), [PR 568 merged (d20f88e9): recovery parts judged in a hosted job, hooks out of the release](https://github.com/lambdasistemi/singular/pull/568), [Release 0.10.1](https://github.com/lambdasistemi/singular/releases/tag/v0.10.1), [PR 572 merged (6cb27c70): the census of declared checks](https://github.com/lambdasistemi/singular/pull/572), [PR 575 merged (758897ae): recovery parts in parallel partitions](https://github.com/lambdasistemi/singular/pull/575), [PR 578 merged (d1a97a31): the release review archive check passes and is hosted](https://github.com/lambdasistemi/singular/pull/578), [PR 593 merged (2a8ec380): superseded main runs are cancelled](https://github.com/lambdasistemi/singular/pull/593), [PR 600 merged (2c5855aa): the CI summary skips cancelled runs](https://github.com/lambdasistemi/singular/pull/600)

<a id="test-suite-in-docs"></a>

### Read the test suite in the documentation

**As a reviewer outside the project, I want the test suite presented in the documentation, acceptance tests as manuals and folders by test class, so that the evidence behind each claim can be read without the source tree.**

**Tracking:** Ticketed. Filed 12 October. [#576 test suite in the documentation](https://github.com/lambdasistemi/singular/issues/576).

**Now — superseded:** Moved out of M1 to tooling (#576) on 26 October. Filed, not started.

**Acceptance:** Acceptance tests appear as manuals in the documentation, grouped by test class.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="one-command-rehearsal"></a>

### Record the Demo 1 play with one command

**As the Demo 1 presenter, I want to record the whole play on a fresh devnet with nix run .#demo1-rehearsal, one cast per scene and the gate result, so that re-recording takes fifteen minutes and no AI recorder.**

**Tracking:** Ticketed. Deadline: the presenter records with it on 22 October. [#656 one-command rehearsal](https://github.com/lambdasistemi/singular/issues/656).

**Now — superseded:** The rehearsal recorded the earlier Demo 1, which left main with the old command line; Demo 1 moves to 0.17.0 in its own repository. Merged on 18 October (PR 693, 60f59f97) and released in 0.13.0: one command records the Demo 1 play on a fresh devnet, one cast per scene, with the gate result.

**Acceptance:** A clean checkout runs it to completion in under 20 minutes and the casts pass the gate.

**Dependencies:** [Create a wallet and sign from an encrypted vault](#wallet-in-a-vault); [Sign a write elsewhere and submit it without sending anything twice](#sign-externally)

**Next:** None in this milestone.

**Evidence:** [PR #693 one-command rehearsal](https://github.com/lambdasistemi/singular/pull/693), [v0.13.0 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.0)

<a id="install-without-nix"></a>

### Install the commands without Nix

**As a Cardano developer on Linux or an Apple Silicon Mac, I want to download one file for my machine, check it against the release checksums, unpack it and run singular and open-datum, so that I try Demo 1 without installing Nix or compiling a Haskell stack.**

**Tracking:** Ticketed. Delivered by PR 698 and PR 704; the issue is still open. [#695 Linux and macOS executables](https://github.com/lambdasistemi/singular/issues/695).

**Now — delivered:** Released in 0.13.0 and 0.13.1: one tarball per platform (x86_64 Linux, Apple Silicon macOS) under one SHA256SUMS, each built and smoke-tested on its platform before the tag; the release run verifies the downloaded files and runs the published macOS bundle on a Mac. Limits: no Intel Mac or Linux on ARM build; the macOS programs are signed ad hoc, not notarised; the tarball holds no development node.

**Acceptance:** Each release carries a verified tarball per platform that runs `singular --version` with no Nix.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None for the review. Close #695.

**Evidence:** [v0.13.0 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.0), [v0.13.1 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.1), [Install the commands without Nix](https://lambdasistemi.github.io/singular/docs/install/), [PR #698 executables](https://github.com/lambdasistemi/singular/pull/698), [release 0.14.0](https://github.com/lambdasistemi/singular/releases/tag/v0.14.0), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="demo1-runbook-on-preprod"></a>

### Follow Demo 1 on preprod literally from the docs

**As a Cardano developer with test ada, I want one page that takes me from the download through every step of Demo 1 on preprod, with faucet amounts, the Koios address, the waits and each expected refusal, so that I play Demo 1 on a public network without asking anyone.**

**Tracking:** Ticketed. Closed 19 October (PR 697, PR 700). [#694 Demo 1 docs](https://github.com/lambdasistemi/singular/issues/694).

**Now — delivered:** Published in 0.13.0: the preprod runbook, the archive run page rebuilt so it runs from a plain extraction, the install page, and the Demo 1 shell repository linked as the first way to get the programs. The runbook was written against v0.12.0 and builds or takes the programs from the shell; it does not yet use the executables directly. It describes the earlier contract (0.16.0 and before).

**Acceptance:** A Cardano user follows the page step by step and sees each expected result and refusal.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Point the runbook at the executables when the 0.13 series is run on preprod.

**Evidence:** [Play Demo 1 on preprod](https://lambdasistemi.github.io/singular/docs/demo1-on-preprod/), [PR #697](https://github.com/lambdasistemi/singular/pull/697), [PR #700](https://github.com/lambdasistemi/singular/pull/700)

<a id="readable-release-pages"></a>

### Understand a release from its page

**As a Cardano developer opening a Singular release, I want a title that says what the release gives me, notes in plain language, and steps for the files it actually carries, so that I know in seconds whether and how to use it.**

**Tracking:** Unticketed work. Asked by the operator on 20 October; the source fix is PR 705, released in 0.13.1. Disposition: done; the release skill now requires the headline and notes at every release.

**Now — delivered:** All sixteen releases from 0.2.0 to 0.13.1 have a meaningful title and rewritten notes; three factual errors were corrected (0.4.1, 0.6.0, 0.11.0). The pipeline now titles a release by version, lists each change once and leads with the executables, confirmed on the 0.13.1 page. The 0.17.0 page explains the new contract line for users: what they can do, what moved, and what to know before upgrading.

**Acceptance:** Every release page names what it gives, lists each change once and has steps that match its assets.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Headline and notes written at every release.

**Evidence:** [Releases](https://github.com/lambdasistemi/singular/releases), [PR #705](https://github.com/lambdasistemi/singular/pull/705), [v0.13.1 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.1), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="demo1-without-jq"></a>

### Follow Demo 1 without jq

**As a reader of the Demo 1 tutorial, I want the commands to set up their own settings, remember the registry, take earlier receipts as input and print readable summaries, so that I run the whole journey without installing or learning jq.**

**Tracking:** Ticketed. Partly delivered in 0.15.0: create keeps the registry's name in the settings file on request. [#717 Demo 1 steps need no jq](https://github.com/lambdasistemi/singular/issues/717).

**Now — planned:** 0.15.0 added keeping the registry's name in the settings file. Settings from the devnet, receipts as input and readable summaries remain, now on the 0.17.0 commands.

**Acceptance:** The tutorial's step pages contain no jq.

**Dependencies:** [Run Demo 1 on preprod against the restricted contract](#demo1-on-restricted-contract)

**Next:** After Demo 1 moves to 0.17.0.

**Evidence:** [release 0.15.0](https://github.com/lambdasistemi/singular/releases/tag/v0.15.0)

## Speed, recovery and readable command output

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Wait less for confirmations](#reduce-waiting) | product | Ticketed — [#509 reduce waiting](https://github.com/lambdasistemi/singular/issues/509) | landed | Milestone 1 owner |
| [Shorten the evidence campaign](#faster-evidence-campaign) | enabler | Ticketed — [PR #515 speed up evidence copies](https://github.com/lambdasistemi/singular/pull/515), [#592 skip tests already verified green (result cache)](https://github.com/lambdasistemi/singular/issues/592) | superseded | Milestone 1 owner |
| [Watch commands narrate their protocol activity](#live-narration) | product | Ticketed — [#416 live narration](https://github.com/lambdasistemi/singular/issues/416) | superseded | Epic #522 owner |
| [Keep the command journal bounded](#bounded-journal) | enabler | Ticketed — [#477 journal growth](https://github.com/lambdasistemi/singular/issues/477), [#522 epic: live narration and safe recovery](https://github.com/lambdasistemi/singular/issues/522) | superseded | Epic #522 owner |
| [Decide whether a failed trace file warns](#trace-warning) | operation | Decision — [#483 trace warning](https://github.com/lambdasistemi/singular/issues/483) | superseded | Epic #522 owner |
| [Reuse the reconstructed registry between commands](#cached-replay) | product | Ticketed — [#493 cached replay checkpoint](https://github.com/lambdasistemi/singular/issues/493) | superseded | Epic #522 owner |
| [Receipts name the right party and every transaction expires](#truthful-receipts) | product | Ticketed — [#415 Koios transport error is not a node refusal](https://github.com/lambdasistemi/singular/issues/415), [#526 wallet floor shortfall is not node-unavailable](https://github.com/lambdasistemi/singular/issues/526), [#334 validity upper bound on every transaction](https://github.com/lambdasistemi/singular/issues/334), [#335 stranded booking reconciled](https://github.com/lambdasistemi/singular/issues/335), [#623 typed wallet shortfall for the other commands](https://github.com/lambdasistemi/singular/issues/623), [#624 devnet insert from an empty wallet](https://github.com/lambdasistemi/singular/issues/624) | planned | Milestone 1 owner |
| [The Koios retry-ceiling test passes under full-suite load](#koios-retry-flake) | enabler | Ticketed — [#531 retry-ceiling test fails under load](https://github.com/lambdasistemi/singular/issues/531) | landed | Milestone 1 owner |
| [The negative host and its devnets clean up after themselves and check every mutant](#negative-host-hardening) | enabler | Ticketed — [#590 mutant self-check runs for one mutant of eight](https://github.com/lambdasistemi/singular/issues/590), [#552 pair for the protected-deposit update rule](https://github.com/lambdasistemi/singular/issues/552), [#551 one home for forbidden-transaction crafting](https://github.com/lambdasistemi/singular/issues/551), [#560 a finished part run leaves its devnet behind](https://github.com/lambdasistemi/singular/issues/560), [#553 devnets stopped by recorded pids](https://github.com/lambdasistemi/singular/issues/553), [#557 pinned node clients predate the unique devnet directory fix](https://github.com/lambdasistemi/singular/issues/557), [#587 a release control discards the verifier output](https://github.com/lambdasistemi/singular/issues/587) | superseded | Milestone 1 owner |
| [Hosted journeys and controls fail only for product reasons](#harness-reliability) | operation | Ticketed — [#629 recovery controls count only prepared lines](https://github.com/lambdasistemi/singular/issues/629), [#659 release-archive journeys lose open-datum](https://github.com/lambdasistemi/singular/issues/659), [#663 run pages outside the speech check](https://github.com/lambdasistemi/singular/issues/663), [#667 two-actor control fails in setup](https://github.com/lambdasistemi/singular/issues/667), [#687 devnet memory grows with run length](https://github.com/lambdasistemi/singular/issues/687), [#690 two-actor runs leak a directory per run](https://github.com/lambdasistemi/singular/issues/690) | superseded | Milestone 1 owner |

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

**Tracking:** Ticketed. Pull request only, following #509. [PR #515 speed up evidence copies](https://github.com/lambdasistemi/singular/pull/515), [#592 skip tests already verified green (result cache)](https://github.com/lambdasistemi/singular/issues/592).

**Now — superseded:** Moved out of M1 to tooling (#592) on 26 October. PR 515 merged. #592 skips negative-host jobs whose exact inputs were already verified green (Nix-hash result cache): slice 1 is draft PR 597, paused since 12 October and woken on 13 October for a rebase only.

**Acceptance:** Campaign faster with all required checks green.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR 515 merged: faster evidence copies, stable recovery fixtures](https://github.com/lambdasistemi/singular/pull/515)

<a id="live-narration"></a>

### Watch commands narrate their protocol activity

**As a demo reviewer, I want commands to narrate live, grouped by registry, request, edge and transaction, so that the audience follows what happens on chain.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October. [#416 live narration](https://github.com/lambdasistemi/singular/issues/416).

**Now — superseded:** Moved out of M1 to tooling (#416) on 26 October. Typed events merged (PR 418); sinks, timed reads and the recording remain; last in epic #522.

**Acceptance:** Each command narrates its protocol steps live in the stated grouping.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="bounded-journal"></a>

### Keep the command journal bounded

**As a demo operator, I want the command journal not to keep every raw provider answer, so that long runs do not grow without bound.**

**Tracking:** Ticketed. Moved under epic #371 on 8 October. [#477 journal growth](https://github.com/lambdasistemi/singular/issues/477), [#522 epic: live narration and safe recovery](https://github.com/lambdasistemi/singular/issues/522).

**Now — superseded:** Moved out of M1 to tooling (#477, #522) on 26 October. Plan reviewed 9 October; parked ready to code; builds in the library session layer after #528 and #518 PR 2.

**Acceptance:** Journal size bounded while replay evidence is preserved.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="trace-warning"></a>

### Decide whether a failed trace file warns

**As a demo operator, I want a decision on whether a failed trace file write warns on stderr, so that trace failures are neither silent nor noisy by accident.**

**Tracking:** Decision. Moved under epic #371 on 8 October. [#483 trace warning](https://github.com/lambdasistemi/singular/issues/483).

**Now — superseded:** Moved out of M1 to tooling (#483) on 26 October. One question to answer when epic #522 reaches it.

**Acceptance:** Decision recorded and implemented.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="cached-replay"></a>

### Reuse the reconstructed registry between commands

**As Alice, Bob or Carl inspecting a registry repeatedly, I want my own local state to keep the rebuilt trie and its chain checkpoint so the next command processes only new history and detects history that no longer extends it, so that a second command does not cost what the first did, and a rollback or fork is never reported as current state.**

**Tracking:** Ticketed. Supersedes #436; child of epic #522. [#493 cached replay checkpoint](https://github.com/lambdasistemi/singular/issues/493).

**Now — superseded:** Moved out of M1 to tooling (#493) on 26 October. Plan reviewed 9 October (five pull requests; a public replay partition beside the wallet folders); parked ready to code after #477.

**Acceptance:** Cold and warm runs agree; incremental update, rollback and fork recovery and an interrupted write are covered with measured provider and replay work.

**Dependencies:** [Keep the command journal bounded](#bounded-journal)

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="truthful-receipts"></a>

### Receipts name the right party and every transaction expires

**As a CLI user, I want a provider transport error or a wallet shortfall never reported as a node refusal, every built transaction carrying a validity upper bound, and a booked request whose fold died picked up by the next command, so that recovery after an interruption is complete and the outcome words tell the truth.**

**Tracking:** Ticketed. Children of epic #522, placed 8 October. [#415 Koios transport error is not a node refusal](https://github.com/lambdasistemi/singular/issues/415), [#526 wallet floor shortfall is not node-unavailable](https://github.com/lambdasistemi/singular/issues/526), [#334 validity upper bound on every transaction](https://github.com/lambdasistemi/singular/issues/334), [#335 stranded booking reconciled](https://github.com/lambdasistemi/singular/issues/335), [#623 typed wallet shortfall for the other commands](https://github.com/lambdasistemi/singular/issues/623), [#624 devnet insert from an empty wallet](https://github.com/lambdasistemi/singular/issues/624).

**Now — planned:** #526 landed 13 October. Open in M1: #334 (a validity upper bound on every transaction), #335 (a stranded booking reconciled), #623 and #624 (wallet shortfalls in the builder's words); #415 moved to tooling. Each needs re-checking against the 0.17.0 commands.

**Acceptance:** Each outcome word is produced by a control for its real cause; an excluded fold is proven excluded; a stranded booking is folded or retracted, never doubled.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Re-check each against 0.17.0.

**Evidence:** No completion evidence claimed.

<a id="koios-retry-flake"></a>

### The Koios retry-ceiling test passes under full-suite load

**As a maintainer, I want the retry-ceiling test to pass whether it runs alone or inside the full suite, so that a green suite is believed.**

**Tracking:** Ticketed. Filed 9 October; fixed as a standalone change 13 October. [#531 retry-ceiling test fails under load](https://github.com/lambdasistemi/singular/issues/531).

**Now — landed:** Fixed by PR 601, merged 13 October (745d85c7); #531 closed.

**Acceptance:** The test passes in the full suite on three consecutive hosted runs.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None.

**Evidence:** [PR 601 merged (745d85c7): retry-ceiling test fixed](https://github.com/lambdasistemi/singular/pull/601)

<a id="negative-host-hardening"></a>

### The negative host and its devnets clean up after themselves and check every mutant

**As a maintainer, I want every negative-host pair and mutant to run in a hosted aggregate, and every devnet to stop and clean up by its own recorded identity, so that red means a real refusal failed, never a leftover devnet or an unchecked mutant.**

**Tracking:** Ticketed. Follow-ups of the negative host (#358) and of the main-tests work, filed 9 to 12 October. [#590 mutant self-check runs for one mutant of eight](https://github.com/lambdasistemi/singular/issues/590), [#552 pair for the protected-deposit update rule](https://github.com/lambdasistemi/singular/issues/552), [#551 one home for forbidden-transaction crafting](https://github.com/lambdasistemi/singular/issues/551), [#560 a finished part run leaves its devnet behind](https://github.com/lambdasistemi/singular/issues/560), [#553 devnets stopped by recorded pids](https://github.com/lambdasistemi/singular/issues/553), [#557 pinned node clients predate the unique devnet directory fix](https://github.com/lambdasistemi/singular/issues/557), [#587 a release control discards the verifier output](https://github.com/lambdasistemi/singular/issues/587).

**Now — superseded:** Moved out of M1 to tooling and assurance on 26 October. Filed, not started. #573 (devnet epochs long enough for a fold window, PR 602) landed 13 October.

**Acceptance:** All eight mutants checked inside the hosted aggregate; no devnet, node or directory left after any part run; concurrent devnets cannot delete each other.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** [PR 602 merged (e7b55ac9): 20000-slot devnet epochs (#573)](https://github.com/lambdasistemi/singular/pull/602)

<a id="harness-reliability"></a>

### Hosted journeys and controls fail only for product reasons

**As a reviewer, I want every red hosted job to mean a product defect, not a leaking or starving harness, so that a green run and a red run both say something about the code.**

**Tracking:** Ticketed. Harness defects filed by the lanes; on 17 October the CI disk filled twice and failed unrelated jobs. [#629 recovery controls count only prepared lines](https://github.com/lambdasistemi/singular/issues/629), [#659 release-archive journeys lose open-datum](https://github.com/lambdasistemi/singular/issues/659), [#663 run pages outside the speech check](https://github.com/lambdasistemi/singular/issues/663), [#667 two-actor control fails in setup](https://github.com/lambdasistemi/singular/issues/667), [#687 devnet memory grows with run length](https://github.com/lambdasistemi/singular/issues/687), [#690 two-actor runs leak a directory per run](https://github.com/lambdasistemi/singular/issues/690).

**Now — superseded:** Moved out of M1 to tooling and assurance on 26 October. Unstaffed. Each is a harness defect seen in hosted runs; none changes product behaviour.

**Acceptance:** Each ticket closed with a control that shows the old failure.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

## Registry command line and application binaries

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [The registry command line is five commands; applications are their own executables](#command-line-split) | enabler | Ticketed — [#528 registry-only CLI, open datum as its own executable](https://github.com/lambdasistemi/singular/issues/528), [#486 booking refuses what the state rules out](https://github.com/lambdasistemi/singular/issues/486), [#547 one shared flag reader for every binary](https://github.com/lambdasistemi/singular/issues/547) | superseded | Milestone 1 owner |
| [The documented invocations are derived from the binaries](#documented-flags-from-binaries) | enabler | Ticketed — [#538 derive documented invocations from the binaries](https://github.com/lambdasistemi/singular/issues/538) | superseded | Milestone 1 owner |
| [Know which release and commit I am running](#know-which-build) | product | Ticketed — [#695 Linux and macOS executables](https://github.com/lambdasistemi/singular/issues/695), [#696 readable help](https://github.com/lambdasistemi/singular/issues/696) | delivered | Ticket #695 owner |
| [Read help that says what each command does](#readable-help) | product | Ticketed — [#696 readable help](https://github.com/lambdasistemi/singular/issues/696) | landed | Ticket #696 owner |
| [Give the chain, contract and registry settings once](#settings-once) | product | Ticketed — [#702 settings from environment and file](https://github.com/lambdasistemi/singular/issues/702) | delivered | Ticket #696 owner |

<a id="command-line-split"></a>

### The registry command line is five commands; applications are their own executables

**As an application author, the open datum today and cardano-keri next, I want singular to offer only create, fold, reject, reclaim and inspect, and my application to be its own executable built on the Singular library, accepting Singular's flags unchanged, minting its own approval and having the library build the request around it, so that the registry carries no application code and the second application does not unpick the first.**

**Tracking:** Ticketed. Cleanup, not a logic change: runs in an exclusive window after #505 so every later slice is built on the new layout. [#528 registry-only CLI, open datum as its own executable](https://github.com/lambdasistemi/singular/issues/528), [#486 booking refuses what the state rules out](https://github.com/lambdasistemi/singular/issues/486), [#547 one shared flag reader for every binary](https://github.com/lambdasistemi/singular/issues/547).

**Now — superseded:** The five-command registry line of the earlier contract; on 0.17.0 `singular` creates registries, signs and submits, and the application binaries carry the rest. PR 535 merged on 11 October 06:41 UTC (c6748950): singular offers only create, fold, reject, reclaim and inspect; the open datum is its own executable in its own trees (applications/open-datum/, its own Aiken project and cabal package); the registry trees hold no open-datum code; every published script hash is unchanged; the booking refusal (#486) refuses before signing in every ordinary command. The one acceptance item left unmet, a single reader for the common flags, was closed by PR 554 (#547), merged on 11 October 16:32 UTC (95e1d880): singular, open-datum and the negative host read the common flags through one function in registry-cli. The cardano-keri stub merged on 12 October 12:55 UTC (6d2de3a5, PR 561): a second application registers, convicts and folds its own key on a devnet with its own policy through the library, needing nothing from the open datum. #528 is closed.

**Acceptance:** singular accepts only registry commands; the open-datum executable covers insert, update and terminate; no registry module imports the open-datum package; a cardano-keri stub registers and convicts through the library on a devnet.

**Dependencies:** [Run a contract that admits only register and terminate](#restrict-runnable-contract)

**Next:** None in this milestone.

**Evidence:** [PR 535 merged (c6748950)](https://github.com/lambdasistemi/singular/pull/535), [#538 follow-up: structured documented-commands check](https://github.com/lambdasistemi/singular/issues/538), [PR 554 merged (95e1d880): one shared flag reader](https://github.com/lambdasistemi/singular/pull/554), [PR 561 merged (6d2de3a5): the cardano-keri stub](https://github.com/lambdasistemi/singular/pull/561), [release 0.17.0](https://github.com/lambdasistemi/singular/releases/tag/v0.17.0)

<a id="documented-flags-from-binaries"></a>

### The documented invocations are derived from the binaries

**As a reader of the documentation, I want every documented command invocation checked against what the shipped binaries accept, so that the docs never show a flag the command refuses.**

**Tracking:** Ticketed. Follow-up of the command-line split (#528, #547). [#538 derive documented invocations from the binaries](https://github.com/lambdasistemi/singular/issues/538).

**Now — superseded:** Moved out of M1 to tooling (#538) on 26 October. Filed, not started.

**Acceptance:** The documented-flags check reads the binaries, not prose.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None in this milestone.

**Evidence:** No completion evidence claimed.

<a id="know-which-build"></a>

### Know which release and commit I am running

**As any user of singular or open-datum, I want `--version` and the first line of help to print the program, its release and the commit it was built from, so that I can tell what I am running and report it.**

**Tracking:** Ticketed. The identity line came with the executables (PR 698) and the help rewrite (PR 701). [#695 Linux and macOS executables](https://github.com/lambdasistemi/singular/issues/695), [#696 readable help](https://github.com/lambdasistemi/singular/issues/696).

**Now — delivered:** Released in 0.13.0: every packaged build (the tarball, nix run, a build from the archive) prints `<program> <release> (commit <commit>)`, and the release checks read it.

**Acceptance:** `--version` prints the release version and commit on every packaged build, checked in CI.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None.

**Evidence:** [v0.13.0 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.0), [PR #698](https://github.com/lambdasistemi/singular/pull/698)

<a id="readable-help"></a>

### Read help that says what each command does

**As a Cardano developer new to Singular, I want a one-screen overview, per-command help with every option described, its default and environment variable, examples, and short errors that point at the right help, so that I can use the commands without reading the source.**

**Tracking:** Ticketed. Help, usage, refusals and completion on opt-env-conf landed in PR 701; the follow-up on misleading messages and examples is on a parked local branch. [#696 readable help](https://github.com/lambdasistemi/singular/issues/696).

**Now — landed:** Released in 0.13.0: singular and open-datum are rebuilt on opt-env-conf; the overview fits one screen; every command has its own help with defaults, environment variables, examples for writes and exit statuses; a refused command line prints the refusal, the usage, the nearest command and exits 2; shell completion for bash, zsh and fish. Remaining: some messages are still misleading and some commands lack examples.

**Acceptance:** Every command and option meets the cli-user-first bar, help snapshots under test.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Release the parked follow-up on messages and examples.

**Evidence:** [PR #701 help](https://github.com/lambdasistemi/singular/pull/701), [v0.13.0 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.0)

<a id="settings-once"></a>

### Give the chain, contract and registry settings once

**As a Cardano developer running Demo 1, I want to put the Koios URL, network magic, network time, blueprint, state directory and state token in environment variables or a singular.json file, so that I stop typing the same six flags on every command.**

**Tracking:** Ticketed. Delivered by PR 703; the issue is still open. The signer, passphrase, token file and trace settings stay on the command line by design. [#702 settings from environment and file](https://github.com/lambdasistemi/singular/issues/702).

**Now — delivered:** Released in 0.13.0: each of the six settings comes from its flag, then its environment variable (`SINGULAR_KOIOS_URL` and so on), then a key in `singular.json` or the file named by `--config` or `SINGULAR_CONFIG`; a file naming a passphrase is refused.

**Acceptance:** The six settings resolve flag, environment, file, default, documented in the command reference.

**Dependencies:** [Read help that says what each command does](#readable-help)

**Next:** None. Close #702.

**Evidence:** [PR #703 settings](https://github.com/lambdasistemi/singular/pull/703), [v0.13.0 release](https://github.com/lambdasistemi/singular/releases/tag/v0.13.0)

## Wallets and signing

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Create a wallet and sign from an encrypted vault](#wallet-in-a-vault) | product | Ticketed — [#490 wallet, vault and signing](https://github.com/lambdasistemi/singular/issues/490), [#638 create a wallet into a vault](https://github.com/lambdasistemi/singular/issues/638), [#639 sign a bundle from the vault](https://github.com/lambdasistemi/singular/issues/639), [#641 registry writes sign from the vault](https://github.com/lambdasistemi/singular/issues/641), [#642 open-datum and the guides](https://github.com/lambdasistemi/singular/issues/642) | landed | Milestone 1 owner |
| [Sign a write elsewhere and submit it without sending anything twice](#sign-externally) | product | Ticketed — [#640 submit a signed bundle](https://github.com/lambdasistemi/singular/issues/640), [#641 registry writes end in a bundle](https://github.com/lambdasistemi/singular/issues/641), [#642 open-datum writes end in a bundle](https://github.com/lambdasistemi/singular/issues/642) | landed | Milestone 1 owner |
| [Retire the plaintext key file](#retire-key-file) | product | Ticketed — [#672 retire the key file and move the harnesses to the vault](https://github.com/lambdasistemi/singular/issues/672) | planned | Milestone 1 owner |

<a id="wallet-in-a-vault"></a>

### Create a wallet and sign from an encrypted vault

**As Alice, I want to create my wallet with singular itself, see its address and sign every write from a passphrase-encrypted vault, so that I never install cardano-cli and my key never sits on disk in plaintext.**

**Tracking:** Ticketed. Epic #490, split into five tickets on 15 October; #490 stays open for #672. [#490 wallet, vault and signing](https://github.com/lambdasistemi/singular/issues/490), [#638 create a wallet into a vault](https://github.com/lambdasistemi/singular/issues/638), [#639 sign a bundle from the vault](https://github.com/lambdasistemi/singular/issues/639), [#641 registry writes sign from the vault](https://github.com/lambdasistemi/singular/issues/641), [#642 open-datum and the guides](https://github.com/lambdasistemi/singular/issues/642).

**Now — landed:** `singular wallet create --vault FILE` makes a fresh key offline into an age file locked by a passphrase, refuses to overwrite and prints the address; `--vault FILE` with `--passphrase-fd N` on any registry or open-datum write signs in memory and submits. Demo 1 on the devnet runs Alice this way.

**Acceptance:** Creation, overwrite refusal, a wrong passphrase and a signed write covered by executed controls; Demo 1 runs a vault wallet end to end on the devnet.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Shown in release 0.12.0 and the preprod run.

**Evidence:** [PR 647 merged: create a wallet into a vault](https://github.com/lambdasistemi/singular/pull/647), [PR 665 merged: sign a bundle from the vault](https://github.com/lambdasistemi/singular/pull/665), [PR 675 merged 73e9c2c3: registry writes](https://github.com/lambdasistemi/singular/pull/675), [PR 685 merged 4ba0f5b4: open-datum writes](https://github.com/lambdasistemi/singular/pull/685), [PR 688 merged 0b3c04c3: Demo 1 with wallets from singular wallet create](https://github.com/lambdasistemi/singular/pull/688)

<a id="sign-externally"></a>

### Sign a write elsewhere and submit it without sending anything twice

**As Bob, I want a write to give me a bundle of unsigned transactions I sign with my own signer, then send with singular submit, so that I never hand singular my key, and a repeated submit sends only what is missing.**

**Tracking:** Ticketed. Same epic #490. [#640 submit a signed bundle](https://github.com/lambdasistemi/singular/issues/640), [#641 registry writes end in a bundle](https://github.com/lambdasistemi/singular/issues/641), [#642 open-datum writes end in a bundle](https://github.com/lambdasistemi/singular/issues/642).

**Now — landed:** A write with `--wallet-address` and `--bundle` builds the whole chain, writes one bundle and exits with status 19 (waiting for signatures); the next write of that registry by that wallet stops while the bundle is pending. `singular submit` checks each witness against the exact body and key and sends in order. Limits stated in the guides: a pending bundle stops writes only in its own registry; a bundle whose members carry no deadline and that can never land keeps stopping its wallet (#334), with `--seed` or `--state-dir` as the way out.

**Acceptance:** A witness for another body or key refused; an expired body refused; a repeated submit sends only the missing transactions; Bob signs externally in Demo 1 on the devnet.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Shown in release 0.12.0 and the preprod run.

**Evidence:** [PR 674 merged 45cd8a75: submit](https://github.com/lambdasistemi/singular/pull/674), [PR 675 merged 73e9c2c3: registry bundles](https://github.com/lambdasistemi/singular/pull/675), [PR 685 merged 4ba0f5b4: open-datum bundles](https://github.com/lambdasistemi/singular/pull/685), [PR 689 merged a1cb80cc: the guides](https://github.com/lambdasistemi/singular/pull/689)

<a id="retire-key-file"></a>

### Retire the plaintext key file

**As a Singular user, I want the write commands to refuse a plaintext key file by name, so that no guide or harness can lead me back to a key on disk.**

**Tracking:** Ticketed. Includes open-datum's key file, the bounded registry journey and the deployment tool (decisions of 17 October). [#672 retire the key file and move the harnesses to the vault](https://github.com/lambdasistemi/singular/issues/672).

**Now — planned:** Waits by the operator's decision of 18 October: not before the review. Most hosted harnesses still sign with key files; the vault controls seal devnet keys with a test-only tool. The guides already teach only the vault and the external signer. Still open after 0.17.0.

**Acceptance:** `--help` of every write prints no key-file flag; a key-file invocation is refused by name; every hosted journey runs with a vault and stays green.

**Dependencies:** [Create a wallet and sign from an encrypted vault](#wallet-in-a-vault); [Sign a write elsewhere and submit it without sending anything twice](#sign-externally)

**Next:** After the 22 October review, when the operator releases it.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `fdbbbc384609165b4acebf11b8c82346ef47e9632c7f885a026d9a75639d1908`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
