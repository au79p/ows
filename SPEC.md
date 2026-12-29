# Au79 Open Wholesaler Specification

**Version:** 0.2.0 Draft
**Status:** Draft

This document is normative. The accompanying `openapi.yaml` describes the same HTTP contract. When this document and the OpenAPI file disagree, this document is authoritative for business semantics and the OpenAPI file is authoritative for wire syntax.

## 1. Scope

This specification defines a small contract between Au79 and an external wholesaler service. The service can provide:

- supported instruments, units, currencies, and features;
- read-only token validation and scope inspection;
- executable price snapshots;
- live prices through Server-Sent Events (SSE);
- customer balances;
- customer account statements and turnover;
- synchronous or asynchronous order execution;
- order status lookup;
- optional order-status webhooks.

Provider-specific protocols such as WebSocket, Pusher, Soketi, or custom headers are outside this specification. An adapter may translate them to this contract.

## 2. Conventions

All endpoints use HTTPS and JSON unless stated otherwise. API paths are versioned with `/v1`.

All timestamps are RFC 3339 strings with an explicit UTC offset. Money, weight, quantity, and price values are exact JSON integers. Clients and providers MUST NOT use floating-point JSON numbers for these values.

The credential identifies the customer account. Requests MUST NOT send `customer_id` or another customer identity in the body to select an account.

### 2.1 Quantity and money

A quantity is an object:

```json
{
  "value": 125000,
  "unit": "mg"
}
```

Money is an object:

```json
{
  "value": 983000000,
  "currency": "KTM"
}
```

`value` is a signed 64-bit JSON integer. `unit` MUST be one of the enumerated weight units `ng`, `ug`, `mg`, `gr`, and `mithqal`. One nanogram (`ng`) is 0.000000001 gram; one microgram (`ug`) is 0.000001 gram, or 1,000 nanograms; one milligram (`mg`) is 0.001 gram, or 1,000,000 nanograms; `gr` is one gram; and one `mithqal` is 4.6083 grams. Fineness is specified by the instrument, independently of the weight unit. The same unit enum applies to quantities, instrument `quantity_units`, and capability `units`.

`currency` is a string so providers can add supported currencies without changing the money object shape. Standard currencies include `IRR`, `IRT`, and `KTM`. Every unit and currency a provider uses MUST be declared by `GET /v1/capabilities`. A client MUST reject an unsupported value clearly; it MUST NOT silently reinterpret it.

`IRT` is the Iranian toman currency code; one `IRT` equals ten Iranian rials (`IRR`). `KTM` means one thousand tomans: one `KTM` equals 1,000 `IRT`, or 10,000 `IRR`. `KTM` is an Au79 domain currency unit, not an ISO 4217 currency code.

### 2.2 Signed trade values

Trade direction is encoded in signed values. For a customer's account:

- a quantity that increases the account is positive;
- a quantity that decreases the account is negative;
- money paid by the account is negative;
- money received by the account is positive.

For a gold trade, receiving gold therefore produces a positive gold delta and a negative money delta. Giving gold produces a negative gold delta and a positive money delta. Orders use `weight` and `amount` with opposite nonzero signs; `side` is not an order field. Price bases and statement entries continue to use their existing `quantity` and `total` fields.

Balances are absolute account values, not transaction deltas. The signed convention applies to order requests and execution values.

| Market operation             | Customer account effect         |  `quantity` sign |      `total` sign | Common market term |
| ---------------------------- | ------------------------------- | ---------------: | ----------------: | ------------------ |
| Receive gold from wholesaler | Gold increases; money decreases | Positive (`+mg`) | Negative (`-KTM`) | Buy / ask          |
| Give gold to wholesaler      | Gold decreases; money increases | Negative (`-mg`) | Positive (`+KTM`) | Sell / bid         |

## 3. Authentication

`GET /v1/capabilities` MUST be public and MUST NOT require a token. Every other endpoint, including the SSE handshake, uses:

```http
Authorization: Bearer <access-token>
```

Tokens MUST be sent over HTTPS, MUST NOT appear in URLs, and MUST NOT be written to logs. A provider MUST scope a token to the customer account and MUST reject requests for another account.

Providers MUST support three separate token scopes for the same customer account:

| Token   | Privacy                                       | Authorized endpoints                                                            |
| ------- | --------------------------------------------- | ------------------------------------------------------------------------------- |
| Price   | Shareable; contains no private account access | `GET /v1/prices`, `GET /v1/prices/stream`                                       |
| Account | Private, read-only                            | `GET /v1/balances`, `GET /v1/statements`                                        |
| Order   | Private, highly sensitive                     | `POST /v1/orders`, `GET /v1/orders/{order_id}`, `GET /v1/orders/by-client-id/{client_order_id}`, `PUT /v1/webhooks/order-status` |

