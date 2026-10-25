# ForgeCoin status — evidence, not claims

**Snapshot date: October 25, 2026.** This page is not an automatic live status feed.

| Workstream | Verified condition | Public claim permitted |
| --- | --- | --- |
| Older ForgeCoin network | Development-chain daemon and block explorer have been observed on Oracle | **Old/development network** only |
| Fresh FRG mainnet | Isolated candidate built/tested; genesis/difficulty/ARM64 release gates open | **Not launched** |
| CPU RandomX PoW | Core mining engine exists; isolated candidate mining to height 17 reported | Experimental native proof-of-work **only** |
| Native tokenomics | 50M emission reference, no allocated premine policy, 0.20 perpetual tail defined for candidate | Subject to exact native emission/genesis audit |
| Genesis fair-launch proof | Indexed 11.92092895 FRG output exists; its permanent unspendability is **not independently demonstrated** | Zero *allocated* premine intended, final genesis not yet approved |
| Current Tauri desktop | Wallet/node/solo/custom-pool controls exist in source | Desktop V1 **not accepted for release** |
| XMRig miner dependency | Downloaded Windows v6.26.0 ZIP hash mismatches named original publisher archive | **Unapproved** until provenance resolved; [#95](https://github.com/tgibbsz32/forgecoin/issues/95) |
| Pool share verification | Bounded loopback synthetic native RandomX and rejection tests reported passing | **Not a live pool**; shares uncredited |
| Pool accounting | Synthetic SQLite journal/experimental ledger prototypes | No proven production miner balance or payout |
| Official pool and dashboard | Static `/pool/` readiness page deployed on Oracle | Public *information page* only, no operational Stratum or payouts |
| Governance | Ten-seat advisory chamber and native miner bond **proposed** | No binding election, allocation, lock enforcement or mint authority |
| Fresh-chain explorer | Separate explorer source and old-chain hosting | Not verified as a fresh-mainnet explorer |

## Important specific evidence

- **Network comparison:** [Archived candidate release status](https://github.com/tgibbsz32/forgecoin/blob/main/docs/RELEASE_STATUS_2026-10-24.md) lists network identity, 500,000 startup/400,000 floor, LWMA, height-17 mining and two-branch reorganization observations. No independent mainnet consensus approval follows from those results.
- **Template and Stratum:** actual offline daemon `get_block_template` with a disposable address succeeded. Native nonce layout/target mathematical checks have passed in limited circumstances; canonical Stratum miner compatibility is unresolved. [#28](https://github.com/tgibbsz32/forgecoin/issues/28), [#29](https://github.com/tgibbsz32/forgecoin/issues/29).
- **Synthetic RandomX share checks:** local/Oracle native reference tests, loopback socket regressions and uncredited journal safety checks exist, but **no real new-mainnet public pool has been validated**. [#30](https://github.com/tgibbsz32/forgecoin/issues/30).
- **Miner supply-chain issue:** downloaded XMRig ZIP does not match upstream checksum. The new fail-closed archive checker detects this but does **not** replace trustworthy artifact provenance. [#95](https://github.com/tgibbsz32/forgecoin/issues/95).
- **Live services:** the old-chain public P2P and explorer, plus a static HTTPS [pool readiness page](https://150.136.209.227/pool/), were previously observed. Service uptime and height may have changed since that audit; do not present historical measurements as current live network metrics.

## What is required before calling V1 released?

Independently validated genesis and emissions, cross-platform PoW/difficulty/reorg tests including heights 90–92, final signed/checksummed build provenance, wallet safety, trusted miner, real isolated Solo and Pool mining and reward maturity, reviewed infrastructure/security, and explicit launch approval. See [launch gates](Launch-and-Validation).

The present governance API and practice votes are not real FRG electoral authority. The old development chain's coins **do not automatically transfer** to the new chain.

**Primary evidence:** [Release status](https://github.com/tgibbsz32/forgecoin/blob/main/docs/RELEASE_STATUS_2026-10-24.md) · [Oracle pool handoff](https://github.com/tgibbsz32/forgecoin/blob/main/docs/HANDOFF_ORACLE_POOL_2026-10-25.md) · [Owner decisions](https://github.com/tgibbsz32/forgecoin/blob/main/docs/OWNER_POLICY_DECISIONS_2026-10-24.md).
