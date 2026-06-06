# Medium: Fixed-Point UB on Negative f64 (Rust SDK)

**Protocol:** BulkTrade SDK
**Severity:** Medium (Correctness Bug)
**Date:** 2026

---

## Summary

The `fixed_point::serialize` function contains undefined behavior (UB) when converting negative `f64` values to `u64`. This causes all sell-side orders through the Rust SDK's binary serialization path to be serialized with zero size, which the server rejects.

---

## Root Cause

In Rust, `as u64` on a negative `f64` is undefined behavior. The Rust reference states:

> Casting from a float to an integer while the float value is not in range of the target integer type is undefined behavior.

The `serialize` function performs this cast without a sign guard:

```rust
fn serialize(value: f64) -> u64 {
    (value * SCALE_FACTOR) as u64 // UB when value < 0
}
```

On x86-64 with `opt-level = 3`, the value saturates to 0. The server rejects the zero-size order.

---

## Impact

- **All sell-side orders through binary serialization fail** for Rust SDK users
- **UB is UB regardless of downstream validation** — the Rust compiler is permitted to optimize under the assumption that UB does not occur
- **Future compiler versions may produce different behavior** — the current saturation to 0 is not guaranteed

---

## Exploit Path

1. User places buy order via Rust SDK (positive size, no UB) — succeeds
2. User places sell order as hedge (negative size → UB → zero-size) — fails
3. User is now unhedged
4. If market moves against the unhedged position, user suffers losses

---

## Recommended Fix

Add a sign guard before the cast:

```rust
fn serialize(value: f64) -> u64 {
    assert!(value >= 0.0, "fixed_point::serialize called with negative value");
    (value * SCALE_FACTOR) as u64
}
```

Or handle negative values explicitly for sell orders.

---

## Adversarial Review Note

An independent adversarial review rejected this as a security vulnerability because:
- It is not externally exploitable (attacker cannot cause the target to place a sell order)
- The financial loss is self-inflicted (user must ignore the server rejection error)
- The UB is a correctness bug, not a security bug

However, the finding stands as a **correctness defect** that breaks sell-side execution for all Rust SDK users.

---

## Key Takeaway

UB is UB regardless of whether downstream systems catch the result. A trading SDK that silently breaks sell-side execution is a serious correctness issue, even if no external attacker can exploit it.