A token MUST NOT authorize endpoints belonging to another scope. In particular, a price token MUST NOT expose private account data, and an account token MUST NOT place orders. A token presented outside its permitted endpoints MUST receive `403 forbidden`. Invalid or missing credentials MUST receive `401 unauthorized`. Price tokens are shareable credentials, not unauthenticated requests; account and order tokens MUST remain private. A client MUST NOT configure an order token until an account token has been configured for the same connection. Price-only clients need neither private token. Token issuance and rotation are outside this specification; tokens MAY be opaque and no particular token format is required.

### 3.1 Token inspection

#### `GET /v1/token`

Providers MUST implement this read-only endpoint. All three token scopes authorize inspection of the presented token itself, in addition to their endpoints listed above. A successful response is:

```json
{
  "scope": "order"
}
```

`scope` MUST be exactly `price`, `account`, or `order`. The response MUST NOT contain credentials, token contents, customer identity, or account data. Missing, invalid, or expired credentials MUST receive `401 unauthorized`. A valid token MUST NOT receive `403` merely because it has a different scope from the one the client intended to configure; the client compares the returned scope with its expected scope.

Inspection validates the OWS credential and reports its scope. It MUST NOT create or submit an order, open an upstream trading session, or otherwise change account state. A successful inspection does not establish that prices or account data are currently usable. Adapters MAY validate their own credentials locally without contacting the upstream provider.

Before saving an order token, a client MUST validate it through this endpoint and require `scope: "order"`. A client MUST NOT submit a trial order to validate a token. Clients MAY also inspect price and account tokens to provide a clear scope mismatch message, but MUST still use the corresponding price or balance endpoint when checking service availability.

## 4. Capabilities

### `GET /v1/capabilities`

Returns the provider contract and supported business values. The response MUST include:

- `api_version`;
- `instruments`;
- `units`;
- `currencies`;
- `features`;
- `sse_support`;
- `webhook_support`.

An instrument has a stable `instrument_id`, display name, fineness (`purity`, an integer from 1 through 1000), quantity units, and price currency. For gold, `purity` is parts per thousand (for example, 705 means 70.5% fineness). `features` declares `orders`, `balances`, `statements`, `sse`, and `order_status_webhook`.

`features.sse` and `sse_support` MUST both be `true`. SSE is mandatory, not an optional capability.

## 5. Prices

### `GET /v1/prices`

Returns a complete price snapshot. Each price entry MUST include:

```text
instrument_id
quantity
unit_price
quote_id
issued_at
expires_at
status
```

`quantity` is the signed quote basis. Its sign identifies the gold balance direction for which the quote is valid; its absolute value and unit identify the price basis. `unit_price` is the positive money value for one absolute quantity unit. `quote_id` identifies a price observation for display and diagnostics; it is not an order input. `expires_at` is the validity deadline of this price observation.

`quote_id` is deprecated. Providers continue returning it under the current price response contract for existing consumers, but new integrations SHOULD NOT depend on it. It MUST NOT be sent when placing an order. The optional error detail `current_quote_id` is deprecated for the same reason.

`status` is one of `open`, `expired`, or `closed`. An `expired` quote MUST return `unit_price: null`. A `closed` quote MAY return a valid positive `unit_price` as an indicative (non-tradable) price when one is available, or `unit_price: null` when no numeric price exists; sentinel numbers such as `0` or `-1` MUST NOT be used for any `status`. Because trading is halted for a `closed` quote, its `expires_at` carries no active trading deadline; clients MUST NOT reclassify an explicit `closed` status as `expired` merely because `expires_at` is in the past or equal to `issued_at`.

The snapshot MUST include `as_of` and MUST be self-contained. A snapshot MUST contain at most one entry per `(instrument_id, signed quantity direction)` pair; clients MUST reject duplicate or conflicting entries for the same instrument and direction as invalid (`unavailable`). A client MUST replace its local price book when it explicitly retrieves a new complete snapshot.

### 5.1 SSE stream

Every provider MUST expose:

```http
GET /v1/prices/stream
Accept: text/event-stream
```

The stream MUST:

- send `id` on every price event;
- send an `event` name and JSON `data`;
- include `occurred_at` and a monotonic `sequence` in event data;
- send heartbeat comments or heartbeat events;
- accept `Last-Event-ID` for reconnect;
- document whether replay is supported;
- send `price.updated` and `price.expired` events at minimum.

