# Medium: ERC-20/ERC-1155 Approvals Persist After Emergency Session Signer Revocation

**Protocol:** DepositWallet / Polymarket (Polygon EVM)
**Severity:** Medium
**Date:** 2026

---

## Summary

The DepositWallet's emergency recovery mechanism for compromised session signers revokes signing authority but does **not** revoke ERC-20 allowances or ERC-1155 operator approvals that were granted by the compromised session signer. An owner who completes the emergency recovery procedure may believe the compromise is fully contained, while previously granted approvals remain active on external token contracts.

---

## Root Cause

Session signers can execute arbitrary external calls through the `execute()` function, including:
- `token.approve(spender, amount)` — unlimited ERC-20 allowances
- `ERC1155.setApprovalForAll(operator, true)` — full operator approval

The only restriction is that session signers cannot call the wallet itself. But they can grant unlimited approvals to any external address.

The emergency revocation function `revokeSessionSignerEmergency()` only sets the signer's `validUntil` to 0:

```solidity
function revokeSessionSignerEmergency(address _sessionSigner) external onlyPaused onlyOwner {
    _setSessionSigner(_sessionSigner, 0); // Only revokes signing authority
    emit SessionSignerRevokedEmergency(_sessionSigner);
}
```

The wallet has **no record** of which approvals were granted by which session signer. The owner must separately call `revokeAllowance(token, spender)` for each token/spender pair.

---

## Exploit Path

1. Session signer signs a batch containing `USDC.approve(attacker, type(uint256).max)`
2. Factory's `proxy()` calls `execute()` on the wallet
3. Approval is stored on the USDC contract, not on the wallet
4. Owner detects compromise, pauses wallet
5. **Attacker front-runs recovery** — calls `token.transferFrom(wallet, attacker, allFunds)` before timelock expires
6. Owner completes emergency recovery after timelock
7. Session signer is revoked, but approval persists on USDC contract
8. Attacker retains `transferFrom` authority indefinitely

---

## Impact

- **Recovery procedure does not fully contain the compromise**
- **Owner may not realize additional cleanup is needed**
- **Timelock creates asymmetric window** — attacker can front-run recovery
- **Approvals persist indefinitely** after signer revocation

---

## Why Medium (Not High)

The session signer was intentionally granted arbitrary external-call authority, which includes the ability to transfer funds directly via `token.transfer()`. The approval persistence does not create a new capability — it creates a **persistent form** of an existing capability. The session signer could already drain the wallet directly.

The impact is limited to the **recovery semantics gap**: the owner believes the compromise is contained when it is not.

---

## Recommended Fix

**Option 1:** Emit approval events for off-chain tracking — when a session signer grants an approval, record it so owners know what to clean up.

**Option 2:** Document the recovery gap explicitly — update documentation to state that `revokeSessionSignerEmergency` only revokes signing authority and approval cleanup requires separate calls.

**Option 3:** Add batch approval revocation function:
```solidity
function revokeApprovalsBatch(
    address[] calldata _tokens,
    address[] calldata _spenders
) external onlyPaused onlyOwner {
    for (uint256 i; i < _tokens.length;) {
        _tokens[i].safeApprove(_spenders[i], 0);
        unchecked { ++i; }
    }
}
```

---

## Key Takeaway

Recovery procedures must clean up all artifacts of compromise, not just the primary attack vector. If a compromised signer can grant persistent approvals, the recovery must revoke those approvals too.
