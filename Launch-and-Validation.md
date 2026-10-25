# Fresh-mainnet release, safety and governance gates

**Fresh ForgeCoin mainnet is unreleased.** Documentation does not initialize a blockchain, activate mining, sign a wallet transaction, distribute coins or ratify governance.

## Required launch evidence

1. **Genesis and supply:** independently verify genesis output ownership/spendability under all consensus conditions. The existing **11.92092895 FRG** indexed output cannot remain unless permanently unspendable. Confirm zero allocated founder/team/ICO premine, 50M issuance reference, 0.20 FRG tail, miner allocation, rewards and fees in exact native code.
2. **Consensus identity:** freeze unique genesis/hash/UUID, address prefixes, P2P/RPC/ZMQ ports, fork versions and bootstrap seed behavior. Never connect the isolated candidate to the older live development network.
3. **Proof of work and difficulty:** reproduce native block acceptance, PoW verification, timestamp edge cases, 500k initial difficulty, 400k floor, height-16 LWMA90 bootstrap, adversarial forks and reorgs, and full-node agreement including heights **90–92**.
4. **Cross-platform and reproducibility:** compare Windows x64, Linux x86-64 and ARM64 deterministic chain/difficulty vectors; source commit, compiler flags, dependency checksums and release binaries must match reviewed evidence.
5. **Wallet and mining:** verify private wallet recovery and sending, Solo block acceptance and maturity, and real FRG-compatible third-party Pool share acceptance/rejection, telemetry and matured accounting/payout. Trusted XMRig source/provenance is mandatory.
6. **Network and publication:** stable independent peers, correct fresh-network explorer, monitoring, secure RPC binding, rollback, release notes, checksums/signatures, incident plan, and clear disclosure that development-chain balances **will not automatically migrate**.
7. **Independent review and authorization:** security/economic review and explicit project launch approval before genesis activation, production miner onboarding or any mainnet payout service.

## Official pool's separate acceptance

The future optional official pool needs authentic chain-specific jobs, RandomX share-target verification, duplicate and stale protection, rate and concurrency limits, durable reward allocation, canonical-chain reorg/maturity, payout authorization, wallet/key segregation, monitoring and independently tested 100-worker target. A synthetic journal record is **never a credited share**, and mock Stratum success is not a payable balance. The proposed 1% service fee must be disclosed with actual basis and thresholds before operating.

## Governance's separate acceptance

A proposed **10-seat chamber** has no ratified seat assignments or founder privileges. Miner proof and enforceably locked native FRG bond mechanisms need independent audit; identity/voting/appeal and quorum protocols need explicit ratification. Representative votes may influence the project, but **only native full nodes accepting compatible software enforce consensus**.

## Known blockers and references

- [#28 candidate template capture/provenance](https://github.com/tgibbsz32/forgecoin/issues/28)
- [#29 candidate job construction](https://github.com/tgibbsz32/forgecoin/issues/29)
- [#30 real RandomX share verification](https://github.com/tgibbsz32/forgecoin/issues/30)
- [#95 trusted XMRig archive](https://github.com/tgibbsz32/forgecoin/issues/95)
- [Fresh-mainnet release evidence](https://github.com/tgibbsz32/forgecoin/blob/main/docs/FRESH_MAINNET_RELEASE_EVIDENCE.md)
- [Release checklist](https://github.com/tgibbsz32/forgecoin/blob/main/docs/RELEASE_CHECKLIST.md)
- [Security disclosure policy](https://github.com/tgibbsz32/forgecoin/blob/main/SECURITY.md)

These are tests and release gates, not release-date commitments. Coin value, profit, absolute anonymity, pool uptime and compatibility are not guaranteed.
