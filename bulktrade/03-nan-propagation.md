# Low: NaN Propagation from Null Mark Prices

**Protocol:** BulkTrade SDK
**Severity:** Low (Correctness Bug)
**Date:** 2026

---

## Summary

When the server sends `null` for `mark_price` during the initial connection snapshot, the SDK converts it to `Some(NaN)` instead of `None`. This silently breaks all downstream comparisons and risk checks.

---

## Root Cause

The price parsing logic converts `null` to `NaN`:

```rust
// Instead of:
None => None,  // Correct: no price available

// The code does:
None => Some(f64::NAN),  // Wrong: NaN is a "valid" price
```

---

## Impact

- **Silent data corruption** — NaN propagates through all arithmetic and comparisons
- **Risk checks bypassed** — any comparison with NaN returns false
- **Window is milliseconds** — between WebSocket connection and first price update

---

## Adversarial Review Note

An independent adversarial review rejected this as a security vulnerability because:
- The window is milliseconds (between connection and first price update)
- Most bots wait for initial market data before risk-checking
- The exploit requires the bot to risk-check during the connection window AND the market to crash during that window

However, the code is **objectively wrong**. `Some(NaN)` is never the correct return value for a price lookup.

---

## Recommended Fix

```rust
None => None,  // Return None when price is not available
```

---

## Key Takeaway

`NaN` is a poison value that silently corrupts all downstream logic. Any code path that can produce `NaN` and pass it to risk-critical functions is a bug, regardless of the exploitability window.
