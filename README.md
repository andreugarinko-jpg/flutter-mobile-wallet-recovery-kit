# Flutter Mobile Wallet Recovery Kit

Proposed open-source Android test harness for Flutter apps integrating Solana Mobile Wallet Adapter (MWA). It focuses on what the consuming app does after wallet handoff, user cancellation, process interruption, and an uncertain transaction outcome.

**Status: grant proposal and public-source coverage audit. No Flutter implementation, Solana transaction execution, device compatibility, adoption, or independent review is claimed by this repository.**

The Solana Mobile Builder Grants application was submitted on 2026-12-30 and the official form acknowledged receipt. See the [submission record](docs/SUBMISSION.md). No grant award or funding decision is claimed.

The proposed request is **USD 30,000**, delivered over **10 calendar weeks** from an agreed start. Original work will use the MIT license. The proposal targets Solana Mobile Builder Grants and complements existing SDKs and official test wallets.

**Need validation:** public reports support the problem category, but external demand for this separate Flutter harness is not established. The [need assessment](docs/NEED_ASSESSMENT.md) recommends a current-version reproduction, intended-user feedback, and an overlap check before a full implementation commitment. The scenario count and budget remain proposal assumptions.

## The concrete problem

A wallet request may be interrupted while an Android app is backgrounded or recreated. After restart, a missing response does not establish that a payment failed. An app that automatically starts a new payment can create a second economic action.

The toolkit would supply executable application references, controlled lifecycle tests, a versioned scenario catalogue, and reports that distinguish fixture results, emulator execution, real wallet interaction, and live devnet confirmation. It does not claim exactly-once payments under arbitrary failures.

## Proposed outputs

- Pure Dart recovery state model and Flutter-facing harness using one existing community MWA integration, selected and version-pinned during M1.
- Sixteen requirement-linked scenarios, with explicit prerequisites, execution modes, oracles, and unsupported/blocked outcomes.
- An Android sample app with two reference flows: connect/sign-message and payment-status recovery.
- Emulator/CI workflows, JSON/HTML/JUnit evidence, real-wallet devnet checks, and a documented Seed Vault Wallet interoperability check on a compatible physical device.
- Independent integration review, remediation, release documentation, and a defined handover.

Transactions use development assets only. The dApp never requests a user's seed or private key. Existing official mock wallets are reused rather than replaced. A mock or emulator is not evidence of hardware Seed Vault behavior.

## Evidence of delivery ability

The applicant's separate [New L1 Integration Doctor prototype](https://github.com/andreugarinko-jpg/new-l1-integration-doctor) has executed viem/ethers recovery references, live development-network operations, and successful Windows/Ubuntu CI. That evidence is from BNB Chain and TypeScript. It is not proof that the proposed Flutter/Solana implementation already works.

## Review materials

- [Six-page grant pitch (PDF)](output/pdf/solana-mobile-grant-pitch.pdf)
- [Grant application](GRANT_APPLICATION.md)
- [Milestones, acceptance, and budget](docs/MILESTONES_AND_BUDGET.md)
- [Technical scope and limits](docs/TECHNICAL_SCOPE.md)
- [Sixteen proposed scenarios](docs/SCENARIO_CATALOGUE.md)
- [Public-source coverage audit](docs/UPSTREAM_AUDIT.md)
- [Need assessment and validation gate](docs/NEED_ASSESSMENT.md)
- [Sources and verification status](docs/SOURCES.md)

## Contact

Andrejs Ugarinko, independent developer, Latvia.

- Email: [andre.ugarinko@gmail.com](mailto:andre.ugarinko@gmail.com)
- Telegram: [@UgaLabs](https://t.me/UgaLabs)
- GitHub: [andreugarinko-jpg](https://github.com/andreugarinko-jpg)

No legal entity, additional team member, pilot partnership, funding award, or official Solana affiliation is represented. Dependency licenses remain unchanged.
