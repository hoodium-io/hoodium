# Hoodium Roadmap

Progress toward **Mainchain Mainnet**. Items are checked as they land.

> **Scope.** This roadmap tracks the **Mainchain** (L1 EVM). The **Yieldchain (POX,
> L2)** is a later track and is *not* part of the Mainchain devnet — see Phase 6.
>
> **Status today:** Mainchain devnet. See [`README.md`](./README.md) for what the
> network is, and [`docs/`](./docs/) for the documentation set.

---

## Phase 1 — Foundation
- [x] Codebase fondation build `hoodium-io/hoodium` (module path, binary `runed`, home `~/.runed`)
- [x] Chain identity: chain-IDs `6590`/`6591`, denom `arune`, precompile prefix
- [x] Staking → **standard Cosmos staking** (101 validators, 500,000 RUNE self-delegation, 5% commission)
- [x] EVM (`x/evm`) + fee market (`x/feemarket`) wired and green
- [x] Two-gas-price model, governance-adjustable
- [x] RUNE genesis allocation: **9B premine + 1B reward reserve = 10B cap**

## Phase 2 — RUNE rewards (this cycle)
- [x] `x/pona` module — 1B validator reward pool, tiered emission schedule
- [x] Emission schedule: **50 / 25 / 15 RUNE per block** (Y0–2 / Y2–4 / Y4+)
- [x] **PoNA (Proof of Network Activity)** — block reward scaled by transactions per block
- [x] Fee-only fallback when the reserve is exhausted
- [x] **Min-delegation (0.1 RUNE)** enforced at the staking precompile
- [x] Slashing wired — downtime jailing + 10% double-sign, slashed funds redirected to the fee pool
- [x] **Unbonding time** 14 days · **MaxEntries** 10 (explicit genesis values)
- [x] Validator reward payout routed through `x/distribution` (fee pool → active set by voting power)

## Phase 3 — Devnet launch
- [x] Devnet boots end-to-end (genesis, staking, EVM, rewards)
- [x] RUNE token precompile (gas / gov / reward token)
- [x] HOODI token precompile (pox / yield reward token)
- [ ] **Public Mainchain devnet** — genesis, seeds, faucet, explorer, docs
- [ ] Public devnet monitoring + upgrade process

## Phase 4 — Mainchain feature build-out
- [ ] Governance module wiring (RUNE as gov token) — **customizd `x/gov`**
- [ ] `RUNE/USD` price oracle (pricefeeder)
- [ ] Blockshield — dust-spam protection + airdrop guard
- [ ] Hardhat ABI regeneration for all precompiles

## Phase 5 — Mainchain Mainnet
- [ ] Mainnet genesis
- [ ] Mainnet launch

## Phase 6 — Yieldchain (POX) — *later track*
- [ ] POX Yieldchain engine — depends entirely on the Mainchain for execution
- [ ] BTC hash security layer covering Yieldchain
- [ ] Dual-chain connection through internal IBC tunnel.
