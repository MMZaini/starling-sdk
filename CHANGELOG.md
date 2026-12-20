# Changelog

## 0.2.0

- Breaking change to spending space types. The supported values are now CONNECTED, U16 and EXPENSE. See [migration notes](docs/migration.md#upgrading-from-01x-to-020) for removed values.
- Add loan refunds, marketing referral rewards and business referral rewards to feed item sources.
- Keep Playwright types consistent when testing React 18 and update the preview build dependencies.

## 0.1.1

- Tighten OAuth cancellation, timer limits and token-expiry validation.
- Preserve scope alternatives in endpoint metadata.
- Automatically test, merge and publish compatible Starling spec updates.
- Verify publication source and resume incomplete GitHub release uploads.
- Add project background, repository layout and contribution guidance.

## 0.1.0

- TypeScript and Python clients for all 87 Starling Public API operations.
- Explicit OAuth code exchange and rotating refresh-token helpers, including mutual TLS.
- RSA-SHA512 request signing and V2 webhook verification.
- Feed iterators, binary uploads/downloads and accepted attachment-response handling.
- Separate React account cards, masked identifiers and exact money formatting.
- Pinned Fern generation, sandbox smoke checks and npm/PyPI release automation.
