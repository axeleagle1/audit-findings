# Critical: Missing Admin Check in UpdateAssetLifecycle (Activate)

**Protocol:** Percolator (Solana)
**Severity:** Critical
**Status:** Confirmed exploited on mainnet
**Filed:** [percolator-cli#82](https://github.com/aeyakovenko/percolator-cli/issues/82)

---

## Summary

The `UpdateAssetLifecycle` instruction fails to verify that the transaction signer is the protocol admin when the action is set to Activate (`action=0`). This allows any caller to inject arbitrary pubkeys for four critical authority fields, which are then written directly to the asset's on-chain state.

---

## Root Cause

The Activate action path does not enforce `signer == WC.admin` before writing authority fields. The instruction blindly trusts whatever pubkeys the caller provides in the instruction data.

```rust
// VULNERABLE: No admin check for action=0
// The instruction writes these fields without verifying the signer
oracleAuthority,
insuranceAuthority,
insuranceOperator,
backingBucketAuthority
```

---

## Exploit Path

### Step 1: Hijack Authorities
Attacker invokes `UpdateAssetLifecycle` with `action=0`, injecting their own keys as all four authority types.

### Step 2: State Overwrite
The program writes the attacker's authorities to the asset's on-chain state with no validation.

### Step 3: Pass AuthMark Gate
Attacker uses `ConfigureAuthMark` for the compromised asset — this passes because the signer matches the now-controlled oracle authority.

### Step 4: Push Extreme Mark
Attacker calls `PushAuthMark` with an extreme mark value — same authority check passes.

### Step 5: Extract Profit
Attacker opens a LONG position, manipulates the mark price upward, and extracts profit from the insurance pool.

---

## Impact

- **Direct market manipulation** via oracle price control
- **Theft of funds** from the protocol's insurance mechanism
- **Any non-authenticated user** can seize control of disabled or new assets
- **Confirmed on mainnet:** Asset 3 of market `BhkMic5gHLjj5Uxkg6rBBXofUzeTZVwmV4uFzfhwtgQw` showed oracle authority divergence from admin-controlled assets 0–2

---

## Recommended Fix

Add explicit admin validation for the Activate action:

```rust
if action == Action::Activate {
    require!(
        signer.key() == config.admin,
        ErrorCode::Unauthorized
    );
    // ... write authority fields
}
```

Alternatively, default authority fields to `Pubkey::default()` and require a separate privileged instruction to configure them.

---

## Key Takeaway

Every instruction that modifies privileged state must verify the signer against the expected authority. A single missing check in one action variant can compromise the entire protocol's security model.