When a stream connection is established, the provider MUST send the current event for every supported quote direction whose state is known (including `open`, `closed`, or `expired` states) before waiting for later changes. These initial events are the stream's complete current state; a client MUST NOT make an immediate `GET /v1/prices` request solely to initialize the stream.

After reconnect, the initial events MUST provide the complete current state again. A client MAY request `GET /v1/prices` for explicit recovery, but MUST ignore an event whose sequence is not newer than the last applied sequence for that instrument and signed quote direction.

SSE carries price updates only. Order execution is governed by the signed weight and money terms accepted by the provider.

### 5.2 Two-sided quote symmetry and effective market state

A fair two-way market depends on continuous two-sided quoting around a coherent spread: willingness to sell near the price at which the counterparty buys, and willingness to buy near the price at which it sells. A one-sided executable price (willing to buy without selling, or sell without buying) cannot be relied upon as a fair market price and MUST NOT be exposed or traded against.

Accordingly, both directions (`quantity.value > 0` ask and `quantity.value < 0` bid) of an instrument share one effective market state governed by the **worse side**, ordered from best to worst as `open` < `closed` < `unavailable` (where `expired`, missing, malformed, inverted/crossed `bid > ask`, or disconnected quotes are `unavailable`):

- **`open`**: Both directions for the instrument have `status: "open"`, valid positive `unit_price`, non-expired `expires_at`, and a non-inverted spread (`bid <= ask`).
- **`closed`**: Neither direction is `unavailable`, and at least one direction has `status: "closed"` (`(open, closed)`, `(closed, open)`, or `(closed, closed)`). Both sides MUST be treated as `closed` (trading halted while the connection remains live). Any numeric `unit_price` carried on a `closed` market is strictly indicative and MUST NOT be traded against; indicative two-sided prices may only be surfaced to viewers when both directions carry valid positive `unit_price` and `bid <= ask`.
- **`unavailable`**: Either direction is `expired` (explicitly or by `expires_at`), missing, malformed (e.g., `unit_price <= 0`), crossed (`bid > ask` when both sides carry numeric prices), or disconnected. Both sides MUST be treated as `unavailable`.

Providers SHOULD transition both directions of an instrument symmetrically when halting or invalidating trading rather than leaving one direction `open`. Even when a provider emits an asymmetric state (for example during sequential per-direction SSE updates or partial upstream halts), clients MUST enforce the worse-side effective state across both sides and MUST NOT display or trade against a one-sided `open` quote.

## 6. Balances

### `GET /v1/balances`

Returns the current balances for the authenticated customer account:

`GET /v1/balances?refresh=true` MUST obtain a fresh observation. It MUST NOT return a stale fallback when the upstream refresh fails. Ordinary balance reads may use a documented short cache.

```json
{
  "as_of": "2026-11-04T12:00:00Z",
  "balances": [
    {
      "kind": "gold",
      "instrument_id": "gold-705",
      "amount": { "value": 150000, "unit": "mg" },
      "credit_limit": { "value": 50000, "unit": "mg" },
      "available_amount": { "value": 200000, "unit": "mg" }
    },
    {
      "kind": "money",
      "amount": { "value": 250000000, "currency": "KTM" },
      "credit_limit": { "value": 100000000, "currency": "KTM" },
      "available_amount": { "value": 350000000, "currency": "KTM" }
    }
  ]
}
```

`kind: gold` MUST include `instrument_id` and a quantity amount. `kind: money` MUST include a money amount. The array MAY contain more than one gold instrument or currency. The provider MUST return at least the account's supported gold balance and money balance needed for its order contract.

`credit_limit` is the maximum non-negative debt permitted for that balance. `available_amount` is the maximum additional amount that the account may currently decrease, after applying the credit limit, holds, pending orders, and provider rules. Both fields are optional and MUST be non-negative when present. A provider MAY omit either field when it cannot calculate it reliably.

## 7. Statements

### `GET /v1/statements`

Returns account statement entries and transaction history for the authenticated customer account:

```http
GET /v1/statements?page=1&per_page=20&type=buy_sell
Authorization: Bearer <account-token>
```

Parameters:

- `page`: optional integer, default `1`.
- `per_page`: optional integer, default `20`, maximum `100`.
- `type`: optional provider-specific transaction filter (e.g. `buy_sell`, `deposit`, `withdraw`).

Response:

