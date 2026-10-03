# October 2026

> **Week of Monday 28th** — A structural clean-up week: command entry points are made small, every source falls under lint and format policy, and Aiken documentation is published. In parallel the protected open datum goes from model to validator to a lifecycle run through the ordinary command line. The week ends with the first preprod demonstration of one registry and one key and the 0.9.0 release.

## Thursday 1st

### Coherent reads, recovery and the preprod demonstration (PV)

The command line works through an acquired node interface ([#327][327]) with indexer-backed coherent reads ([#328][328]), and recovers its state after an uncertain submission or a rollback ([#329][329]). A folder can reject a pending request before the retraction deadline ([#338][338]). The preprod demonstration of one registry and one key is delivered ([#339][339]) together with a backend contract suite and release evidence ([#337][337]).

## Friday 2nd

### Release 0.9.0 and a richer CLI (PV)

Release 0.9.0 is cut and the site is reconciled with registry mode, manifests and releases ([#353][353]). The command line gains separate book and fold commands ([#367][367]), an opt-in phase log with a timestamped journal ([#366][366]), clearing of expired requests ([#374][374]), and text keys on every command with the envelope built by insert ([#365][365], [#369][369]). Refused transactions are re-evaluated with traced validators to report the chain's own refusal reason ([#357][357]), registry rows move onto generic conformance programs ([#373][373]), and Lean's batch laws are exposed as driver questions ([#349][349]). Requirement names are made descriptive throughout ([#378][378]). Reclaim of a pending request, the next conformance migration and a persistent indexer socket plan remain open.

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
[373]: https://github.com/lambdasistemi/singular/pull/373
[374]: https://github.com/lambdasistemi/singular/pull/374
[378]: https://github.com/lambdasistemi/singular/pull/378
