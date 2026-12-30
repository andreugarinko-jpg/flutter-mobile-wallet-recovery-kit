# Milestones, Acceptance, and Budget

Proposed request: USD 30,000. Planning duration: ten calendar weeks from an agreed start. Acceptance is against recorded toolchain, SDK, wallet, network, and device versions.

| Milestone | Period | Engineering hours | External allowance | Payment |
| --- | --- | --- | --- | --- |
| M1: feasibility and acceptance baseline | Weeks 1–2 | 75 × $60 = $4,500 | — | $4,500 |
| M2: core model and first eight scenarios | Weeks 3–5 | 150 × $60 = $9,000 | — | $9,000 |
| M3: complete catalogue and execution evidence | Weeks 6–8 | 150 × $60 = $9,000 | — | $9,000 |
| M4: review, device acceptance, release, handover | Weeks 9–10 | 65 × $60 = $3,900 | 60 × $60 = $3,600 | $7,500 |
| Total | 10 weeks | 440 hours / $26,400 | $3,600 | $30,000 |

Rates, external hours, and review cost are budget estimates, not contracted third-party prices. The independent reviewer/device tester is not yet selected. No hardware purchase, recurring backend, paid runtime service, token purchase, or personal living-cost line is included.

## M1

Resolve dependencies with a compatible SDK; record exact versions; map existing upstream tests; publish a sixteen-scenario specification with oracles; run authorization and message signing through a compatible wallet on Android; agree the reference wallet matrix and a route to physical-device acceptance. Request technical coverage feedback without representing that a maintainer or pilot has agreed to participate.

Done when the version record, scenario requirements, executed baseline report, device-testing plan, and agreed acceptance matrix are reviewable. If SDK, device, or upstream-overlap prerequisites fail, report the blocker before expanding work. No silent substitution of fixtures for live acceptance is allowed.

## M2

Deliver the pure Dart recovery model, selected Flutter integration, public-operation journal boundary, JSON/HTML/JUnit reporting, and scenarios F01–F07/F14. Include a deliberately faulty reference and repaired reference with an oracle that rejects the faulty outcome. Reports exclude seeds, private keys, authorization tokens, authenticated RPC URLs, and unbroadcast signed payloads.

Done when the first eight scenarios are executable in their declared modes, core checks pass, and the faulty/repaired comparison produces its expected opposite outcomes. Existing SDK behavior is credited rather than presented as a newly invented feature.

## M3

Implement all sixteen distinct scenario specifications and the two sample app reference flows. At least eight scenarios must have executed Android emulator/device evidence; fixture tests alone do not satisfy that requirement. Publish a clean-checkout CI run and separately labelled devnet wallet/transaction reports with original signatures and observed outcomes where available.

Done when the complete versioned catalogue, all declared fixture checks, required Android executions, and the agreed real-wallet devnet checks are published. Unsupported wallet capabilities are reported honestly and resolved against the matrix agreed in M1; they are not counted as passes. No adoption or download threshold is promised.

## M4

An external reviewer evaluates integration boundaries, recovery decisions, evidence quality, and setup instructions. Record findings and remediation. A compatible physical-device tester executes the agreed Seed Vault Wallet interoperability path, with human approval handled by the device owner. This is functional interoperability evidence, not proof or audit of hardware key isolation.

Done when review and remediation evidence, device/wallet versions, a fresh setup check, release tag, final reports, documentation, and handover are accepted. Agree the review response period and remediation rounds at project start, within this budget and schedule. Work after final acceptance needs a separately agreed scope; no indefinite maintenance commitment is created.
