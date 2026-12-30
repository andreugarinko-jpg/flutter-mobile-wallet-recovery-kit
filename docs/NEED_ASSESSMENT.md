# Need Assessment

Assessed 2026-12-30. Recommendation: validate the narrow application-recovery use case before treating the full USD 30,000 proposal as a validated product opportunity. The prepared application is a hypothesis and scoped delivery offer, not evidence that developers have requested this product.

## What is supported

Wallet handoff and application-state problems are documented in public sources. For example, [MWA issue #1202](https://github.com/solana-mobile/mobile-wallet-adapter/issues/1202) reports missing transaction results inside a FlutterActivity. It was filed in June 2025 and is now closed. This establishes a historical Flutter integration problem, not that the same failure remains reproducible with current dependencies.

[Issue #1086](https://github.com/solana-mobile/mobile-wallet-adapter/issues/1086) describes a web/React connection state becoming stuck after an error or cancellation and records a dependency fix. It supports the general relevance of state/retry handling, not demand for a new Flutter package.

[Issue #1578](https://github.com/solana-mobile/mobile-wallet-adapter/issues/1578) reports repeated signing handoff instability in 2026. The reporter's client is React Native; the report is closed as not planned. Its references to Flutter do not make it a Flutter dApp report. It is not independently reproduced by this project and does not establish a need for the proposed process-recovery harness.

Existing official mock wallets, native instrumentation, community adapters, and Flutter example tests cover part of the planned catalogue. See [the scoped upstream audit](UPSTREAM_AUDIT.md). The strongest possible addition is reusable evidence for the consuming application's interruption/recovery decisions, rather than another connect/sign demo.

## What remains unsupported

- No external Flutter developer or SDK maintainer has confirmed that they would integrate this harness.
- No current-version Flutter failure has been reproduced by this project.
- The frequency, engineering cost, or financial impact of these failures is not measured.
- No comparable-tool inventory proves this coverage is absent outside the selected source paths.
- No published current RFP specifically requesting this kit has been verified.

The official blog's linked RFP catalogue was opened in a live browser and returned a message that the private share link is no longer available. This does not mean Builder Grants are closed. It means this catalogue cannot substantiate the proposed kit as a currently requested deliverable.

GitHub keyword matches, repository stars, and package downloads are not treated as a market-size estimate or proof of demand.

## Grant fit and budget

[Solana Mobile's criteria](https://solanamobile.com/grants) permit tooling and individual applicants and emphasize mobile implementation, stack integration, technical ability, impact, realistic scope, and budget. A proposal-stage application is possible. Eligibility and a plausible technical problem are still weaker than a demonstrated useful integration.

The USD 30,000 budget was calculated from planned hours and a review allowance. It is not a validated value estimate, a program entitlement, or a quote requested by a user team. Sixteen scenarios are an initial acceptance catalogue; several are baseline checks already present in related tools. The count alone does not justify the budget.

## Validation gate

Before a full implementation commitment, obtain the following:

1. A reproducible current-version Flutter/MWA failure or a clearly specified missing recovery behavior, with Android, wallet, and SDK versions recorded.
2. One deliberately faulty reference that fails the declared oracle and one repaired reference that passes. Prior BNB evidence does not substitute for this Flutter/Solana result.
3. Specific feedback from two unaffiliated developers, or a relevant maintainer and an intended user, about what they would run and why existing tools are insufficient. This is a recommended validation target, not a published grant requirement or a statistically representative survey.
4. A coverage decision: build a reusable harness only if multiple apps need it; otherwise propose a focused upstream contribution or sample improvement.

Initial validation should focus on a small set of important behaviors: application restoration after wallet handoff, reconciliation after a lost response when the original signature is known, and an unresolved state when sign-and-send returns no identifier. Expand the catalogue only where the agreed requirements justify it.

## Decision

The problem category is real. The need for a separate, broadly reusable Flutter product is unconfirmed. Keep BNB as the existing priority and treat this proposal as a secondary validation opportunity. Do not represent a prepared deck, application form, or scenario list as adoption, maintainer demand, or proof of grant value. No outreach, pilot commitment, or Solana Mobile endorsement has been obtained.
