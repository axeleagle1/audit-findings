# Critical: Non-Deterministic Sibling Resolution in NegRisk

**Protocol:** Polymarket (Polygon EVM)
**Severity:** Critical
**Submission:** Cantina Bounty Program
**Date:** 2026

---

## Summary

When multiple sibling questions satisfy `results[questionId] == true`, the protocol does not implement a deterministic mechanism to select which sibling becomes the final resolved outcome. The final market outcome is determined by which `resolveQuestion()` call executes first and reaches `_reportOutcome`, rather than by any explicit selection rule derived from oracle state.

---

## Root Cause

NegRisk enforces exclusivity at finalization time via `MarketAlreadyDetermined`, ensuring only one sibling can be finalized. However, the system does not define how a single outcome is selected when multiple siblings satisfy `results[Qx] == true`.

Both Q0 and Q1 satisfy the same preconditions for `resolveQuestion()` execution:
- `reportedAt[Qx] > 0`
- `results[Qx] == true`
- `marketData[marketId].determined() == false`

The protocol contains no logic that deterministically selects between these candidates.

---

## Code Analysis

### State ingestion (NegRiskOperator.sol:142-170)

```solidity
function reportPayouts(bytes32 _requestId, uint256[] calldata _payouts) external onlyOracle {
    bool result = payout0 == 1 ? true : false;
    results[questionId] = result;
    reportedAt[questionId] = block.timestamp;
}
```

- Stores outcomes per question independently
- No cross-question validation exists
- Multiple `results[*] == true` entries may exist simultaneously

### Resolution trigger (NegRiskOperator.sol:180-192)

```solidity
function resolveQuestion(bytes32 _questionId) external onlyNotFlagged(_questionId) {
    uint256 reportedAt_ = reportedAt[_questionId];
    if (reportedAt_ == 0) revert ResultNotAvailable();
    if (block.timestamp < reportedAt_ + DELAY_PERIOD) revert DelayPeriodNotOver();
    bool result = results[_questionId];
    nrAdapter.reportOutcome(_questionId, result);
}
```

- Any caller may trigger resolution
- No prioritization between sibling questions exists
- `DELAY_PERIOD = 0` — no waiting period

---

## Exploit Paths

### Path A — Q1 resolves first

```
resolveQuestion(Q1) → determined=false → allowed → marketData = determine(1)
resolveQuestion(Q0) → determined=true → REVERTS: MarketAlreadyDetermined

Final: result=1, Q0 unresolved, operator.results[Q0]=true (never cleared)
```

### Path B — Q0 resolves first

```
resolveQuestion(Q0) → determined=false → allowed → marketData = determine(0)
resolveQuestion(Q1) → determined=true → REVERTS: MarketAlreadyDetermined

Final: result=0, Q1 unresolved, operator.results[Q1]=true (never cleared)
```

For identical oracle state (`results[Q0]=true, results[Q1]=true`), the final outcome differs solely based on which `resolveQuestion()` call reaches `_reportOutcome` first.

---

## Impact

- **Outcome depends on execution ordering** of transactions, not oracle state
- **Excluded sibling becomes permanently unresolvable** after finalization
- **No permissionless mechanism** exists to reselect or reconcile outcome
- **Market manipulation** — MEV bots can front-run resolution to select favorable outcome

---

## Proposed Fix

Enforce exclusivity at ingestion time:

```solidity
function reportPayouts(bytes32 _requestId, uint256[] calldata _payouts) external onlyOracle {
    bool result = payout0 == 1 ? true : false;

    if (result == true) {
        bytes32 marketId = NegRiskIdLib.getMarketId(questionId);
        MarketData md = nrAdapter.getMarketData(marketId);
        for (uint256 i = 0; i < md.questionCount(); i++) {
            bytes32 siblingId = NegRiskIdLib.getQuestionId(marketId, uint8(i));
            if (siblingId != questionId && results[siblingId] == true) {
                revert ConflictingResult();
            }
        }
    }

    results[questionId] = result;
    reportedAt[questionId] = block.timestamp;
}
```

This prevents multiple true entries in `results`, ensures only one candidate exists at finalization time, and removes dependency on execution order for outcome selection.

---

## Key Takeaway

When a protocol enforces exclusivity at finalization but not at ingestion, the outcome becomes execution-order-dependent. This is a critical design gap — especially in prediction markets where correctness of resolution is the core value proposition.
