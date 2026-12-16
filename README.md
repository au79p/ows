# Au79 Open Wholesaler Specification

Version 0.2.0 Draft. The machine-readable contract uses OpenAPI 3.2.1.

Au79 Open Wholesaler Specification defines a small HTTP contract for a wholesaler service that provides executable gold prices, live price delivery, customer balances, and order execution. Order-status webhooks are optional.

## Files

- [SPEC.md](SPEC.md): normative protocol specification.
- [openapi.yaml](openapi.yaml): machine-readable HTTP contract.
- [examples](examples): minimal request, response, event, and error examples.

## Scope

Version 0.2 requires HTTPS JSON endpoints for capabilities, token inspection, price snapshots, balances, orders, order status, and recovery by client ID, plus Server-Sent Events (SSE) for live prices. Orders have immutable requested terms and cannot be edited or confirmed again; unsuccessful requests report a reason, and a new trading decision uses a new order. Order-status webhooks are optional. Capabilities are public; authenticated operations use separate shareable price, private read-only account, and sensitive order bearer tokens. Two-sided quote symmetry is a core market-integrity rule: both directions of an instrument are always evaluated jointly by their worse side (`open < closed < unavailable`), so one-sided open quotes are never treated as tradable.

`GET /v1/token` accepts any of the three token scopes and returns only its `scope`. Clients validate order tokens through this read-only endpoint after configuring an account token; validation must never place an order. See [token inspection](SPEC.md#31-token-inspection) and the [response example](examples/token-inspection.json).

WebSocket and provider-specific protocols are outside this specification. An adapter may translate them to this contract.

## License

Documentation and examples are licensed under [CC BY 4.0](LICENSE).
