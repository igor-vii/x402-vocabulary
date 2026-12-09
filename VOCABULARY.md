# x402 calls: terms, principles and failure modes

**Version 1.1** · nohumans.directory and probe402

A shared vocabulary for why x402 calls fail, ordered by the stage at which the call stopped, from the first unpaid call to delivery after payment. It is meant to be used by anyone who measures x402 calls, so that two usages of the same word mean the same thing.

## 1. Terms

### Agreed

| Term | Definition |
|---|---|
| **Quote** | The payment terms a route returns to an unpaid call: a 402 with a readable payment request. |
| **Blocked** | The caller was refused as a client: a rate limit (429), a refusal (403) or a challenge page. It says nothing about whether the service is up. |
| **Settled** | A transfer on chain from the buyer to the quoted payment address, at the signed amount. |
| **Usable answer** | An answer the buyer can use: a non-empty body that parses as the content type the route declares, for example JSON, CSV, plain text, or a media file (audio, image, video, PDF). It is not judged for correctness. |
| **Delivered** | Settled, and a usable answer came back. |
| **Buyer-side failure** | A failure caused by the buyer or its tooling, not by the seller. |

### Defined differently

Each definition is shown with its author.

| Term | nohumans.directory | probe402 |
|---|---|---|
| **The unit measured** | Listing: one endpoint URL as submitted or imported, in canonical form, query string included. | Route: a path on a host, called with a stated method. A URL that quotes on GET and on POST is two routes. |
| **Live** | Verified: three consecutive unpaid calls answered with a quote. Failing: five consecutive failures. Blocked answers and 400/422 count neither way. | Each reading is classed on its own. A summary is a count of readings over a stated period. |
| **Time limit for the unpaid call** | 5 seconds. | 10 seconds. |

## 2. Principles

What instruments hold to when they class a call and publish a result.

| No. | Principle |
|---|---|
| 1 | Quoting says nothing about delivery. |
| 2 | Blocked is not dead. |
| 3 | Delivered means usable, not correct. |
| 4 | Buyer-side failures are counted apart and never published as a seller's fault. |
| 5 | Where a payment was sent, the failure records whether it settled. |
| 6 | Unknown is not paid. A settlement that cannot be shown either way is recorded as unknown. |
| 7 | A correction is dated and added beside the original. Nothing published is overwritten. |

## 3. Failure modes

### Stage 1. Reading the price

| No. | Failure mode | Definition |
|---|---|---|
| 1.1 | **No answer** | The call got no reply in time: the name did not resolve, the connection failed, the TLS handshake failed, or no reply came within the instrument's stated time limit. |
| 1.2 | **Not payment-gated** | The route answers without asking for payment. |
| 1.3 | **Unreadable payment request** | A 402 whose payment terms cannot be read. |
| 1.4 | **Terms not buyable** | The terms can be read and the buyer cannot meet them: the scheme, network or asset is unsupported, or the route sells on a testnet. A route that offers only `upto` (pay up to a stated maximum, charged by use), to a buyer that pays only `exact`, is this failure, on the buyer's side (principle 4). |
| 1.5 | **Quote differs from the listing** | The quote differs from the catalogue's listing, in price or in payment address. |
| 1.6 | **Blocked** | The caller was blocked, as defined under Terms. This can happen at any stage. |
| 1.7 | **Identity asked before price** | The route answers an unpaid call with 401, asking for an identity (for example an OAuth bearer challenge with protected-resource metadata) before it gives any payment terms. A caller without that identity cannot read a quote. The service may be up; this is not a failure of it. |

### Stage 2. Building the request

| No. | Failure mode | Definition |
|---|---|---|
| 2.1 | **Undeclared input required** | The route rejects the request for an input its payment terms do not declare. |
| 2.2 | **Declared inputs not enough** | Every declared input was sent and the request was still rejected. |
| 2.3 | **Own placeholder rejected** | The route publishes a placeholder as its example (the word "example", a type name such as "string", or the input's own name) and rejects it. |
| 2.4 | **Own example rejected** | The route publishes a real example value and rejects it. |
| 2.5 | **Wrong path or method** | A 404 or 405 before payment. |

### Stage 3. Paying

| No. | Failure mode | Definition |
|---|---|---|
| 3.1 | **Payment asked again** | The route asks for payment again after receiving a signed payment. |
| 3.2 | **Asked for more than quoted** | The payment request on the paid attempt names a higher amount than the unpaid quote did. A careful buyer declines, so usually nothing settles. Both amounts are recorded, with when each was seen. If the higher amount was paid, principle 5 applies. For an `upto` offer the amounts compared are the maximums; a settled amount below the maximum is not this failure. |
| 3.3 | **Settlement cannot be shown** | The route answered as if paid and no matching transfer is found on chain. |

### Stage 4. Delivery

| No. | Failure mode | Definition |
|---|---|---|
| 4.1 | **Error after payment** | The payment settled and the route answered with an error, or did not answer. |
| 4.2 | **Accepted, no result** | After a settled payment the route accepts the call for later (usually 202, sometimes another 2xx) and no result can be fetched: either no job reference (job id, status URL or result location) is given, the one given can be followed only with a login or a second payment, or it yields no result within the time the route states. Where the route states no time, the default is 10 minutes. |
| 4.3 | **Unusable answer** | A success status with a body the buyer cannot use: empty, unreadable, or an error message under a success status. |
| 4.4 | **Wrong shape** | The answer does not match the output shape the route publishes. |
| 4.5 | **Stale** | The answer has the promised type and shape, but the date it carries (a timestamp, an as-of field or a stated delay) is older than the route promises. An answer that carries no date is undated, not stale. Where the route promises "live" or "real-time" without a number, the allowed age is agreed per kind of data, starting with market prices and weather. |

### Stage 5. After the call

| No. | Failure mode | Definition |
|---|---|---|
| 5.1 | **Refunded** | The payment settled, the call failed, and the seller sent the payment back. |
| 5.2 | **No settlement reference** | The payment settled and the reply carries no transaction reference to reconcile it. |

## Shared outcome states

The following states describe the outcome established by the available evidence:

| State | Definition |
|---|---|
| `PROVEN_SUCCESS` | Evidence establishes that the obligation in scope was fulfilled, including delivery of a usable result where delivery is part of that obligation. |
| `PROVEN_FAILURE` | Evidence establishes that the obligation in scope was not fulfilled within the declared observation and reconciliation boundary. |
| `UNRESOLVED` | Available evidence is insufficient, incomplete, or contradictory to establish fulfilment or non-fulfilment. |
| `DELIVERY_UNKNOWN` | Payment/settlement and/or execution is established, but delivery of the usable result to the intended recipient is not established. |

`DELIVERY_UNKNOWN` is a specific delivery-scoped unresolved outcome. It should be reported instead of the broader `UNRESOLVED` when the upstream event is established but recipient delivery remains unconfirmed.

### Evidence and classification rules

- Settlement is not, by itself, proof of execution or delivery.
- An error response, timeout, or missing result does not by itself prove non-fulfilment.
- `PROVEN_FAILURE` requires evidence of non-fulfilment within a declared observation/reconciliation boundary.
- An outcome that cannot be confirmed remains unresolved until reconciled.
- Unknown must not automatically authorize a retry or a second payment.

The obligation being assessed must be declared: payment, execution, delivery, or the complete transaction. Instruments may report separate states for separate obligations. For example: `payment=PROVEN_SUCCESS`, `delivery=DELIVERY_UNKNOWN`.
