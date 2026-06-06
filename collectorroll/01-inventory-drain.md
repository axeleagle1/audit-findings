# Critical: Inventory Drain via Memecoin Reward Loop

**Protocol:** CollectorRoll (Solana) — Pokemon Gacha Platform backed by Collector Crypto
**Severity:** Critical (Design Flaw)
**Status:** Exploit occurred, platform patched
**Date:** June 2026

---

## Summary

CollectorRoll's memecoin reward loop drained common packs from the shared inventory pool, breaking normal pack openings for regular users. The memecoin smart contract's automated buy/reward engine competed with normal users for the same cards, depleting the most liquid inventory layer (commons) and forcing the platform offline.

---

## How the System Was Designed

1. Memecoin transaction fees fund pack buys
2. Pack buys feed rewards/lotteries
3. Buybacks stabilize price or provide exit liquidity

The flaw: reward-driven demand and user-driven demand shared the same inventory pool without isolation.

---

## Root Cause

The system didn't anticipate that the memecoin loop would scale to the point where it consumes the same inventory as normal users.

```
Memecoin fees → Pack buys → [SHARED INVENTORY] → Normal users
                              ↑
                    Depletion happens here
```

When memecoin activity gets intense, the automated buy/reward engine competes with normal users for the same cards. Commons are the most liquid and least protected layer in the system, so they get depleted first.

---

## What Happened

- Commons depleted first (most liquid, least protected)
- Normal pack openings failed (inventory empty)
- Funds "drifting" in escrow (stuck between systems)
- Platform went offline (battles disabled)
- Memecoin burned (supply = 0, mint authority = null)

---

## Evidence

- Dev announced: "Taking battles offline, noticed with the turbo money is 'drifting' basically in escrow but funds are safu I can see them, working on a fix"
- Battles were disabled
- Memecoin was burned (supply = 0, mint authority = null)
- Memecoin address: `9pan9bMn5HatX4EJdBwg9VgCa7Uz5HL8N1m5D3NdXejP`

---

## Current Status

- Battles: STILL OFFLINE
- Memecoin: BURNED (supply = 0)
- Underlying issue: NOT FIXED (inventory pools still shared)

---

## Recommended Fix

### Option 1: Separate Inventory Pools (Recommended)

```
Memecoin fees → Pack buys → [REWARD INVENTORY] → Rewards/lotteries
Normal users → Pack buys → [USER INVENTORY] → Normal openings
```

1. Split inventory into `rewardPool` and `userPool`
2. Memecoin loop only draws from `rewardPool`
3. Normal users only draw from `userPool`
4. Set minimum thresholds for each pool
5. Alert when either pool drops below threshold

### Option 2: Rate Limiting + Buffer Protection

1. Throttle memecoin loop: max X packs per hour from reward mechanism
2. Reserve buffer: keep Y% of commons reserved for normal users
3. Priority queuing: normal users get priority over reward-driven demand
4. Dynamic pricing: increase reward pack cost as inventory depletes

### Option 3: Circuit Breakers

```
if (inventory < threshold) {
    pause_reward_loop()
    alert_admin()
    wait_for_restock()
}
```

---

## Monitoring

Watch the memecoin address `9pan9bMn5HatX4EJdBwg9VgCa7Uz5HL8N1m5D3NdXejP`:
- If supply goes above 0, the loop is back
- Monitor `https://collectorroll.com/api/battles/status/enabled`
- Monitor `https://collectorroll.com/api/bonus/public-status`

---

## Key Takeaway

When an automated reward loop shares inventory with regular users, it will eventually drain the most liquid layer. The platform patched the symptom by killing the memecoin and disabling battles, but the underlying design flaw (shared pools) still exists. If the loop restarts without inventory isolation, the same drain will happen again.
