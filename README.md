# Audit Findings

A collection of smart contract vulnerabilities and security assessments I've discovered across live DeFi protocols.

Each finding includes the root cause, exploit path, impact analysis, and recommended fix.

---

## Findings Index

### Polymarket NegRisk (Polygon EVM) — 2026 (Cantina Bounty)

| # | Severity | Title | File |
|---|----------|-------|------|
| 1 | **Critical** | [Non-Deterministic Sibling Resolution](./polymarket/01-nondeterministic-resolution.md) | `NegRiskOperator.reportPayouts` + `resolveQuestion` |

### Percolator Protocol (Solana) — 2025

| # | Severity | Title | File |
|---|----------|-------|------|
| 2 | **Critical** | [Missing Admin Check in UpdateAssetLifecycle](./percolator/01-missing-admin-check.md) | `UpdateAssetLifecycle` instruction |
| 3 | **High** | [Missing Owner Verification in fetchSlab](./percolator/02-missing-owner-verification.md) | `fetchSlab` RPC call |
| 4 | **Medium** | [Duplicated getClientIp Missing Fallback](./percolator/03-duplicated-getclientip.md) | `devnet-mirror-mint/route.ts` |

### Hypernova Protocol (Arbitrum) — 2026

| # | Severity | Title | File |
|---|----------|-------|------|
| 5 | **High** | [PayoutReserve EOA Risk](./hypernova/01-payoutreserve-eoa.md) | $880K in single EOA |
| 6 | **Critical** | [Opaque Off-Chain Risk Engine](./hypernova/02-opaque-risk-engine.md) | Backend-controlled pass/breach |
| 7 | **High** | [No Public Audit or Bug Bounty](./hypernova/03-no-audit-bounty.md) | Process-level gap |
| 8 | **High** | [Embedded Wallet Key Management](./hypernova/04-embedded-wallet.md) | Platform-managed private keys |

### DepositWallet / Polymarket (Polygon EVM) — 2026

| # | Severity | Title | File |
|---|----------|-------|------|
| 9 | **Medium** | [Approval Persistence After Emergency Revocation](./depositwallet/01-approval-persistence.md) | ERC-20/ERC-1155 approvals survive recovery |

### 3F Grunt (EVM) — 2026

| # | Severity | Title | File |
|---|----------|-------|------|
| 10 | **Low-Medium** | [syncRepaidStatus() Bypasses mintToRepaidDelay](./3fgrunt/01-syncrepaid-bypass.md) | Unbacked YT yield theft |

### CollectorRoll (Solana) — 2026

| # | Severity | Title | File |
|---|----------|-------|------|
| 11 | **Critical** | [Inventory Drain via Memecoin Reward Loop](./collectorroll/01-inventory-drain.md) | Memecoin contract drained common packs from shared inventory |

### BulkTrade SDK (EVM) — 2026

| # | Severity | Title | File |
|---|----------|-------|------|
| 12 | **Medium** | [Fixed-Point UB on Negative f64](./bulktrade/01-fixed-point-ub.md) | Sell orders fail via UB |
| 13 | **Medium** | [Python SDK Crash Bugs](./bulktrade/02-python-crashes.md) | Multiple hard crashes on basic operations |
| 14 | **Low** | [NaN Propagation from Null Prices](./bulktrade/03-nan-propagation.md) | Some(NaN) breaks comparisons |
| 15 | **Low** | [Error Blast on Single Failure](./bulktrade/04-error-blast.md) | Concurrent order duplication |

---

## Methodology

1. **Scope Mapping** — Understand protocol architecture, entry points, and trust boundaries
2. **Access Control Review** — Verify every privileged instruction validates the signer
3. **Data Flow Analysis** — Trace user-supplied data through the program
4. **Economic Modeling** — Identify attack vectors where state manipulation extracts value
5. **Edge Case Testing** — Boundary conditions, uninitialized accounts, re-entrancy
6. **Adversarial Review** — Maximum skepticism. Reject findings requiring timing assumptions, server faults, or externally-uninducible behavior
7. **First-Principles Validation** — Verify architectural claims against client code

---

## Tools

- Manual code review (primary)
- Foundry fuzzing and testing (EVM)
- Anchor/Solana program analysis
- Slither static analysis (EVM)
- On-chain forensics (Etherscan, Arbiscan, Solana Explorer)
- Bytecode analysis (function selector extraction, opcode profiling)

---

## Contact

Open to private audit engagements and full-time security researcher roles.

- GitHub: [@axeleagle1](https://github.com/axeleagle1)
