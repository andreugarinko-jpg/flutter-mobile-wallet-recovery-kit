# Proposed Scenario Catalogue

Status: requirements, not implemented tests. These are sixteen distinct app behaviors, not counts multiplied by wallets or platforms. M1 records the exact requirement, prerequisites, fault mechanism, oracle, execution mode, and cleanup for each.

| ID | Scenario | Required app outcome | Planned evidence |
| --- | --- | --- | --- |
| F01 | Wallet authorization approved | Connected account is surfaced from the approved result | Android + real-wallet baseline |
| F02 | User rejects authorization | App remains unauthorized and presents a recoverable outcome | Fixture + Android |
| F03 | Wallet chooser dismissed | Pending UI is cleared; no payment is started | Android |
| F04 | No compatible wallet installed | Explicit guidance; no indefinite loading or crash | Android emulator |
| F05 | Authorization response times out | Bounded pending state; app does not infer a payment outcome | Fixture + Android |
| F06 | Message signing rejected | No successful signature or transaction submission is reported | Fixture + Android |
| F07 | Repeated tap while request is pending | A second application action is not started implicitly | Fixture + Android |
| F08 | Background/foreground during wallet handoff | App reconciles one pending operation and renders its current state | Android lifecycle |
| F09 | Android activity recreated during handoff | Stale callbacks do not create an extra operation or false success | Android lifecycle |
| F10 | App process terminated before signing completes | Restored app does not automatically request a replacement payment | Android process interruption |
| F11 | Node accepts a dApp-submitted transaction but acknowledgement is lost, followed by app restart | Original persisted signature is reconciled; no new payment is signed | Fixture + Android + bounded devnet reference |
| F12 | Stored authorization becomes invalid | Invalid state is discarded and fresh wallet approval is requested; token is absent from reports | Fixture + compatible-wallet path |
| F13 | Blockhash expires while transaction history is inconclusive | Expiry alone is not treated as proof of payment failure | Deterministic RPC fixture |
| F14 | Network/profile does not match the permitted development network | Transfer is blocked before submission and the mismatch is reported | Fixture + Android configuration check |
| F15 | Sign-and-send handoff is interrupted before a signature is returned | Outcome remains unresolved; no fabricated identifier or automatic second payment | Fixture + controlled wallet path |
| F16 | Approved devnet payment reaches the agreed commitment | Original signature and observed result are recorded; a fixture is not substituted | Real wallet + devnet |

The deliberately faulty reference restarts a payment after uncertainty; the repaired reference preserves uncertainty and reconciles the known original identifier when possible. A passing harness must reject the faulty behavior it claims to detect.

At least eight scenarios need executed Android evidence. All sixteen need executable checks in their declared modes, without marking blocked/unsupported checks as passes. Hardware-backed wallet interoperability is a separately labelled acceptance path; no fixture substitutes for the physical-device result.
