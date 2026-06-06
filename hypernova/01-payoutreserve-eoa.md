# High: PayoutReserve is a Single EOA Holding $880K

**Protocol:** Hypernova (Arbitrum)
**Severity:** High
**Date:** June 2026

---

## Summary

Hypernova's PayoutReserve (`0x43c5f0...ada07`) is an externally owned account (EOA) holding ~$880,000 USDC. While core contracts (TradingAccounts proxy and Vault) are protected by a Safe 3-of-3 multisig, the payout reserve remains controlled by a single private key.

---

## Root Cause

The protocol split critical operations between two security models:
- **Good:** TradingAccounts proxy upgrades and Vault `ownerWithdraw()` require Safe 3-of-3 multisig
- **Risk:** PayoutReserve is a single EOA that funds all trader payouts

The PayoutReserve holds the majority of protocol funds ($880K vs $24.7K in the Vault).

---

## Attack Scenario

1. Attacker compromises the private key of `0x43c5f0...ada07`
2. Transfers $880K USDC to attacker address
3. All pending payouts fail
4. Protocol becomes insolvent for payout obligations

---

## Impact

- **$880K at risk** from single key compromise
- **All trader payouts fail** — protocol reputation destroyed
- **Inconsistent security model** — core contracts are well-protected, but the most heavily-funded address is not

---

## Recommended Fix

- Move PayoutReserve funds to a Safe multisig or on-chain contract with equivalent security
- Add timelock to Safe for additional security
- Clarify the role of Slot 1 admin EOA (`0x29d474...3361`)

---

## Key Takeaway

Security is only as strong as the weakest link. A protocol that protects its proxy upgrades with a 3-of-3 multisig but holds $880K in a single EOA has a critical gap in its trust model.
