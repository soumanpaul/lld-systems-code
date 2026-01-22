
# Goal: 
- Decouple `Payment behaviors` (OneTime, Subscription, Refund, Void, Reconcile, etc.) from `Gateway implementations` (Stripe, PayPal, Adyen, etc.). Both must evolve independently: add new payment flows or new gateways without explosion of classes.

# Key non-functional requirements:
- Idempotency & exactly-once semantics for charges
- Strong retry/backoff + circuit-breaker
- Webhook handling & signature verification
- Tokenization / PCI scope reduction (use token vaults)
- Support sync & async gateways (some return immediate result, others are async)
- Observability (metrics/tracing/logging)
- Extensible: add new gateway without changing payments logic
- Testable: mocks/stubs for gateways

# Pattern: 
- Bridge —> Payment (Abstraction) has an IGateway implementor.
