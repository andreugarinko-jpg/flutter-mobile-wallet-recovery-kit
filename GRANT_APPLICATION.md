# Solana Mobile Builder Grants Application

Submitted to Solana Mobile Builder Grants on 2026-12-30. The official Airtable form acknowledged receipt. This document records the proposed scope and applicant information; it is not a funding award or executed delivery agreement. See [the submission record](docs/SUBMISSION.md).

Project repository: https://github.com/andreugarinko-jpg/flutter-mobile-wallet-recovery-kit

Grant pitch (PDF): https://github.com/andreugarinko-jpg/flutter-mobile-wallet-recovery-kit/blob/main/output/pdf/solana-mobile-grant-pitch.pdf

## Applicant

Andrejs Ugarinko; independent developer based in Latvia; applying as an individual without a legal entity. Contact: andre.ugarinko@gmail.com; Telegram @UgaLabs; GitHub https://github.com/andreugarinko-jpg. No LinkedIn profile or token launch is claimed.

## Project

Flutter Mobile Wallet Recovery Kit

Proposed category: developer tooling / mobile infrastructure, subject to the categories actually offered by the application form.

## Short description

An MIT-licensed Android test harness and sample Flutter app that help Solana Mobile builders reproduce wallet handoff interruptions, user cancellation, app process death, and uncertain transaction results, with recovery references and repeatable evidence for CI and device testing.

## Problem and ecosystem benefit

Connecting to a wallet is only the start of a reliable mobile integration. A Flutter app must recover its own state when Android backgrounds or recreates it, a user closes a wallet prompt, or an RPC response is lost. A timeout does not prove that a transfer failed. Developers need executable examples showing how to preserve uncertainty and reconcile the original operation instead of automatically starting another payment.

Official MWA libraries, mock wallets, sample apps, and Android tests already exist. This proposal funds a consuming-application test layer for Flutter that reuses those components: lifecycle orchestration, persisted public operation identifiers, scenario oracles, deliberately faulty and repaired references, and portable diagnostic reports. It does not propose another wallet, a new MWA protocol implementation, or a full blockchain simulator.

## Proposed deliverables

One version-pinned Flutter MWA integration; a pure Dart state/recovery model; sixteen documented executable scenarios; an Android sample app with connect/sign-message and payment-recovery references; emulator and CI workflows; JSON/HTML/JUnit reports; real-wallet devnet evidence; a Seed Vault Wallet interoperability check on a compatible physical device; independent integration review, remediation, documentation, and handover.

Every result identifies SDK/wallet/device versions, execution mode, prerequisites, expected behavior, observed evidence, and limitations. A blocked or simulated result is not reported as a successful real-device or live-network result.

## Why Solana Mobile

The target is native Android wallet handoff through MWA, Flutter/Android lifecycle behavior, and compatibility with wallets used by Seeker owners. The sample dApp delegates signing to the wallet and never requests owner secrets. For a Seeker device check, the wallet may use Seed Vault; the dApp's MWA response alone does not attest to hardware key custody.

The kit would lower the work needed for a Flutter developer to reproduce failures before a dApp Store release. A new developer should be able to run the documented suite, understand which results were simulated, and obtain an actionable recovery report without operating a backend or buying a service subscription.

## Existing-tool overlap and demand

Public sources show an official mock MWA wallet, a native fake dApp with instrumentation tests, and existing community Flutter adapters and example tests. The audit identifies this overlap explicitly. The proposed addition is application lifecycle/recovery evidence and external-app reuse, not a claim that testing is absent.

No pilot or ecosystem endorsement is secured. M1 includes a maintainer/technical coverage review request and developer feedback recruitment. Adoption is a validation target, not a promised grant outcome. If equivalent coverage is already available, M1 should agree an upstream contribution/integration scope rather than fund a duplicate implementation.

## Technical approach and limits

The harness uses existing SDKs and official mock-wallet tooling. Controlled fixtures exercise state decisions; Android instrumentation exercises lifecycle boundaries; separately labelled devnet checks exercise real wallet interaction and transaction reconciliation. It never uses public infrastructure for stress testing.

For a sign-only wallet flow, the app can persist the returned transaction signature before submitting through its selected RPC. A sign-and-send flow can lose its response before returning a signature; in that case the reference must report that the outcome needs attention rather than invent a transaction identifier or automatically issue another payment. Blockhash expiry alone does not prove that a previously submitted payment failed.

The proposal includes no production custody, custom on-chain program, cryptographic primitive development, backend hosting, paid runtime service, or hardware purchase. It is a versioned integration tool, not a guarantee of transaction success or security under all failures.

## Milestones and request

**Requested grant: USD 30,000.** This is the applicant's scoped request, not a published program cap or a promised award.

- M1, weeks 1–2, $4,500: resolve and pin toolchain/SDKs; confirm upstream overlap and acceptance requirements; document all sixteen scenarios; execute the baseline Android wallet flow; confirm a physical-device testing route.
- M2, weeks 3–5, $9,000: deliver the state model, Flutter harness, first eight scenarios, diagnostic reports, and a faulty/repaired application example.
- M3, weeks 6–8, $9,000: deliver all sixteen scenarios, two reference flows, emulator/CI evidence, and separately recorded real-wallet devnet evidence.
- M4, weeks 9–10, $7,500: independent integration review and remediation; compatible-device Seed Vault Wallet interoperability evidence; independent setup check; tagged release, documentation, and handover.

Acceptance details and the hours-based budget are in docs/MILESTONES_AND_BUDGET.md. The start and review dates are agreed with the grant team. Inaccessible device or network prerequisites are reported as blockers and require an agreed resolution; they are not replaced with fictional passing results.

## Use of funds

Engineering, integration, testing, documentation, and handover: 440 hours × $60 = $26,400. Independent integration review and device acceptance assistance: allowance of 60 hours × $60 = $3,600. Total: $30,000. These rates/hours are planning assumptions; the external reviewer and quote are not yet secured. No hardware, personal computer, token purchase, indefinite support, or backend hosting is budgeted.

## Team and ability to execute

I am a solo developer building with AI assistance, with availability of up to 70 hours per week across my work. I can independently deliver a small app with AI assistance. This project schedules approximately 44 engineering hours per calendar week on average, with additional review/coordination time. I do not claim a staffed team or prior Solana Mobile deployment.

Relevant public delivery evidence is my separate New L1 Integration Doctor project: https://github.com/andreugarinko-jpg/new-l1-integration-doctor. It demonstrates a reproducible TypeScript recovery prototype, development-asset-only transaction execution, reports, and passing Windows/Ubuntu CI. It is explicitly not evidence of an already-working Flutter/MWA implementation.

## Current status and dependencies

This proposal and its public-source audit are prepared; the Flutter product is not implemented. The currently inspected community package metadata requires a newer SDK than the installed Flutter cache metadata reports. Dependency resolution and a compatible SDK setup are explicit M1 gates. A Seeker/Saga test device or external tester and the independent reviewer have not yet been confirmed.

## Other funding and capacity

A separate USD 50,000 BNB Chain application for New L1 Integration Doctor is pending; no awarded grant funding has been reported. The proposed deliverables and costs here are Solana Mobile specific. Existing public work is credited and is not billed again as new deliverables. If both applications are funded, starts and delivery capacity must be agreed transparently; this application does not promise simultaneous full-time delivery of both projects.

## Completion

The grant funds the defined versioned release, review/remediation, acceptance window, and handover. Ongoing hosting, compatibility updates, support retainers, or work beyond final acceptance require a separate scope and budget. The repository and original licensed materials remain available as public goods.
