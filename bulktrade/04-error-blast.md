# Low: Error Blast on Single Server Failure

**Protocol:** BulkTrade SDK
**Severity:** Low (Correctness Bug)
**Date:** 2026

---

## Summary

When a single server error occurs during concurrent order placement, the error handling logic marks **all** pending orders as failed, not just the one that actually failed. This causes the bot to retry all orders, creating duplicates.

---

## Root Cause

The error handler does not distinguish between which specific order failed:

```python
# On any server error:
for order in pending_orders:
    order.status = FAILED  # All orders marked as failed
```

If 10 concurrent orders are pending and one fails (e.g., insufficient margin), all 10 are marked as failed. The bot retries all 10. The 9 that originally succeeded are now duplicated. The bot has 19 orders instead of 10.

---

## Impact

- **Duplicate orders** — bot has 2x the intended position
- **Self-inflicted** — requires concurrent order placement and a server error
- **Partially self-healing** — next `accountSnapshot` or `orderUpdate` reveals duplicates

---

## Adversarial Review Note

An independent adversarial review rejected this as a security vulnerability because:
- No external attacker can cause a server error for the target bot
- The bot must use concurrent order placement
- The bot must not reconcile state after the error

---

## Recommended Fix

Map error responses to specific orders using request IDs. Only mark the failed order as failed; leave others pending until their responses arrive.

---

## Key Takeaway

Error handling in concurrent systems must be order-specific. Blast-error patterns that mark all pending operations as failed will cause retry storms and duplicate actions.
