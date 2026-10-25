# FCMP++ and cross-chain privacy: future development plan

**Planning record — October 25, 2026.** This page describes the intended new direction for ForgeCoin's privacy network and a later cross-chain trading service. **None of the FCMP++ consensus changes, privacy bridge, institutional trading services or synthetic assets described here is live.**

## A. Native privacy-first mainnet — release requirement

ForgeCoin will investigate integrating **FCMP++ full-chain membership proofs** and compatible **CARROT** wallets/addresses **before authorizing the fresh mainnet**. This is a full consensus migration, not deletion of historical ring signatures.

The upstream FCMP++/CARROT **beta stressnet v3.0** underwent its test-network fork on **October 5, 2026**. That was not a Monero mainnet fork. The current ForgeCoin source has no complete FCMP++ implementation. The pinned-source audit and unported-state CI gate are in [draft PR #100](https://github.com/tgibbsz32/forgecoin/pull/100).

**Implementation scope and release blockers:**

- **Cryptography:** full C++/Rust FCMP++ verifier, generalized Bulletproof membership and spend proofs, curve-tree roots and double-spend/linkability checks; audit proof soundness and inflation resistance.
- **Persistent tree database:** build/update commitments on each block, deterministic root calculation, backfill, reorg rollback, pruning, restore and cross-platform synchronization.
- **CARROT:** wallet keys, scanning, address formats, historical output spending, view-only/recovery workflows, desktop/wallet RPC interoperability.
- **Mempool and fork:** transaction format dispatch, full pool revalidation at activation, oversized/invalid-proof resistance, correct fee/weight accounting, tested cryptographic optimizations.
- **Compatibility and governance:** preserve verification of historic CLSAG and other prior transactions, correct ForgeCoin fork versioning (currently not the same as Monero beta), no automatic old-network balance migration, explicit owner review and independent consensus audit.

FCMP++ can provide a substantially larger set of eligible historical outputs for spend proofs; it **does not** guarantee immunity from network surveillance, exchange records, metadata correlations or bridge information leakage. It must not be marketed as mathematically untouchable or absolutely untraceable.

## B. Proposed private cross-chain block trading (later, separately gated)

Develop an **auditable, privacy-preserving RFQ / block-trading venue** that can route real orders from confidentially held native FRG into compatible, fast-settling assets such as SOL and USDC. Order confidentiality and settlement integrity are separate: a Solana execution is generally observable unless additional reviewed privacy mechanisms apply.

1. **Native reserve custody / bridge:** monitor confirmed FRG deposits, maintain legally and financially accurate backing/withdrawal ledgers, prevent replay or double issuance, and support explicit redemption.
2. **Threshold-security vaults:** evaluate TSS/MPC for Solana/EVM assets with independent signers, well-defined quorum and recoverability. Threshold keys do not make a bridge automatically trustless.
3. **Private order transport:** investigate cryptographically authenticated blind relayers, confidential matching, verified batching and encrypted *protocol cover traffic*. No fabricated orders, wash trades or false volume.
4. **Execution and settlement:** test MEV-resistant submission, fair quotations, atomic execution of supported on-chain legs, slippage bounds, native chain finality and insolvency/reorg safeguards.
5. **Bridge revenue:** a transparently disclosed *proposed* basis-point fee if a real service launches. The rate is unapproved. The native optional mining pool's intended 1% fee and FRG operating treasury remain **separate** from bridge reserve collateral.

### Assets and token economics

The owner's independent **standard SPL 55M-token proposal** includes **4M sale**, **1M participation rewards**, **50M reserved for future applications**. A separate 1:1-redeemable `wFRG` would require verified equal native FRG backing. **Neither a sale allocation nor an incentive pool is automatically backed FRG.** Token issuance, 55M cap controls, conversion rights, staking/governance rights and the final ticker remain subject to an explicit final issuance design and review.

A new synthetic dollar-pegged asset would require a lawful issuance structure, verifiable reserves, clear redemption and independent security/economic review. **There is no launched stable asset or plan to circumvent AML/sanctions duties**.

## C. Distinct development gates

| Stage | Deliverable | Minimum completion evidence |
| --- | --- | --- |
| 1 — FCMP++ source integration | Native verifier, tree state, CARROT and versioned transaction rules | Compiles and rejects invalid proofs/double spends across supported systems |
| 2 — FCMP++ candidate network | Isolated multi-node consensus, wallet recovery, mining and full reorgs | Independent review, no inflation, all original genesis/emission blockers addressed |
| 3 — Private trading simulation | Reserve ledger, transaction integrity, confidential matching/relayer model | Strict conservation and measured privacy leakage; no real deposits or fake trades |
| 4 — Testnet bridge and venue | Test FRG ↔ test SPL/SOL/USDC, threshold vaults, private orders | Safe proofs, recoveries, fair execution, audited smart contracts and lawful operation |
| 5 — Explicit launch decisions | Separately approve FRG native and optional cross-chain products | Public security audits, compliance review, funded operations, owner authorization |

**Source specification:** [Full staged architecture in draft PR #101](https://github.com/tgibbsz32/forgecoin/pull/101) · [FCMP++ migration PR #100](https://github.com/tgibbsz32/forgecoin/pull/100) · [Current ForgeCoin network specifications](Network-Specifications).

**Status:** research and proposed engineering, not a production deployment, token sale, contract, bridge or exchange announcement.
