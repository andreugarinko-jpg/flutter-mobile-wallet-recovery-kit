# Technical Scope

## Proposed components

The pure Dart component defines reference app states, operation records, bounded reconciliation, scenario definitions, and report schemas. The Flutter component integrates one selected community MWA adapter and exposes application lifecycle controls to the test harness. An Android sample app hosts connect/sign-message and transaction-recovery reference flows. Existing official mock-wallet tooling is reused under its own license.

The proposed application boundary observes authorization, signing, submission, persistence, lifecycle transitions, and recovery. It cannot certify arbitrary apps without integrating that boundary. It does not replace the MWA implementation, RPC SDK, wallet, or chain.

## Transaction uncertainty

For sign-only transactions submitted by the dApp, record the returned transaction signature and public operation metadata before submission. After an interrupted response or process restart, reconcile the original identifier. Never assume that a missing receipt or expired blockhash alone establishes that the payment failed.

When sign-and-send returns no signature because the handoff is interrupted, the dApp may not have enough information to reconcile a specific operation. The reference reports an unresolved state and requests user attention. It never invents an identifier, automatically asks the wallet to sign a replacement payment, or claims exactly-once economic execution.

The journal contains public identifiers and test metadata only. Authorization material must not be put into diagnostic reports or that public journal. Wallet authorization persistence, if supported, follows the selected SDK's documented secure lifecycle; otherwise the app requires a fresh authorization. No seed/private-key handling is added to the dApp.

## Execution modes

| Mode | Establishes | Does not establish |
| --- | --- | --- |
| Pure Dart fixture | Reference state decisions for the recorded input sequence | Actual wallet/device/network behavior |
| Android emulator with mock wallet | App lifecycle and wallet-protocol interaction in that setup | Seeker hardware behavior or live chain finality |
| Real wallet + devnet | The recorded wallet interaction and development-network observations | Universal wallet compatibility or an independent consensus proof |
| Compatible physical device + Seed Vault Wallet | Functional interoperability on the recorded device/wallet versions | Attestation or audit of hardware key custody |

All network transfers use development assets. The owner approves signing in the wallet app. The kit does not automate human biometric approval, stress public infrastructure, or claim that a fixture event occurred on the live chain.

## Confirmed constraints

Public package metadata inspected on 2026-12-30 lists `solana_kit_mobile_wallet_adapter` 0.9.0 with Dart `^3.13.0` and Flutter `>=3.47.0`. The local Flutter cache metadata lists Flutter 3.44.7 / Dart 3.12.2. These versions do not satisfy that declared requirement. A compatible SDK and dependency resolution must be demonstrated in M1; no package resolution or Android build is claimed now.

Alternative community packages exist, including `solana_mobile_client`. Their current resolution and suitability have not been executed for this project. Selection follows source review and execution, with versions recorded; no unverified SDK API is part of the promised public interface.

No backend, production signing service, token issuance, custom on-chain program, or hardware purchase is included. SKR gating is not added as an artificial restriction on an open-source developer tool. Any future token-specific test needs a separate requirement and verified network/mint metadata.
