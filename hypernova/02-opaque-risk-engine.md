# Critical: Opaque Off-Chain Risk Engine

**Protocol:** Hypernova (Arbitrum)
**Severity:** Critical
**Date:** June 2026

---

## Summary

Hypernova's risk evaluation — the pass/breach decisions that determine whether traders receive payouts — happens entirely off-chain in a backend risk engine. These decisions are written on-chain by a privileged operator with no independent verification.

---

## Root Cause

Critical state transitions are determined backend-side:
- Profit target (10%) — evaluated off-chain
- Daily loss limit (3-5%) — evaluated off-chain
- Max drawdown (6-8%) — evaluated off-chain
- Assessment pass/fail — determined off-chain

The on-chain TradingAccounts contract trusts backend writes as authoritative. There is no independent oracle, circuit breaker, or on-chain verification of risk limits.

---

## Attack Scenarios

### H1: Backend Manipulation → Fake Payouts
1. Backend writes inflated equity for a controlled account
2. Account "passes" evaluation with fake profits
3. Account requests payout of 80% of fake profits
4. Vault releases USDC based on manipulated state

### H2: Backend Error → False Breaches
1. Backend incorrectly calculates equity or drawdown
2. Account is marked as breached
3. Trader loses access to legitimate profits

### H3: Insider Threat
1. Malicious backend operator creates account
2. Writes equity that shows 10% profit
3. Extracts payout from Vault

---

## Impact

- **Arbitrary fund extraction** via backend manipulation
- **False breaches** deny traders legitimate profits
- **No transparency** — traders cannot verify risk calculations
- **Single point of failure** — backend compromise affects all accounts

---

## On-Chain Evidence

- Vault has no public payout functions — only `ownerWithdraw()` via Safe
- TradingAccounts proxy has Slot 1 admin EOA (purpose unclear, likely backend operator)
- No independent oracle for equity verification
- 12 unknown Vault selectors (all revert) — may include payout functions with state requirements

---

## Recommended Fix

1. Implement on-chain risk limit checks in Vault before payout
2. Add independent oracle for equity verification
3. Implement circuit breakers for anomalous equity changes
4. Publish risk engine logic for audit
5. Allow traders to verify their risk calculations on-chain

---

## Key Takeaway

When critical financial decisions (pass/breach, payout eligibility) happen off-chain, the on-chain contract is just a puppet. The real security boundary is the backend, and there's no way for users to verify it.
