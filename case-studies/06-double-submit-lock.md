# Idempotent order submission with a Redis idempotency key

**Stack:** Rails, Redis, Aurora MySQL

**Role:** Owner — RCA, design, implementation, test design

## Problem

When a client clicked **Apply** twice on an order, or applied from two browser tabs, the order was processed twice in parallel. Each run created **billing records**, so one order produced duplicate billing.

## Root cause

- The endpoint was not idempotent: every request that arrived ran the full side-effecting flow
- The status check (`approved`) only blocked a second request *after* the first one committed. Two requests that read the status at nearly the same time both passed
- The transaction did not lock the order row, and the submit button stayed enabled after the first click

## Design: an idempotency key in front of the side effects

```
POST apply-order (one order)
  Idempotency key = "order-apply:#{order.id}"      (scope: one apply per order)

  1. SET key "processing" NX EX ttl
       OK   → this request owns the operation, continue
       nil  → a request with the same key is running or finished:
              return "already being processed" without touching the DB
  2. Run the flow inside one DB transaction
       (status change + billing records)
  3. On success: keep the key until it expires (later duplicates are no-ops).
     On failure: DEL key, so the user can retry
```

```ruby
IDEMPOTENCY_TTL = 20 # seconds, see below

def apply
  key = "order-apply:#{@order.id}"
  unless redis.set(key, "processing", nx: true, ex: IDEMPOTENCY_TTL)
    return redirect_to order_path(@order), alert: "This order is already being processed."
  end

  begin
    Order.transaction { ApplyOrderService.new(@order).call }
  rescue StandardError
    redis.del(key)   # failed attempts must stay retryable
    raise
  end

  redirect_to order_path(@order)
end
```

Why the key is derived from the order instead of a per-request token from the client:

- The business rule is "an order is applied once", so the order ID *is* the natural idempotency key
- Two tabs, a double click and a browser retry all map to the same key without any client-side changes
- A classic client-generated key (`Idempotency-Key` header or hidden form UUID) protects against retries of the *same* submission, but two tabs generate two different keys and would both pass

**Why a single `SET NX EX`.** Check-then-set as two commands (`GET`, then `SET`) leaves a gap where two requests both see "no key". Redis executes commands one at a time, so `SET NX` is an atomic test-and-set: exactly one caller gets `OK`. `EX` attaches the expiry in the same command. With a separate `EXPIRE`, a crash between `SET` and `EXPIRE` would leave a key that never expires and an order that can never be applied again.

**After the TTL.** Once the order is applied, its status no longer allows applying, so a late duplicate gets a 404 from the status filter. The key only has to cover the in-flight window, which is why a short TTL is enough.

**Layers of responsibility:**

- The idempotency key stops a second transaction from opening
- The MySQL transaction keeps the data consistent
- `data-disable-with` on the button is UX only, not the guarantee

## Choosing the TTL from production data

The TTL has two competing limits:

- **Too short:** the key expires while the first request is still running, and duplicates come back
- **Too long:** if a server dies mid-request, the order stays locked until the TTL runs out

So I took it from 12 months of production response times for that endpoint:

- Orders with 1000 jobs (the system-enforced maximum per order) peaked at **2.125–2.596 s** over the last 6 months, with no upward trend. The hard cap on jobs per order means processing time does not grow with data volume
- One outlier: **5.024 s** for only 500 jobs, which points to a temporary infrastructure slowdown (2–4× the normal time)

Agreed TTL = 5 s worst case × 2 (full 1000-job order) × 2 (safety margin) = **20 s**. The operation itself normally finishes in 2–3 s. In the worst case (a crashed server mid-request), one order cannot be re-applied for 20 s, and nothing else is affected.

## Results

- Test scenarios passed, including rapid double click, two tabs, and calling the endpoint again after completion
- Exactly one billing run per order under concurrent submits
