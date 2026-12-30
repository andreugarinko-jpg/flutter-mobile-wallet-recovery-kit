# Sources and Verification Status

Reviewed 2026-12-30. Sources support the proposal and recorded overlap; they do not prove this product is implemented or grant funding is awarded.

## Program and application

- Builder Grants criteria and individual-applicant eligibility: https://solanamobile.com/grants
- Program explanation and tooling interest: https://solanamobile.com/blog/solana-mobile-builder-grants-bring-your-best-seeker-and-skr-ideas
- Application linked by the official grant page: https://airtable.com/appw7jfRXG6Joia2b/pagGNMPX6qleBYHNp/form
- Public RFP catalogue linked by the official blog: https://airtable.com/appw7jfRXG6Joia2b/shrsfJpcHYJZat9Uk
- Terms linked by the live application form: https://legal.solanamobile.com/en/tos-homepage-web
- Privacy policy linked by the application form: https://legal.solanamobile.com/en/privacy-policy-homepage-web

The official site identifies mobile-first Android UX, Mobile Wallet Adapter/Seed Vault use, delivery ability, scope/milestones, budget, and public benefit as evaluation criteria. It permits individual applicants and tooling proposals. No universal grant amount or acceptance probability is verified. The $30,000 amount is this proposal's budget.

The form was subsequently opened in a live browser. It provides a Developer Tooling category, a $20001–$30,000 amount range, and a status for projects whose build is contingent on grant funding. It also states that clicking Submit accepts its linked Terms of Service, acknowledges its Privacy Policy, and agrees to application-related contact. Following the applicant's instruction to submit, the form was submitted and displayed its receipt acknowledgement; see [SUBMISSION.md](SUBMISSION.md). The linked RFP catalogue was opened separately and displayed that its private share link was no longer available. No current RFP endorsement or funding award is claimed.

## Need evidence

- Historical FlutterActivity transaction-result report, now closed: https://github.com/solana-mobile/mobile-wallet-adapter/issues/1202
- Web/React connection-state report with a recorded dependency fix: https://github.com/solana-mobile/mobile-wallet-adapter/issues/1086
- Repeated handoff instability report from a React Native client, closed as not planned: https://github.com/solana-mobile/mobile-wallet-adapter/issues/1578

These are reports with different platforms, dates, and statuses, not independent reproductions of a current Flutter defect. Their limits and the recommended demand-validation gate are recorded in [NEED_ASSESSMENT.md](NEED_ASSESSMENT.md).

## Technical references

- Development and official mock-wallet setup: https://docs.solanamobile.com/get-started/development-setup
- MWA overview: https://docs.solanamobile.com/get-started/mobile-wallet-adapter
- MWA protocol specification: https://solana-mobile.github.io/mobile-wallet-adapter/spec/spec.html
- Official adapter revision: https://github.com/solana-mobile/mobile-wallet-adapter/tree/6dd6f876ca97b6a7b0c56f064c0c3b85ced9c3fd
- Reviewed native instrumentation: https://github.com/solana-mobile/mobile-wallet-adapter/blob/6dd6f876ca97b6a7b0c56f064c0c3b85ced9c3fd/android/fakedapp/src/androidTest/java/com/solana/mobilewalletadapter/fakedapp/MainActivityTest.kt
- Mock wallet revision: https://github.com/solana-mobile/mock-mwa-wallet/tree/d444aff0c72dadd0f5c442ea2bc3559b62916e01
- Reviewed community Flutter package: https://github.com/openbudgetfun/solana_kit/tree/d888d7bdc51a250030a5ea224ddd24223e3bf599/packages/solana_kit_mobile_wallet_adapter
- Current package metadata API: https://pub.dev/api/packages/solana_kit_mobile_wallet_adapter
- Alternative community integration: https://pub.dev/packages/solana_mobile_client
- Seed Vault Wallet/device context: https://wallet-help.solanamobile.com/en/articles/11727979-understanding-and-using-seed-vault-features

The metadata API returned version 0.9.0, requiring Dart ^3.13.0 / Flutter >=3.47.0. Local cache metadata reported Flutter 3.44.7 / Dart 3.12.2. A version-command attempt did not complete and was stopped; dependency resolution/builds were not run for this project. Cache metadata is not an executed compatibility result.

## Prior delivery evidence

- Separate BNB prototype: https://github.com/andreugarinko-jpg/new-l1-integration-doctor
- Successful implementation CI: https://github.com/andreugarinko-jpg/new-l1-integration-doctor/actions/runs/52780208334
- Latest documentation CI: https://github.com/andreugarinko-jpg/new-l1-integration-doctor/actions/runs/52822593668

These records demonstrate work in TypeScript/BNB integration testing. They are not Flutter, Solana, Seeker, or hardware Seed Vault results.
