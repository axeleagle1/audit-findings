# Medium: Python SDK Crash Bugs

**Protocol:** BulkTrade SDK
**Severity:** Medium (Reliability Bugs)
**Date:** 2026

---

## Summary

The Python SDK has multiple hard crashes on basic operations — key generation, order status checking, and error handling. These make the SDK non-functional for production use.

---

## Crash Inventory

### F-6a: `is_terminal()` Crash on ERROR Status

The `is_terminal()` method does not handle the `ERROR` status, causing an `AttributeError` when the server sends an error status in response to the user's own request.

### F-6b: `get_side()` References Non-Existent Attribute

The `get_side()` method references an attribute that doesn't exist on the order object, causing an `AttributeError` on every call.

### F-6c: `generate_account()` Tuple Destructuring

The `generate_account()` function returns a tuple but the destructuring pattern doesn't match the return shape, causing a `ValueError` on key generation.

### F-6d: `os` Not Imported at Module Level

The `os` module is used but not imported at the module level, causing a `NameError` when the code path is reached.

---

## Impact

- **Bot crashes during active trading** — resting orders become unmanaged
- **Unhedged exposure** — if the bot crashes mid-hedge, positions are unmanaged
- **Financial loss** — requires user to not notice the crash and have unmanaged positions

---

## Adversarial Review Note

An independent adversarial review rejected these as security vulnerabilities because:
- All crashes are triggered by the user's own code paths
- No external attacker can trigger or profit from the crashes
- Financial loss requires the user to not notice the crash

However, a trading SDK that crashes during error handling leaves the user's positions unmanaged. This is a **reliability defect with financial consequences**.

---

## Recommended Fix

1. Add `ERROR` to `is_terminal()` match arms
2. Fix `get_side()` to reference the correct attribute
3. Fix `generate_account()` return shape and destructuring
4. Add `import os` at module level
5. Add integration tests for all basic operations

---

## Key Takeaway

A trading SDK must be crash-proof. Any crash during active trading leaves positions unmanaged, which has direct financial consequences. Reliability bugs in trading infrastructure are functionally equivalent to security bugs.
