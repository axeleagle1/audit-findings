# High: Missing Owner Verification in fetchSlab

**Protocol:** Percolator (Solana)
**Severity:** High
**Filed:** [percolator-sdk#209](https://github.com/dcccrypto/percolator-sdk/issues/209)

---

## Summary

The `fetchSlab` function retrieves Solana account data from an RPC without verifying that the account's owner matches the expected percolator program. This creates a trust gap where a compromised or malicious RPC node can feed spoofed data into downstream systems.

---

## Root Cause

The function fetches raw bytes and passes them to downstream parsers without confirming the data actually comes from the legitimate program:

```typescript
// VULNERABLE: No owner check
const data = await connection.getAccountData(slabAddress);
// Directly passed to parsers without verification
parseSlab(data);
```

The project already had owner validation in a different code path — the LaserStream cache uses `getOwnerVerified` which properly checks the owner. But the direct `fetchSlab` path used by liquidation, ADL, and monitoring tools lacked this check.

---

## Attack Scenario

1. Attacker compromises or operates a malicious RPC node
2. RPC returns crafted account data that mimics valid slab state
3. Keeper bot processes spoofed data and makes false liquidation decisions
4. Real liquidations are missed, compute units are wasted on doomed transactions
5. Protocol insolvency risk increases

---

## Impact

- **False liquidations** — Users get liquidated based on spoofed price data
- **Missed liquidations** — Real undercollateralized positions aren't closed
- **Keeper bot manipulation** — Wasted compute and incorrect state transitions
- **Protocol insolvency** — Accumulation of bad debt from missed liquidations

---

## Recommended Fix

Add owner validation before processing fetched data:

```typescript
async function fetchSlab(address: PublicKey, expectedOwner?: PublicKey): Promise<Buffer> {
    const account = await connection.getAccountInfo(address);
    if (!account) throw new Error("Account not found");

    const owner = expectedOwner ?? KNOWN_PERCOLATOR_PROGRAMS;
    if (!owner.includes(account.owner)) {
        throw new Error(`Unexpected owner: ${account.owner}`);
    }

    return account.data;
}
```

---

## Key Takeaway

RPC nodes are trusted infrastructure, not trusted data sources. Every data path that feeds into critical decision-making (liquidations, pricing, state transitions) must validate account ownership before processing.
