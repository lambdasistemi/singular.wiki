# October 2026

> **Week of Monday 28th** — A structural clean-up week: command entry points are made small, every source falls under lint and format policy, and Aiken documentation is published. In parallel the protected open datum goes from model to validator to a lifecycle run through the ordinary command line. The week ends with the first preprod demonstration of one registry and one key and the 0.9.0 release.

## Thursday 1st

### Coherent reads, recovery and the preprod demonstration (PV)

The command line works through an acquired node interface ([#327][327]) with indexer-backed coherent reads ([#328][328]), and recovers its state after an uncertain submission or a rollback ([#329][329]). A folder can reject a pending request before the retraction deadline ([#338][338]). The preprod demonstration of one registry and one key is delivered ([#339][339]) together with a backend contract suite and release evidence ([#337][337]).

## Friday 2nd

### Release 0.9.0 and a richer CLI (PV)

Release 0.9.0 is cut and the site is reconciled with registry mode, manifests and releases ([#353][353]). The command line gains separate book and fold commands ([#367][367]), an opt-in phase log with a timestamped journal ([#366][366]), clearing of expired requests ([#374][374]), and text keys on every command with the envelope built by insert ([#365][365], [#369][369]). Refused transactions are re-evaluated with traced validators to report the chain's own refusal reason ([#357][357]), registry rows move onto generic conformance programs ([#373][373]), and Lean's batch laws are exposed as driver questions ([#349][349]). Requirement names are made descriptive throughout ([#378][378]). Reclaim of a pending request, the next conformance migration and a persistent indexer socket plan remain open.

## Thursday 8th

### The tracker made honest, and two rulings on the command line (PV)

A sweep of all 151 open issues against main and the milestone scope settled this morning. Thirty-two issues and two deferred drafts closed as done or superseded; every open issue now carries a milestone. The conformance-bible epic and its children moved to assurance; the dead naming-era journey executables are deleted under one ticket; the Scalus experiment, the naming command-line tool and the 30 October naming stretch are closed. A new milestone, [Shareable script family][m6], holds the shared-script validator redesign and Demo 2. The Demo 1 review card moves to 22 October.

Two rulings came out of the sweep. The Singular executable is the registry only; the open datum becomes its own executable built on the Singular library, which is how cardano-keri's `ckeri` will be built ([#528][528]). Every request carries a tag minted by Singular's request policy, untagged outputs at the request address are spendable by anyone, and every tagged request has an exit ([#529][529]). The fleet rule that every ticket is searched and placed before filing landed in the shared skills.

## Sunday 18th

### Release 0.12.0 and Demo 1 on preprod (PV)

Release 0.12.0 ships the wallet vault and the external signer: every write signs from an encrypted vault in one command, or ends in a bundle another machine signs and `singular submit` sends without sending anything twice ([v0.12.0][v0120]). The same evening Demo 1 runs on preprod from that release: Alice signs from her vault, Bob signs externally, fourteen transactions land and every expected refusal appears, on a registry created by an earlier release. The one-command rehearsal recording merges ([#693][693]).

## Monday 19th

### Ready-built executables and a command line a user can read (PV)

Release 0.13.0 is the first with executables for Linux on x86_64 and macOS on Apple Silicon: download, check against `SHA256SUMS`, unpack and run `singular --version`, which prints the release and the commit ([v0.13.0][v0130], [#698][698]). The command line is rebuilt on opt-env-conf with a one-screen overview, per-command help, short errors and shell completion ([#701][701]); six settings come from environment variables or a `singular.json` file ([#703][703]). The Demo 1 preprod runbook is published and the Demo 1 shell repository is linked from the docs ([#697][697], [#700][700]). Protected rejection is paused until after the review.

## Tuesday 20th

### Release pages a user can read (PV)

Every release page from 0.2.0 on gets a title that says what it gives and notes in plain language, with steps that match its files; three factual errors in old notes are corrected. The pipeline now titles a release by version, lists each change once and leads with the executables ([#705][705]), confirmed on release 0.13.1 ([v0.13.1][v0131]).

[327]: https://github.com/lambdasistemi/singular/pull/327
[328]: https://github.com/lambdasistemi/singular/pull/328
[329]: https://github.com/lambdasistemi/singular/pull/329
[337]: https://github.com/lambdasistemi/singular/pull/337
[338]: https://github.com/lambdasistemi/singular/pull/338
[339]: https://github.com/lambdasistemi/singular/pull/339
[349]: https://github.com/lambdasistemi/singular/pull/349
[353]: https://github.com/lambdasistemi/singular/pull/353
[357]: https://github.com/lambdasistemi/singular/pull/357
[365]: https://github.com/lambdasistemi/singular/pull/365
[366]: https://github.com/lambdasistemi/singular/pull/366
[367]: https://github.com/lambdasistemi/singular/pull/367
[369]: https://github.com/lambdasistemi/singular/pull/369
[528]: https://github.com/lambdasistemi/singular/issues/528
[529]: https://github.com/lambdasistemi/singular/issues/529
[m6]: https://github.com/lambdasistemi/singular/milestone/6
[374]: https://github.com/lambdasistemi/singular/pull/374
[378]: https://github.com/lambdasistemi/singular/pull/378
[v0120]: https://github.com/lambdasistemi/singular/releases/tag/v0.12.0
[v0130]: https://github.com/lambdasistemi/singular/releases/tag/v0.13.0
[v0131]: https://github.com/lambdasistemi/singular/releases/tag/v0.13.1
[693]: https://github.com/lambdasistemi/singular/pull/693
[697]: https://github.com/lambdasistemi/singular/pull/697
[698]: https://github.com/lambdasistemi/singular/pull/698
[700]: https://github.com/lambdasistemi/singular/pull/700
[701]: https://github.com/lambdasistemi/singular/pull/701
[703]: https://github.com/lambdasistemi/singular/pull/703
[705]: https://github.com/lambdasistemi/singular/pull/705
