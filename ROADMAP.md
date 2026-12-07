# Hoodium Roadmap

Progress toward **Mainchain Mainnet**. Items are checked as they land.

> **Scope.** This roadmap tracks the **Mainchain** (L1 EVM). The **Yieldchain (POX,
> L2)** is a later track and is *not* part of the Mainchain devnet — see Phase 6.
>
> **Status today:** Mainchain devnet is **publicly live**, with a working faucet and
> block explorer. See [`README.md`](./README.md) for what the network is, and
> [`docs/`](./docs/) for the documentation set.

---

## Phase 1 — Foundation
- [x] Codebase fondation build `hoodium-io/hoodium` (module path, binary `runed`, home `~/.runed`)
- [x] Chain identity: chain-IDs `6590`/`6591`, denom `arune`, precompile prefix
- [x] Staking → **standard Cosmos staking** (101 validators, 500,000 RUNE self-delegation, 5% commission)
- [x] EVM (`x/evm`) + fee market (`x/feemarket`) wired and green
- [x] Two-gas-price model, governance-adjustable
- [x] RUNE genesis allocation: **9B premine + 1B reward reserve = 10B cap**

## Phase 2 — RUNE rewards
- [x] `x/pona` module — 1B validator reward pool, tiered emission schedule
- [x] Emission schedule: **50 / 40 / 30 RUNE max per block** (Y0–2 / Y2–4 / Y4+)
- [x] **PoNA (Proof of Network Activity)** — block reward scaled by transactions per block
- [x] **dPona (Dynamic PoNA)** — ten-band ladder (`max/high/mid/low/quint/quart/trio/duo/single/zero`)
      with a difficulty controller: `+10` txs to every band after 5 consecutive `max` blocks,
      `-10` after 100 blocks without one, no cap (operator warning at diff ≥ 5)
- [x] **Fee-only fallback tier** — fee-funded ladder paid once the reserve cannot cover the
      scheduled reward, clamped to `fee_skim_percent` of the block's fees
- [x] **`runed query pona`** command set — `params`, `pool`, `tier`, `block-reward`,
      `tx-count`, `dpona`
- [x] **Min-delegation (0.1 RUNE)** enforced at the staking precompile
- [x] Slashing wired — downtime jailing + 10% double-sign, slashed funds redirected to the fee pool
- [x] **Unbonding time** 14 days · **MaxEntries** 10 (explicit genesis values)
- [x] Validator reward payout routed through `x/distribution` (fee pool → active set by voting power)

## Phase 3a — Devnet launch
- [x] Devnet boots end-to-end (genesis, staking, EVM, rewards)
- [x] RUNE token precompile (gas / gov / reward token)
- [x] HOODI token precompile (pox / yield reward token)
- [x] **Public Mainchain devnet** — genesis + seeds published (`chains/mainchain/devnet/`)
- [x] Hardhat ABI regeneration for all precompiles — `abi.json` present for runetoken,
      hooditoken, staking, priceoracle, testbed
- [x] **Faucet** — live and publicly operational (RUNE 50 drip · 24h cooldown · 500/day cap)
- [x] **Block explorer** — live on the devnet, indexing the chain and decoding PoNA rewards

## Phase 3b — Security hardening (found during devnet operation)
- [x] **EVM state commit no longer mints on every transfer** — `SetBalance` used to mint on
      any balance increase and burn on any decrease, per account, so a transfer at the
      supply cap reverted. Balances are now settled as a batch (`CommitAccounts`) and only
      the **net** of a transaction touches supply
- [x] **Genesis supply cap guard** — `ValidateGenesisSupply` in `InitChainer` panics on an
      over-cap genesis, closing the one supply-writing path that bypassed the mint restriction
- [x] **Ten-band supply ledger verified** — `make test-unit` green across `x/pona`, `x/evm`, `app`
- [ ] Public devnet monitoring + upgrade process — *scaffolding exists*
      (`app/upgrades.go`), but **no upgrade handlers are registered yet**

## Phase 4 — Mainchain feature build-out
- [ ] Governance module wiring (RUNE as gov token) — **customizd `x/gov`** *(not yet wired:
      no gov keeper in `app/app.go`)*
- [ ] `RUNE/USD` price oracle (pricefeeder) — *oracle module is wired, but the market map is
      empty and the feed is disabled on chain*
- [ ] Blockshield — dust-spam protection + airdrop guard *(not started)*

## Phase 5 — Mainchain Mainnet
- [ ] Mainnet genesis
- [ ] Mainnet launch

## Phase 6 — Yieldchain (POX) — *later track*
- [ ] POX Yieldchain engine — depends entirely on the Mainchain for execution
- [ ] BTC hash security layer covering Yieldchain
- [ ] Dual-chain connection through internal IBC tunnel.

---

## Known gaps

Tracked here so a checked box is never mistaken for a finished area.

| Item | State |
|---|---|
| `x/gov` | Not wired — no governance keeper in `app/app.go`. RUNE cannot yet be used as a gov token. |
| Oracle markets | Module wired, **0 markets** in the devnet market map; no live `RUNE/USD` feed. |
| Upgrade handlers | `setupUpgradeHandlers` is a no-op scaffold ("no upgrade handlers registered for a fresh chain"). |
| Blockshield | Not started — no code or module exists. |
| Hardhat ABI drift | The five precompiles have generated ABIs; regenerate with `make precompile-gen` after any Solidity change. |
