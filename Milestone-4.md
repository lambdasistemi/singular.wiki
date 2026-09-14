# Manage a naming registry from any machine

Last reconciled: **2026-09-14T15:01:29.405Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/singular/milestone/4).

As a naming-registry user, I want one installable command to manage names, rebuild the mirror from a node and drain pending requests. A registration deposit is set at deployment and becomes refundable on Over. The command is being scoped against the existing lifecycle; the deposit refund destination remains an operator decision. The folder is in development and the follower awaits the deployment prerequisite.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title Manage a naming registry from any machine - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Manage names with one executable
    naming-command Manage the registry through one command [in-progress] :active, naming-command, 2025-01-01, 1d
    registration-deposit Lock a deposit while a name is held [decision] :crit, registration-deposit, 2025-01-01, 1d
    section A writer on a second machine
    deployment Attach to a persistent registry [in-progress] :active, deployment, 2025-01-01, 1d
    follower Rebuild the trie from the node [blocked] :crit, follower, 2025-01-02, 1d
    section A permissionless folder
    folder Drain a queue in measured batches [in-progress] :active, folder, 2025-01-01, 1d
    section Delivery and operation
    journey Rebuild and drain from a fresh checkout [planned] :journey, 2025-01-03, 1d
    maintenance Keep the product map and recovery record current [standing] :milestone, maintenance, 2025-01-01, 0d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Manage names with one executable

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [naming-command Manage the registry through one command](#naming-command) | product | Unticketed work | in-progress | Naming executable owner |
| [registration-deposit Lock a deposit while a name is held](#registration-deposit) | product | Decision | decision | Operator, with milestone desk recording the ruling |

### naming-command

**As a naming-registry user, I want an installable singular-naming executable exposing the existing naming operations individually, so that I can inspect and manage my chosen registry from the terminal.**

**Tracking:** Unticketed work. A dedicated owner is checking the existing APIs and preparing the delivery issue; it will preserve the frozen follower and folder acceptance.

**Now — in-progress:** The user requested this artifact. A single owner is preparing the command map and implementation ticket; no executable is yet delivered.

**Acceptance:** Install the released executable, select a deployment and invoke supported naming actions with user-chosen values through the same command exercised on devnet. Integrate follower and folder commands after their tickets land.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** File the bounded implementation ticket from the existing APIs, then implement, test and release the command.

**Evidence:** No completion evidence claimed.

### registration-deposit

**As a registry deployer, I want to set a registration deposit at deployment that becomes refundable on Over, so that holding names locks capital and makes squatting expensive.**

**Tracking:** Decision. Operator settled deposit rather than fee, refund on Over and amount as a deployment parameter. Refund destination must be settled before the separate protocol ticket is frozen.

**Now — decision:** The deposit amount is a deployment parameter; refund is on Over. Refund destination remains unresolved. No new pricing administrator or existing deployment change has been authorized.

**Acceptance:** The ruled deposit behavior is represented in Lean before implementation; real transaction checks enforce the configured deposit and its refund at Over, and the naming executable exposes the implemented deployment setting.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Settle the refund destination, then commission the separate Lean-first protocol diff and command integration without widening existing ticket acceptance.

**Evidence:** No completion evidence claimed.

## A writer on a second machine

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [deployment Attach to a persistent registry](#deployment) | enabler | Ticketed — [Persistent deployment PR #106](https://github.com/lambdasistemi/singular/pull/106) | in-progress | On-chain milestone owner |
| [follower Rebuild the trie from the node](#follower) | product | Ticketed — [#107](https://github.com/lambdasistemi/singular/issues/107) | blocked | Registry follower ticket owner |

### deployment

**As a registry writer, I want a deployment manifest that identifies the existing registry, so that I can attach to the same on-chain state.**

**Tracking:** Ticketed. External prerequisite owned by the on-chain milestone; not an additional ticket in this milestone. [Persistent deployment PR #106](https://github.com/lambdasistemi/singular/pull/106).

**Now — in-progress:** The persistent deployment PR is open; its manifest and copied mirror interface have not landed.

**Acceptance:** The persistent deployment PR is merged to main and exposes the manifest and mirror contract.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Observe the merge before dispatching the follower.

**Evidence:** [Open deployment PR](https://github.com/lambdasistemi/singular/pull/106)

### follower

**As a writer on a second machine, I want to rebuild the trie with the manifest and node socket, so that I can fold without obtaining another machine's mirror.**

**Tracking:** Ticketed. Includes deployment follow, root equality refusal, attach --rebuild and incremental replay from the last point. [#107](https://github.com/lambdasistemi/singular/issues/107).

**Now — blocked:** Blocked on the persistent deployment PR reaching main. The ticket brief is prepared; implementation has not been dispatched.

**Acceptance:** A fresh checkout with only the manifest rebuilds from a preprod node and folds successfully; the devnet deletion-and-rebuild test runs in CI; onboarding uses follow.

**Dependencies:** [deployment: Attach to a persistent registry](#deployment)

**Next:** Dispatch after the deployment merge, then implement and release the frozen ticket.

**Evidence:** No completion evidence claimed.

## A permissionless folder

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [folder Drain a queue in measured batches](#folder) | product | Ticketed — [#104](https://github.com/lambdasistemi/singular/issues/104) | in-progress | Folder loop ticket owner |

### folder

**As a permissionless folder, I want to drain pending requests using batches sized by node evaluation, so that I need neither a fixed batch limit nor manual retries.**

**Tracking:** Ticketed. Includes deterministic ordering, halving on size or execution-unit refusal, confirmation, fresh proofs, poisoned-request reporting and batch narration; supersedes the closed batch-limit story in #71. [#104](https://github.com/lambdasistemi/singular/issues/104).

**Now — in-progress:** The folder ticket has an open draft PR and implementation is underway. The root baseline passed; the adaptive devnet behavior has not yet been demonstrated.

**Acceptance:** The CI devnet test drains varied-size requests in multiple batches, ends at the mirror root and reports/skips one poisoned request; the runbook explains the folder and preprod uses fold-all.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Continue implementation and the devnet failure control. Preprod execution waits for the on-chain milestone to hand over the deployed manifest and release the shared registry.

**Evidence:** [Folder loop draft PR](https://github.com/lambdasistemi/singular/pull/113)

## Delivery and operation

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [journey Rebuild and drain from a fresh checkout](#journey) | outcome | Ticketed — [#107](https://github.com/lambdasistemi/singular/issues/107), [#104](https://github.com/lambdasistemi/singular/issues/104) | planned | Off-chain milestone owner |
| [maintenance Keep the product map and recovery record current](#maintenance) | operation | Standing obligation | standing | Off-chain milestone owner |

### journey

**As a new registry writer, I want to rebuild from a manifest and drain a queue larger than one transaction, so that I can operate the registry from any machine.**

**Tracking:** Ticketed. Combined milestone outcome; neither ticket alone establishes this complete journey. [#107](https://github.com/lambdasistemi/singular/issues/107), [#104](https://github.com/lambdasistemi/singular/issues/104).

**Now — planned:** The integrated preprod outcome has not been executed. Transfer to this milestone is authorized once the on-chain milestone supplies a verified deployment handoff and releases the shared registry; no further approval is needed. The two tools will use it sequentially.

**Acceptance:** A fresh checkout with only the deployment manifest rebuilds the mirror from a preprod node and drains a queue of requests that cannot fit one transaction.

**Dependencies:** [follower: Rebuild the trie from the node](#follower); [folder: Drain a queue in measured batches](#folder)

**Next:** After both tools land, verify this connected journey and link the released runnable artifact.

**Evidence:** No completion evidence claimed.

### maintenance

**As an operator, I want current evidence and recoverable ownership, so that I can see delivery gaps and resume interrupted work.**

**Tracking:** Standing obligation. Milestone owner obligation; no implementation ticket is needed.

**Now — standing:** The desk maintains this story register and a separate recovery ledger.

**Acceptance:** Every landing and desk sweep reconciles ticket evidence, contracts and dependencies and publishes the generated page.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Update both records when product state changes.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `4ddad49be6c715b6cda8d70ace80615681026506ad892d60785b4797ef199468`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
