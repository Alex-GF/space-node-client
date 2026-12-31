# Changelog

## 0.5.0

- Authenticate `/pricings` like `/contracts` for SPACE 2.0. Upgrade before the server.
- Manual additions deliver creation and activation separately. Subscribe to activation for a single refresh.

## 0.4.0 - 2026-11-04

- Integrate the subscription-change API, contract event notifications and subscription token types.
- Read multiorganization token claims without interpreting the subject as a user ID.
- Deduplicate events and expose reconnection resynchronization.
- Verify ES256 tokens with SPACE's public JWKS and typed errors.
- Add pricing reads, novation previews, optimistic concurrency and opt-in idempotent retries.
- Expose detailed consumption refunds without removing the boolean API.
- Add group novations, direct usage increments and contract deletion; fix cache forwarding and socket lifecycle.
