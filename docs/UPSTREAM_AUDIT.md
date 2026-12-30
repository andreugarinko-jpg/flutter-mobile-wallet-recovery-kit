# Public-Source Coverage Audit

Reviewed on 2026-12-30. Conclusion: an application lifecycle/recovery harness is a plausible contribution, but it requires M1 coverage and demand validation. Existing tooling is substantial.

## Reviewed sources

- Official Mobile Wallet Adapter repository at `6dd6f876ca97b6a7b0c56f064c0c3b85ced9c3fd`.
- Official Mock MWA Wallet repository at `d444aff0c72dadd0f5c442ea2bc3559b62916e01`.
- Community `openbudgetfun/solana_kit` at `d888d7bdc51a250030a5ea224ddd24223e3bf599`, scoped to MWA package metadata and selected example/test paths.
- Official Solana Mobile grant criteria, development setup, MWA documentation, and Seed Vault Wallet material.

The repository trees were not truncated. This is a scoped public documentation/test inventory, not an exhaustive audit of every SDK test or internal Solana Mobile tool. Cryptographic implementation analysis is outside the proposal and this audit.

## Observed overlap

| Existing material | Observed coverage | Proposed relationship |
| --- | --- | --- |
| Official Mock MWA Wallet | Authorization, sign-in, transaction/message operations and emulator-oriented wallet UI | Reuse for controlled development tests; do not build a replacement mock wallet |
| Official native fake dApp instrumentation | Authorization, capabilities, message/transaction and combined flows; some send checks use simulated wallet submission | Credit existing positive integration coverage; add consuming Flutter lifecycle/recovery scenarios |
| Community Flutter example controller tests | Unsupported-platform handling and a combined authorization/capabilities/sign/send/deauthorize flow | Reuse baseline patterns; do not call the project a first Flutter MWA integration |
| Community Flutter widget tests | Platform fallback and Android-oriented UI rendering | Complement with declared process-interruption and operation-recovery evidence |
| Community package tests | RPC/request wrapper and wallet/protocol validation test files already exist | Confirm exact overlap during M1 rather than repackage SDK unit tests |

No standalone reusable Flutter application process-death/payment-reconciliation harness was identified in the selected paths. This limited finding does not prove one is absent elsewhere. Maintainer feedback, external developer demand, and pilot participation are not confirmed.

## Why the narrowed proposal

A general connect/sign/simulate sandbox overlaps heavily with existing SDK examples and wallets. The narrower proposal tests the consuming application's decisions, supplies deliberately faulty and repaired references, and records the limits of fixtures versus device/live execution. Lost sign-and-send responses may leave the app without an identifier; the tool must expose that limit rather than claim automatic recovery in every case.

M1 should seek a coverage review from the relevant maintainers before expansion. If equivalent work is already available or planned, agree an upstream contribution/integration scope. No maintainer response, issue submission, partnership, or endorsement has been represented as already obtained.
