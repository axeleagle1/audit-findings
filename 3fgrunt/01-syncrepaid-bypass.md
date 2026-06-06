# Low-Medium: syncRepaidStatus() Bypasses mintToRepaidDelay

**Protocol:** 3F Grunt (EVM)
**Severity:** Low-Medium
**Date:** 2026

---

## Summary

The `mintToRepaidDelay` fix for CS-GRUNT-038 prevents `setRepaid()` from being called immediately after minting unbacked YT tokens. However, `syncRepaidStatus()` sets `repaid=true` when the `repaymentDeadline` passes without enforcing this delay. A compromised consumer can bypass the delay protection and extract yield from unbacked YT tokens.

---

## Root Cause

The `mintToRepaidDelay` was added to prevent the following attack:
1. Mint YT tokens for 0 USDC (unbacked)
2. Immediately call `setRepaid()` to mark as repaid
3. Redeem YT tokens for yield

The delay forces a waiting period between minting and repaid status. However, `syncRepaidStatus()` is a separate code path that sets `repaid=true` based on the `repaymentDeadline` — and it does not check `mintToRepaidDelay`.

---

## Exploit Path

1. Compromised consumer calls `authorizeMinting(attacker, 0, X)` — mints X YT tokens for 0 USDC
2. Attacker waits for `repaymentDeadline` to pass
3. `syncRepaidStatus()` sets `repaid=true` (bypasses `mintToRepaidDelay`)
4. Attacker redeems YT tokens and extracts ~90% of yield
5. Principal is not at risk — only yield is stolen

---

## Impact

- **Attacker extracts ~90% of yield for 0 investment**
- **Principal is not at risk**
- **Requires compromised consumer role** + deadline wait

---

## Proof of Concept

Foundry test: `forge test --match-contract UnbackedYTMintExploitTest -vvv` — all 3 tests pass.

---

## Recommended Fix

Enforce `mintToRepaidDelay` in `_syncWithdrawalStatus()` when `lastMintTimestamp > 0`:

```solidity
function _syncWithdrawalStatus(Withdrawal storage w) internal {
    if (w.lastMintTimestamp > 0 && block.timestamp < w.lastMintTimestamp + mintToRepaidDelay) {
        return; // Still in delay period
    }
    if (block.timestamp >= w.repaymentDeadline) {
        w.repaid = true;
    }
}
```

---

## Key Takeaway

When adding a security fix (like `mintToRepaidDelay`), audit all code paths that achieve the same outcome. A delay on `setRepaid()` is meaningless if `syncRepaidStatus()` achieves the same result without the delay.
