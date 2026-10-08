# Singular delivery roadmap

As a KERI integrator, I want to register an identity and permanently terminate its original registry entry, while later Singular capabilities leave that instance's contract unchanged. As a future registry consumer, I want the additional edges and their existing work to remain available for a later release.

**Scope settled 8 October 2026.** These are delivery boundaries, not completion claims or permission to start new workers. Existing owners, pauses, candidate history and evidence remain intact.

## Milestone outcomes

| Milestone | Outcome | Required registry edges | Existing delivery |
|---|---|---|---|
| [Permanent registry for KERI](https://github.com/lambdasistemi/singular/milestone/1) | Register, maintain application data and permanently terminate on the original instance | `insertActive`, `updateTerminal` | [Demo 1](https://github.com/lambdasistemi/singular/issues/301), [open-datum application](https://github.com/lambdasistemi/singular/issues/310), [permanent preservation and bounded contract](https://github.com/lambdasistemi/singular/issues/507) |
| [Shareable script family](https://github.com/lambdasistemi/singular/milestone/6) | One published copy of the request validator, the witness policies and the application script serves every registry; participants discover the scripts they need from the chain and publish only what is missing (Demo 2) | No new registry edge; the script family changes hash once | [Shareable caches](https://github.com/lambdasistemi/singular/issues/355), [Demo 2](https://github.com/lambdasistemi/singular/issues/473); not needed for KERI, so after Demo 1 and before the extensions |
| [Registry extensions](https://github.com/lambdasistemi/singular/milestone/5) | Attest termination, reserve and activate keys, remove reservations or active entries | `witnessTerminal`, `insertAbsent`, `updateActive`, `deleteAbsent`, `deleteActive` | [Retained registry work](https://github.com/lambdasistemi/singular/issues/154); explicit later delivery, not first-milestone gates |
| [Programmable naming and escrow](https://github.com/lambdasistemi/singular/milestone/3) | Manage application-bound names and pay the first non-retired name in an ordered list | The edges its accepted consumer model requires, including terminal attestation for escrow | [Programmable naming](https://github.com/lambdasistemi/singular/issues/97), [Name Your Address](https://github.com/lambdasistemi/singular/issues/141) |
| [Tooling, performance and maintainability](https://github.com/lambdasistemi/singular/milestone/4) | Reuse checked history, rebuild node-backed views, drain queues and maintain focused modules | No new registry edge required by this milestone | Existing follower/folder/naming tooling, persistent indexing, optional local-indexer readback and [module refactor](https://github.com/lambdasistemi/singular/issues/432) |
| [Assurance refinements](https://github.com/lambdasistemi/singular/milestone/2) | Extend coverage and compiled-program assurance across releases | Scope follows the release being claimed | Existing deferred assurance; it does not waive the first release's required boundary checks |

The product sequence is the permanent two-edge registry, the shareable script family with Demo 2, the five registry extensions, then the naming and escrow consumer release. Tooling and assurance retain their own dependencies and execution authority. GitHub's milestone numbers are stable identifiers: the registry-extension milestone has URL number 5 but is the second product milestone.

```mermaid
flowchart TD
  A[Permanent two-edge registry] -->|later contract| B[Five registry extensions]
  P[Preserved broader work] -->|reused in| B
  B -->|witnesses support| C[Naming and escrow]
  classDef first fill:#dbeafe,stroke:#2563eb,color:#172554
  classDef later fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef retained fill:#fef3c7,stroke:#d97706,color:#78350f
  class A first
  class B,C later
  class P retained
```

The arrow between releases does not mean state migration. Each original instance retains its own deployed contract. A later release may recognize both contracts; an unknown or inconsistent identity must fail explicitly.

## The open-datum application stays

Registration delivers the active token, payload and protected deposit to the application. A controller-authorized payload update spends and recreates the application output while preserving its token, control fields and deposit; it requires no registry edge. Termination burns that token through `updateTerminal` and releases the deposit. These duties are already the [application contract](https://github.com/lambdasistemi/singular/issues/310), not new edge work.

KERI close/reopen is likewise application-level. The operator reports that KERI's Lean model does not consume terminal witnesses. That settles the consumer scope used here; it is not a fresh independent model execution or actual KERI integration receipt.

## Preserve first, then restrict

The [bounded-contract epic](https://github.com/lambdasistemi/singular/issues/507) has three serial children:

1. [Preserve the broader work permanently](https://github.com/lambdasistemi/singular/issues/504): retain exact Lean/on-chain source, relevant candidates and evidence on a remote branch, proposed name `preserve/m2-registry-extensions`, with a recoverable manifest and cleanup exclusion. This branch is required work, not yet claimed created.
2. [Deliver the runnable restricted contract](https://github.com/lambdasistemi/singular/issues/505): update the explicit Lean boundary first, then align compiled admission, builders, codecs and identities while reusing Demo 1.
3. [Verify the packaged boundary](https://github.com/lambdasistemi/singular/issues/506): reproduce allowed behavior and intended refusals for all five deferred edges, including independent transactions, alternate paths and mixed batches.

The existing model admits `witnessTerminal` without an application approval. Restricting the application's approval policy alone therefore does not prove the required two-edge boundary. Preserving broader source or hiding a CLI command does not enforce the deployed contract either.

## What remains open

Two rulings of 8 October reshape the first milestone's command line and request format. The Singular executable is the registry only (create, fold, reject, reclaim, inspect); the open datum becomes its own executable built on the Singular library, the way cardano-keri's `ckeri` will be ([#528](https://github.com/lambdasistemi/singular/issues/528)). Every request carries a tag minted by Singular's request policy, untagged outputs at the request address are spendable by anyone, and every tagged request has an exit ([#529](https://github.com/lambdasistemi/singular/issues/529)). The 8 October sweep placed every open issue in a milestone; the conformance-bible epic and its children are assurance work, not milestone gates.

The first milestone still needs its bounded artifact, applicable request exits/refunds, independent-actor Demo 1 evidence, permanent contract recognition and KERI consumer correspondence. [Compatibility work](https://github.com/lambdasistemi/singular/issues/480) must inventory older deployments separately; a new restricted artifact cannot retroactively constrain or abandon them.

Consumer conformance and demonstrated KERI integration are distinct. The operator has not yet selected whether actual integration is an additional closure requirement; this restructure does not declare the first milestone complete.

The extension milestone has retained tickets for [terminal attestation](https://github.com/lambdasistemi/singular/issues/158), [custody wire](https://github.com/lambdasistemi/singular/issues/178), [reservation command](https://github.com/lambdasistemi/singular/issues/211) and [activation](https://github.com/lambdasistemi/singular/issues/179). The two deletion delivery slices remain explicitly unticketed, owned by the project desk for later decomposition. Their presence in a model or source tree is not delivery evidence.

The [earlier delivery register](Milestone-1) preserves its original evidence and gaps; it is not the revised milestone completion checklist. The [Demo 1 page](Demo-Path-2026-2027) retains the concrete demonstration requirements. No conformance row changed state, no issue was closed and no paused lane was resumed by this restructuring.