```json
{
  "as_of": "2026-11-22T00:00:00Z",
  "entries": [
    {
      "id": "14352",
      "document_number": "224914",
      "occurred_at": "2026-11-09T10:28:00Z",
      "kind": "trade",
      "instrument_id": "gold-750",
      "product": "نقد فردا",
      "quantity": { "value": 1010, "unit": "mg" },
      "unit_price": { "value": 108940000, "currency": "IRT" },
      "total": { "value": -25401000, "currency": "IRT" },
      "status": "completed",
      "raw_status": "APPROVED",
      "description": "خرید طلا"
    }
  ],
  "pagination": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 20,
    "total": 1
  }
}
```

Each entry represents an account turnover or trade record. The signed quantity and money values follow Section 2.2 conventions: incoming gold is positive, paid money is negative; outgoing gold is negative, received money is positive.

## 8. Orders

### `POST /v1/orders`

Required headers:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: <stable-key>
```

The body MUST include `instrument_id`, `weight`, and `amount`. `weight` uses the quantity object and the instrument's purity. `amount` uses the money object. Both values MUST be nonzero and MUST have opposite signs: positive weight and negative money means buying gold; negative weight and positive money means selling gold. Same-sign values and zero MUST be rejected before submission. Both terms are part of the customer's authorization. There is no `side`, `price`, or `quote_id` field in an order request.

`description` is optional and MUST be limited to 1000 characters.

Before a binding execution, the provider MUST validate the requested terms. An order's requested terms are immutable. OWS does not support editing an order, counterproposals, or an additional confirmation step. If the requested terms cannot be accepted, the provider MUST return `rejected` with a clear human-readable reason in `message`. A new trading decision requires a new order and a new idempotency key; providers MUST NOT silently change or resubmit the customer's request.

If an upstream order can execute only after additional customer confirmation, an adapter MUST NOT send that confirmation and MUST report the order as `rejected`, explaining why the trade did not execute. This mapping is valid only when the unconfirmed order cannot execute without that additional authorization. A proven successful execution always takes precedence and MUST be accounted for as described below.

`Idempotency-Key` identifies one logical order attempt. An immediate retry of an unacknowledged request with the same intent MUST reuse the same key, and an order with a new intent MUST use a new key. Reusing a key with a different body MUST return `409 idempotency_conflict`.

The intent MUST be recorded before an upstream financial request. Unknown and non-final intents MUST NOT expire. Terminal receipts MUST remain available for at least 30 days; clients MUST NOT resubmit an old key after the documented retention window. A timeout MUST NOT cause the provider to create a replacement order.

For live-priced orders, clients MUST NOT automatically replay `POST /v1/orders` in the background after an ambiguous failure or a missing-receipt (`404`) lookup: gold prices move rapidly and a delayed automatic resubmission can execute against a stale quote or duplicate a replacement order already placed by the user. Background recovery MUST use read-only `GET` lookups only. When `GET` recovery finds no receipt (`404`) after a brief discovery window, clients SHOULD stop background polling, keep the order unresolved (`unknown`), and require explicit verification with the provider before closing or reconciling.

The provider MAY complete the order synchronously or return an asynchronous status. The status in the response is authoritative for that response.

### 8.1 Order status

The supported statuses are:

```text
accepted
pending
processing
completed
partially_filled
rejected
cancelled
expired
unknown
```

`unknown` means that the provider cannot currently prove whether the order was accepted or completed. A client MUST query the order with read-only `GET` lookups before resolving the discrepancy and MUST NOT replay `POST /v1/orders` automatically in the background.

`rejected` means the request was not executed. The response MUST include `message` explaining the rejection. A rejected request MUST NOT be retried as a new financial submission under the same idempotency key. A transport timeout alone is not evidence of rejection.

### 8.2 Execution and post-order balance

For a terminal successful order (`completed` or `partially_filled`), the response MUST include:

```text
execution.weight
execution.amount
```

`execution` contains the exact signed weight and money that the provider actually moved. These values MAY differ from the requested values because of rounding, partial execution, or provider rules. Once an execution is proven, clients MUST record and account for its actual values even when they differ unexpectedly from the authorized request. Such discrepancies MUST be retained for review; they MUST NOT cause a completed execution to be reclassified as rejected or left unaccounted.

`balance_after`, when supplied by the provider, is the customer's balance after that execution, not a balance observed at an unrelated later time. It MUST use the same balance schema as `GET /v1/balances`. A provider unable to prove this snapshot MUST omit it. A consuming application may separately return its own internally accounted balance snapshot, clearly identified as its internal ledger rather than an upstream observation.

For non-final or unsuccessful statuses, `execution` and `balance_after` MAY be omitted. A provider MUST include `execution` once a successful execution is final.

### `GET /v1/orders/{order_id}`

Returns the current status of an order owned by the authenticated customer. It is the mandatory recovery and reconciliation mechanism for timeouts, missing callbacks, and `unknown` responses.

The response MUST include `order_id`, `client_order_id`, `status`, `created_at`, and `updated_at`. `client_order_id` is the original `Idempotency-Key` when no separate client identifier exists.

### `GET /v1/orders/by-client-id/{client_order_id}`

Returns the same order contract, scoped to the authenticated account, using the original idempotency key. This endpoint is mandatory recovery when the creation response and its provider order ID were lost. A missing receipt (`404`) is not evidence that an ambiguous upstream financial request did not execute; clients MUST NOT automatically replay `POST /v1/orders` in the background on `404` for live-priced orders.

## 9. Order-status webhook

The webhook is a separate outbound contract inside this specification. It is optional because `GET /v1/orders/{order_id}` is sufficient for recovery.

### `PUT /v1/webhooks/order-status`

When `webhook_support` is true, this endpoint creates or replaces the single order-status subscription:

```json
{
  "url": "https://au79.example/webhooks/wholesaler/orders",
  "secret": "a-secret-created-by-au79"
}
```

The provider MUST store the secret securely and MUST NOT return it in later responses.

### Callback request

The provider POSTs this payload to the configured URL:

```json
{
  "event_id": "evt_123",
  "event_type": "order.status_changed",
  "occurred_at": "2026-11-04T12:00:01Z",
  "order": {}
}
```

The callback MUST use HTTPS and include:

```http
X-Au79-Webhook-Timestamp: 1730721601
X-Au79-Webhook-Signature: sha256=<hex-hmac>
```

The signature is HMAC-SHA256 over the exact raw request body prefixed with the timestamp and a dot:

```text
<timestamp>.<raw-body>
```

The receiver MUST reject signatures outside its allowed clock-skew window and MUST deduplicate by `event_id`. The receiver MUST tolerate duplicate and out-of-order deliveries.

The provider MUST retry non-2xx responses with increasing delays and MUST stop according to its documented retry limit. A successful 2xx response acknowledges receipt; it does not change the order status contract.

## 10. Errors

Error responses use this envelope:

```json
{
  "code": "quote_mismatch",
  "message": "The submitted quote is no longer executable.",
  "retryable": false,
  "retry_after": null,
  "request_id": "req_123",
  "details": {
    "current_quote": {
      "instrument_id": "gold-705",
      "quantity": { "value": 1, "unit": "mg" },
      "unit_price": { "value": 791000000, "currency": "KTM" },
      "quote_id": "q_gold_in_20261104_120005",
      "issued_at": "2026-11-04T12:00:05Z",
      "expires_at": "2026-11-04T12:00:15Z",
      "status": "open"
    }
  }
}
```

For `quote_mismatch`, `details.current_quote` SHOULD contain the newest executable quote when trading on the instrument satisfies §5.2 (both sides `open` with a non-inverted spread), and MAY be omitted otherwise. `details.current_quote_id` MAY also be included. Clients MUST NOT display or treat `details.current_quote` alone as a tradable market price unless the client also holds a valid opposing-direction quote for the same instrument satisfying §5.2; without a complete valid pair, clients MUST fetch a new snapshot or rely on the SSE stream before displaying or trading, and MUST still follow normal expiry and order validation rules.

Minimum status and code mapping:

| HTTP | Code                      | Meaning                                                          |
| ---- | ------------------------- | ---------------------------------------------------------------- |
| 400  | `invalid_request`         | Malformed or incomplete request                                  |
| 401  | `unauthorized`            | Missing or invalid token                                         |
| 403  | `forbidden`               | Token lacks permission or account is disabled                    |
| 404  | `not_found`               | Resource does not belong to this account                         |
| 501  | `not_implemented`         | Endpoint or requested capability is not implemented              |
| 409  | `quote_mismatch`          | Quote is stale or differs from the executable quote              |
| 409  | `idempotency_conflict`    | Same idempotency key used with a different request               |
| 422  | `insufficient_balance`    | Account balance or credit is insufficient for this order         |
| 422  | `business_rule`           | Account, instrument, or limit rule rejected the request          |
| 429  | `rate_limited`            | Rate limit exceeded                                              |
| 503  | `temporarily_unavailable` | Provider cannot safely process the request now                   |

`501 not_implemented` is for an endpoint or operation that the provider does not implement. Clients SHOULD use `GET /v1/capabilities` before calling optional features. A provider MUST NOT use `501` to report an invalid request, an unsupported account state, or a temporarily unavailable service.

`retryable` and `retry_after` MUST reflect provider behavior. Clients MUST NOT retry non-retryable errors or create a new order merely because a request timed out.
