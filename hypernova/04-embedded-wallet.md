# High: Embedded Wallet Key Management Risk

**Protocol:** Hypernova (Arbitrum)
**Severity:** High
**Date:** June 2026

---

## Summary

Hypernova uses embedded wallets that are auto-generated at signup. Private keys are managed by the platform. The documentation claims "self-custody architecture" but this is unverifiable — users don't control their own keys and there's no seed phrase export.

---

## Root Cause

- Wallet generated during email-based auth flow
- Private key managed by platform infrastructure
- No seed phrase export mentioned
- No key rotation mechanism documented
- No multi-device access architecture published

---

## Attack Scenarios

### Platform Key Compromise
1. Attacker compromises platform key management infrastructure
2. Gains access to all user embedded wallets
3. Drains all user funds

### Insider Threat
1. Malicious platform employee accesses key material
2. Transfers user funds

### Email Compromise
1. Attacker compromises user's email
2. Gains access to embedded wallet via email auth
3. Transfers user funds

---

## Impact

- **All user funds at risk** if platform key management is compromised
- **No user recourse** — users can't export keys or move to self-custody
- **Single point of failure** — platform infrastructure is the trust boundary

---

## Recommended Fix

1. Implement verifiable key sharding (e.g., MPC wallets via Fireblocks, Lit Protocol)
2. Allow users to export/backup keys
3. Publish key management architecture for audit
4. Add multi-device access with proper key synchronization
5. Consider account abstraction (ERC-4337) for user-controlled wallets

---

## Key Takeaway

"Self-custody" claims must be verifiable. If the platform manages private keys and there's no export mechanism, it's custodial regardless of marketing language.
