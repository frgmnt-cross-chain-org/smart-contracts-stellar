# Frgmnt — Cross-Chain Vault Architecture

> This is the primary architecture reference for Frgmnt's **general-purpose, open
> cross-chain vault infrastructure** — vault creation, per-vault accounting, NAV-per-share
> ownership, strategy adapters, and the Stellar/EVM hub-and-spoke transport, independent
> of any one product built on top of it. The specific case of **fUSD — a cross-chain,
> USDC-backed stablecoin built as this repository's reference vault** — is specified
> in full in
> [`CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md`](CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md): its 1:1-peg
> accounting, its CCTP/Axelar message formats, and its strategy-adapter integration detail.
> For the live testnet deployment and demo transactions see [`POC_GUIDE.md`](POC_GUIDE.md).

---

## Table of Contents

1. [What is Frgmnt?](#1-what-is-frgmnt)
2. [Full Technical Stack](#2-full-technical-stack)
3. [Why Stellar as the Hub](#3-why-stellar-as-the-hub)
4. [Stellar Integration — Deep Dive](#4-stellar-integration--deep-dive)
   - 4.1 [Soroban Smart Contracts](#41-soroban-smart-contracts)
   - 4.2 [SEP-41 Token Standard](#42-sep-41-token-standard)
   - 4.3 [Stellar USDC via SAC](#43-stellar-usdc-via-sac)
   - 4.4 [CCTP v2 on Stellar](#44-cctp-v2-on-stellar)
   - 4.5 [Axelar GMP on Stellar](#45-axelar-gmp-on-stellar)
   - 4.6 [Decimal Handling](#46-decimal-handling)
5. [Smart Contract Architecture — Vault Factory and Multi-Vault Accounting](#5-smart-contract-architecture--vault-factory-and-multi-vault-accounting)
   - 5.1 [Independent Vault Factory](#51-independent-vault-factory)
   - 5.2 [Ownership and Redemption — NAV-per-Share Model](#52-ownership-and-redemption--nav-per-share-model)
   - 5.3 [Financial Invariants and Per-Vault Accounting](#53-financial-invariants-and-per-vault-accounting)
     - 5.3.1 [The Solvency Invariant](#531-the-solvency-invariant)
     - 5.3.2 [Per-Vault Financial Accounting (NAV Vaults)](#532-per-vault-financial-accounting-nav-vaults)
     - 5.3.3 [Loss Recognition](#533-loss-recognition)
6. [The fUSD Reference Vault (Hub and Spokes)](#6-the-fusd-reference-vault-hub-and-spokes)
   - 6.1 [Soroban Contracts (Hub)](#61-soroban-contracts-hub)
   - 6.2 [EVM Contracts (Spoke)](#62-evm-contracts-spoke)
   - 6.3 [Solana Programs (Spoke)](#63-solana-programs-spoke)
   - 6.4 [Contract Interaction Map](#64-contract-interaction-map)
7. [Cross-Chain Flows](#7-cross-chain-flows)
   - 7.1 [Deposit → Mint fUSD](#71-deposit--mint-fusd)
   - 7.2 [Redeem fUSD → USDC](#72-redeem-fusd--usdc)
   - 7.3 [Remote Mint (Stellar deposit → EVM fUSD)](#73-remote-mint-stellar-deposit--evm-fusd)
   - 7.4 [Strategy Allocation](#74-strategy-allocation)
8. [Cross-Chain Operations — Real Implementation and Known Gaps](#8-cross-chain-operations--real-implementation-and-known-gaps)
9. [Governance and Roles](#9-governance-and-roles)
10. [Strategy Adapters](#10-strategy-adapters)
11. [dApp Architecture (Target Design)](#11-dapp-architecture-target-design)
    - 11.1 [Frontend Stack](#111-frontend-stack)
    - 11.2 [Backend and Indexer](#112-backend-and-indexer)
    - 11.3 [Transaction State Machine](#113-transaction-state-machine)
12. [Developer Infrastructure](#12-developer-infrastructure)
13. [Security and Production Deployment](#13-security-and-production-deployment)
    - 13.1 [Security Properties](#131-security-properties)
    - 13.2 [Trust Boundaries](#132-trust-boundaries)
    - 13.3 [Threat Modeling Status](#133-threat-modeling-status)
    - 13.4 [Mainnet and Production Status](#134-mainnet-and-production-status)
14. [Maintenance and Release Policy](#14-maintenance-and-release-policy)
15. [Deliverable Traceability](#15-deliverable-traceability)

---

## 1. What is Frgmnt?

Frgmnt is open, multi-manager, cross-chain vault infrastructure. **Stellar is the
canonical accounting hub**: every unit of value this system backs is ultimately
counted by a Soroban contract on Stellar, and no spoke chain can create or destroy
that accounting on its own authority. EVM chains (and, per §6.3, eventually Solana)
are **spokes** — places where users deposit collateral and receive tokens, settled
back to Stellar via CCTP and Axelar GMP — but never the source of truth for how much
exists or who owns it. Strategy execution itself is Stellar-native in this repository
today (§10): no EVM-side strategy adapter exists yet, though the shared
`StrategyAdapterInterface` (§10) does not structurally preclude one being added later.

On top of that hub-and-spoke transport (§4), this repository implements an **open
vault-factory layer** (§5): any factory admin can call `vault-factory::create_vault`
to deploy a fresh, fully-isolated vault — its own `VaultAccounting` instance, its own
proportional NAV-per-share ownership token (`vault-share-token`), and its own
role-gated strategy execution against a shared `StrategyAdapterInterface` (§10) that
any lending or DEX venue can be wrapped to implement. Each deployed vault is
structurally independent: one vault's administrator has no authority over another
vault's funds (see §5.1).

**fUSD is this repository's original, most complete reference vault** — not one of
the vault factory's own deployments, and not a typical example of it. fUSD was built
first, before the factory existed, as a single, fixed-1:1-peg stablecoin
(`fusd-token`'s `controller_mint`/`controller_burn`, always $1 in, 1 fUSD out — never a
floating NAV-per-share claim). It is the hand-built implementation that proved out
the cross-chain accounting primitives this whole system depends on: real
balance-delta CCTP settlement rather than a trusted relayer-supplied amount, the
hub-side solvency invariant, and replay-safe cross-chain mint authorization. The
general vault-factory / `vault-share-token` layer (§5) was generalized **from**
those proven patterns afterward — not the other way around — and fUSD was
deliberately **not** migrated onto the newer NAV-per-share template; it keeps its
own fixed-peg `fusd-token` contract by design (see `vault-share-token`'s own doc
comment, which explains that fUSD and the newer share-vault model are two
different, intentionally separate accounting models). §6 covers fUSD's own contract
set in full, as a concrete worked example of the hub-and-spoke pattern §4
describes — useful because it is real and fully tested, not because it is the point
of this system.

---

## 2. Full Technical Stack

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                       LAYER 5 — GOVERNANCE  (target design — NOT built; see §9)     │
│  GovernanceController (Soroban) — planned, not started                              │
│  Timelock: 48h standard · 0-6h risk-reducing · immediate guardian (target)          │
│  Today: flat per-contract admin keys only — assert!(caller == admin) +              │
│  require_auth() on each contract. No RoleRegistry, no Timelock contract exists.     │
└──────────────────────────────────────┬──────────────────────────────────────────────┘
                                       │ proposals / execution
┌──────────────────────────────────────▼──────────────────────────────────────────────┐
│                        LAYER 4 — STELLAR CANONICAL HUB                              │
│                                                                                     │
│  ┌─────────────────────┐  ┌───────────────────────┐  ┌────────────────────────┐   │
│  │   FusdToken         │  │   VaultAccounting     │  │  MintRedeemController  │   │
│  │   (SEP-41 token)    │  │   (accounting state   │  │  (user entry point)    │   │
│  │                     │  │    machine)           │  │                        │   │
│  │  mint / burn        │  │  GlobalState          │  │  deposit_usdc          │   │
│  │  transfer           │  │  ChainState[]         │  │  redeem_local          │   │
│  │  pause              │  │  StrategyState[]      │  │  authorize_remote_mint │   │
│  └─────────────────────┘  └───────────────────────┘  └────────────────────────┘   │
│                                                                                     │
│  Runtime: Soroban (Rust, wasm32v1-none, no_std)                                     │
│  Storage: Soroban Persistent + Instance ledger entries                              │
│  Token standard: SEP-41                                                             │
└──────────────────────┬──────────────────────────────────────────────────────────────┘
                       │                   │
          CCTP v2      │                   │  Axelar GMP
   (native USDC burn/  │                   │  (authenticated
    mint, domain 27)   │                   │   instructions)
                       │                   │
┌──────────────────────▼───────────────────▼──────────────────────────────────────────┐
│                        LAYER 3 — TRANSPORT LAYER                                    │
│                                                                                     │
│  Circle CCTP v2                             Axelar GMP                              │
│  ─────────────────                          ──────────────────────────              │
│  TokenMessengerMinter   (Stellar)           Axelar Gateway (each chain)             │
│  MessageTransmitter     (Stellar)           Axelar Gas Service (EVM/Solana)         │
│  CctpForwarder          (Stellar)           Relayer network (off-chain)             │
│  Circle Iris attestation API                                                        │
│                                                                                     │
│  Carries: native USDC value                 Carries: authenticated instructions     │
│  Does NOT carry: instructions               Does NOT carry: USDC collateral         │
└──────────────────────┬───────────────────────────────────────────────────────────────┘
                       │
          ┌────────────┴────────────┬──────────────────────┐
          │                         │                      │
┌─────────▼──────────┐   ┌──────────▼─────────┐  ┌────────▼────────────┐
│  EVM SPOKES        │   │  EVM SPOKES        │  │  SOLANA SPOKE       │
│  Base (domain 6)   │   │  Ethereum (dom 0)  │  │  (domain 5)         │
│  Arbitrum (dom 3)  │   │  OP Main (dom 2)   │  │                     │
│                    │   │                    │  │  remote_router      │
│  RemoteRouter.sol  │   │  RemoteRouter.sol  │  │  (Rust/Anchor)      │
│  RemoteFusd.sol    │   │  RemoteFusd.sol    │  │  SPL fUSD mint      │
│  StrategyAdapter   │   │  StrategyAdapter   │  │                     │
│  (Aave/Morpho/Uni) │   │  (Aave/Morpho/Uni) │  │  Circle CCTP burn   │
└────────────────────┘   └────────────────────┘  └─────────────────────┘
```

### Layer responsibilities

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| Hub contracts | Soroban (Rust → WASM) | All canonical accounting; mint/burn authority |
| Token standard | SEP-41 | Stellar-native fUSD interface |
| USDC collateral | Stellar Asset Contract (SAC) | Only source of Stellar-side USDC |
| Value transport | Circle CCTP v2 | Moving native USDC between chains |
| Message transport | Axelar GMP | Authenticated instructions, acks, allocation signals |
| EVM spokes | Solidity / OpenZeppelin | ERC-20 fUSD, deposit/redeem routing |
| Solana spoke | Rust/Anchor + SPL Token | SPL fUSD, CCTP burn, GMP receive |
| dApp | Next.js + TypeScript | Multi-wallet UX across all runtimes |
| Indexer | Node.js / TypeScript | CCTP attestation tracking, GMP status, proof-of-backing |

**Two accounting models share this stack.** Everything above describes the original
fUSD product: a single fixed-peg stablecoin with one hub-wide `VaultAccounting`
instance. Built alongside it, this codebase also contains a second, more general
layer — an **independent vault factory** that deploys arbitrary floating-NAV,
share-based vaults (§5.1–§5.2) reusing the same Stellar/CCTP/Axelar hub-and-spoke
transport described in §4, but with proportional ownership instead of a 1:1 peg.
fUSD itself is unaffected: `fusd-token` keeps its fixed-peg `controller_mint`/`controller_burn`
interface unchanged. The dApp, Node.js indexer, and `Indexer`/`dApp` rows above
describe **target scope only** — see §11–§12 for what actually exists today.

---

## 3. Why Stellar as the Hub

| Concern | Stellar answer |
|---------|---------------|
| Low-cost, high-throughput settlement | ~1.25 s ledger time, ~$0.00001/tx fees |
| Native USDC without wrapping | Stellar Asset Contract exposes Circle's native Stellar USDC |
| CCTP domain 27 | Circle officially supports Stellar in CCTP v2 |
| Soroban smart contracts | Sandboxed Rust/WASM contracts with deterministic gas, rich types, built-in storage TTLs |
| Immutable accounting authority | A single Soroban `VaultAccounting` contract is the only place that can change liability counts — no spoke can override it |
| SEP-41 composability | Stellar wallets (Freighter, Lobstr, xBull) natively handle SEP-41 tokens; no custom bridge UI needed for Stellar users |

---

## 4. Stellar Integration — Deep Dive

### 4.1 Soroban Smart Contracts

Soroban is Stellar's smart contract platform. Contracts are:

- Written in **Rust**, compiled to **wasm32v1-none** with `no_std`
- Deployed as immutable WASM blobs, identified by a 32-byte hash
- Invoked through Stellar transactions with the `InvokeHostFunction` operation
- Storage is keyed per-contract using Soroban's ledger entry model (Persistent / Instance / Temporary TTLs)

Build target:

```bash
stellar contract build --optimize
```

**Build via `stellar contract build`, not a bare `cargo build`** — since the
`soroban-sdk 29.0.1` upgrade (verified 2026-11-28 by actually hitting the failure), a
plain `cargo build --target wasm32v1-none --release` hard-fails with `error:
soroban-sdk requires stellar-cli v25.2.0+ to build a contract`: the SDK's build script
now requires being invoked through the `stellar` CLI wrapper (which sets build-metadata
env vars such as `SOROBAN_SDK_BUILD_SYSTEM_SUPPORTS_SPEC_SHAKING_V2`), not raw `cargo`.
`stellar contract build --optimize` does the build and the optimize pass in one command.
The old first half of the two-step flow (`cargo build --target wasm32v1-none --release`)
no longer works at all under `29.0.1` — confirmed by actually hitting the failure while
rebuilding this workspace's own test fixtures, not assumed; `stellar contract build`
(without `--optimize`) is the correct replacement for "just build." `stellar contract
optimize --wasm <file>` on its own, given a file already built that way, still works —
it just prints its own deprecation notice in favor of `stellar contract build
--optimize`.

**`wasm32v1-none`, not `wasm32-unknown-unknown`** — see `docs/POC_GUIDE.md` "Build
reproducibility" for why (on current Rust, `wasm32-unknown-unknown` produces a module
the Soroban host rejects at deploy time; `cargo test` never catches this since it runs
natively, and neither does it catch the `stellar-cli` version requirement above — only
an actual build/deploy attempt does). Verified by deploying to Stellar testnet — see
`docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md` §8.6.

No cross-crate build order dependency: every hub contract that calls another declares a
hand-written `contractclient` interface trait for the subset of that contract's public
interface it actually uses, rather than importing a compiled ABI via `contractimport!`
— so `fusd-token`, `vault-accounting`, `mint-redeem-controller`, and the strategy layer
(`allocation-manager` + adapters) all compile independently, in any order, from a clean
checkout.

### 4.2 SEP-41 Token Standard

SEP-41 is Stellar's token interface specification (analogous to ERC-20). The `FusdToken`
contract implements it fully:

```rust
// User-callable SEP-41 interface
fn balance(e: Env, id: Address) -> i128
fn transfer(e: Env, from: Address, to: Address, amount: i128)
fn transfer_from(e: Env, spender: Address, from: Address, to: Address, amount: i128)
fn allowance(e: Env, from: Address, spender: Address) -> i128
fn approve(e: Env, from: Address, spender: Address, amount: i128, expiration_ledger: u32)
fn burn(e: Env, from: Address, amount: i128)
fn burn_from(e: Env, spender: Address, from: Address, amount: i128)
fn decimals(e: Env) -> u32                 // returns 6
fn name(e: Env) -> String                  // "Frgmnt fUSD"
fn symbol(e: Env) -> String                // "fUSD"

// Controller-only (not SEP-41 required, but needed by protocol)
fn mint(e: Env, controller: Address, to: Address, amount: i128)
fn controller_burn(e: Env, controller: Address, from: Address, amount: i128)
fn pause(e: Env, admin: Address)
fn unpause(e: Env, admin: Address)
```

Key SEP-41 constraint: Stellar wallets call `transfer`, `burn`, etc. with the **user's
Stellar keypair as the authorizer**. Soroban's auth model enforces this natively — no
separate `approve + transferFrom` dance is required for simple wallet-to-wallet transfers.

### 4.3 Stellar USDC via SAC

USDC on Stellar is a **Stellar Asset Contract (SAC)** — a Soroban wrapper around a native
Stellar asset issued by Centre/Circle. There is no separate "wrapped USDC" token.

```
Circle Stellar issuer account
        │
        │ native Stellar asset: USDC:GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN
        │
        ▼
Stellar Asset Contract (SAC)
        │
        │ Soroban SEP-41 interface
        │
        ▼
MintRedeemController deposits() calls usdc_sac.transfer(user → controller)
```

The SAC address is fixed at network level; the `hub_cctp_domain` and SAC address are
stored in `GlobalState` — **never hardcoded** in contract logic.

### 4.4 CCTP v2 on Stellar

Circle's Cross-Chain Transfer Protocol (CCTP) lets native USDC burn on one chain and
mint on another. Stellar is CCTP **domain 27**.

Stellar's CCTP stack (deployed by Circle):

```
┌────────────────────────────────────────────────────────────────┐
│  Circle's Stellar CCTP Contracts                               │
│                                                                │
│  TokenMessengerMinter   ─── burns/mints native Stellar USDC   │
│  MessageTransmitter     ─── packs/unpacks CCTP messages        │
│  CctpForwarder          ─── routes minted USDC to a recipient  │
│                              when mintRecipient is a contract  │
└────────────────────────────────────────────────────────────────┘
```

**Receiving USDC on Stellar from an EVM chain:**

```
EVM chain (e.g., Base)
  1. User calls CCTP burn: burn 100 USDC, mintRecipient = Stellar hub address
  2. Circle Iris attests the burn (off-chain API, ~20 s)

Stellar
  3. Relayer submits attestation to MessageTransmitter
  4. TokenMessengerMinter mints 100 USDC to hub (or CctpForwarder if needed)
  5. MintRedeemController calls record_inbound_settlement()
     → amount is computed as (balance_after - balance_before) ← balance delta, NOT a param
     → VaultAccounting.mint_allowance_6 += net_received
```

**Critical**: the hub never trusts a relayer-supplied amount. It reads its own USDC
balance before and after the CCTP `receiveMessage` call.

**Sending USDC from Stellar to an EVM chain (redemption):**

```
Stellar
  1. MintRedeemController computes net_out = burned_fusd - fee
  2. Calls CCTP burn: burn net_out USDC from hub address, mintRecipient = EVM user address
  3. Circle Iris attests the Stellar burn
  4. Relayer submits attestation to EVM MessageTransmitter
  5. User receives native USDC on EVM
```

**CCTP address fields on Stellar are 32 bytes.** An EVM address (20 bytes) is
left-padded to 32 bytes. A Stellar account (32 bytes) maps directly. When the
recipient is a Stellar contract, `CctpForwarder` is used to route the mint correctly.

### 4.5 Axelar GMP on Stellar

Axelar GMP (General Message Passing) delivers **authenticated instructions** between chains.
It does **not** move USDC — CCTP does that.

```
Stellar hub
  │
  │  Axelar GMP — carries instruction payloads
  │
  ├──► EVM spoke: "authorize remote mint for Alice, 100 fUSD, expiry 1000 ledgers"
  │    EVM remote router calls axelarGateway.validateContractCall() before executing
  │
  ◄──── EVM spoke: "remote mint executed, mintAuthId=0xABC"
  │    hub calls confirm_remote_mint_executed()
  │
  ├──── EVM spoke: "spoke collateral locked, vault=X, amount=500 USDC"
       hub calls record_spoke_collateral_locked()
```

Axelar security model on each chain:
- The **Axelar Gateway contract** (on EVM) or **Axelar Gateway program** (Solana) is the
  trust anchor. Messages are valid only if `validateContractCall()` returns true.
- The hub allowlists source chain names and source contract addresses per spoke. Messages
  from unknown sources are rejected.
- GMP carries no financial value by itself. It only changes state on the receiving contract.

### 4.6 Decimal Handling

Stellar USDC has **7 decimals**. CCTP and all hub accounting use **6 decimals**.

```
User deposits 100.1234567 USDC (Stellar, 7-dec = 1_001_234_567 raw)
                │
                │ MintRedeemController floors the 7th decimal digit
                │
                ▼
     1_001_234_560  (still 7-dec) → floor to 6-dec →  1_001_234_5 = 100.123456 USDC_6
                │
                │ 0.000001 USDC dust stays in protocol_dust_usdc_7
                │
                ▼
     mint_allowance_6 += 100_123_456  (100.123456 fUSD minted at 6 decimals)
```

fUSD is **6 decimals on all chains** — Stellar, EVM, and Solana. This keeps
`1 fUSD unit == 1 USDC_6 unit` everywhere.

---

## 5. Smart Contract Architecture — Vault Factory and Multi-Vault Accounting

This is this repository's primary smart-contract architecture: an open factory that
deploys independent, fully-isolated vaults, each with its own NAV-per-share
ownership and its own solvency accounting. §6 then walks through fUSD — this
repository's original, fixed-peg stablecoin, built before this factory existed — as
a concrete, fully-worked example of the underlying hub-and-spoke transport (§4) this
general layer also reuses.

### 5.1 Independent Vault Factory

**Status: Implemented & Tested.** `vault-factory/src/lib.rs::create_vault`.

This is an admin-gated factory that deploys a fresh, fully-isolated set of four
contracts for every new vault, instead of a single shared contract with an internal
`vault_id` map. fUSD (§6) predates this factory and is not one of its deployments —
see §6 for why fUSD was deliberately kept on its own, hand-wired contract set
instead of being migrated onto this general template.

```
VaultFactory.create_vault(caller, vault_id, vault_admin, operator, config)
    │
    ├─ 1. Resolve deploy addresses (deterministic from (factory address, salt) —
    │      NOT from the WASM hash — so all four addresses are known up front,
    │      before any of the four contracts is deployed or initialized):
    │        salt(vault_id, 1) → VaultShareToken address
    │        salt(vault_id, 2) → VaultAccounting address
    │        salt(vault_id, 3) → VaultShareController address
    │        salt(vault_id, 4) → AllocationManager address
    │
    ├─ 2. Deploy all four (by WASM hash — never contractimport!, same
    │      anti-coupling discipline §4.1 documents for every other contract
    │      in this workspace)
    │
    ├─ 3. Wire them in dependency order, now that every sibling address exists:
    │        VaultShareToken.initialize(vault_admin, controller_addr, name, symbol)
    │        VaultAccounting.initialize(vault_admin, controller_addr, cctp_domain, reserve_bps)
    │        VaultShareController.initialize(vault_admin, token_addr, vault_addr,
    │                                         usdc_sac, mint_fee_bps, redeem_fee_bps,
    │                                         fee_recipient)
    │        AllocationManager.initialize(vault_admin, operator, vault_addr, controller_addr)
    │
    └─ 4. VaultAccounting.set_allocator(vault_admin, manager_addr)
         VaultShareController.set_allocator(vault_admin, manager_addr)
              → AllocationManager is the sole Allocator on both, matching
                allocation-manager's own test harness wiring exactly.
```

**Isolation is structural, not logical.** Each vault's four contracts are genuinely
separate Soroban contract *instances*, each with its own storage under its own
contract address — not rows in one contract's internal map. A factory administrator
who deploys vault B does **not** thereby gain any authority over vault A's funds:
vault A's `Admin`/`Controller`/`Allocator` addresses were fixed at vault A's own
`create_vault` call and are checked only by vault A's own `auth_admin`/
`auth_controller`/`auth_allocator`, which read vault A's own instance storage. The
factory itself holds no funds and no privileged key over any deployed vault beyond
what that vault's own `initialize` call granted at creation time.

**Current limitations (stated plainly, not a defect to be silently worked around):**
- Vault creation is **admin-gated**, not permissionless — `create_vault` requires
  `auth_admin`, i.e. the factory's own admin, not an open call any address can make.
- Contract upgrades go through `set_wasm_hashes` on the factory, which repoints
  which WASM hash the *next* `create_vault` call deploys. It does **not** upgrade
  any already-deployed vault's contracts — there is no live/in-place upgrade
  mechanism for an existing vault's four contract instances today.

### 5.2 Ownership and Redemption — NAV-per-Share Model

**Status: Implemented & Tested.** `vault-share-token`, `vault-share-controller`.

fUSD itself (§6) is **not** a share token and is unaffected by anything in this
section — it keeps its fixed 1:1 peg, minted and burned via `fusd-token`'s
`controller_mint`/`controller_burn`. The vault-factory layer (§5.1) instead gives each vault a
genuinely different accounting model: proportional ownership against a floating
net asset value (NAV), the same general shape this repo's own `defindex-adapter`
already uses internally for its own share math.

#### Mint and burn math

`vault-share-token::mint_for_deposit(caller, to, amount_6, nav_before_6)`:

```
if total_supply == 0 OR nav_before_6 == 0:
    shares_minted = amount_6                      // bootstrap: 1:1
else:
    shares_minted = amount_6 * total_supply / nav_before_6
```

`vault-share-token::burn_for_withdrawal(caller, from, shares_6, nav_before_6)`:

```
amount_out_6 = shares_6 * nav_before_6 / total_supply     // floor division
```

Floor division never rounds in the withdrawer's favor — any rounding remainder is
left behind for the vault's remaining holders, never paid out of their pockets.

#### NAV snapshot ordering

`vault-share-controller::deposit_usdc` / `redeem_shares` snapshot NAV from
`vault-accounting::nav_assets_6()` — defined as **total assets**, not liabilities:

```
nav_assets_6 = settled_idle_usdc_6 + settled_spoke_escrow_usdc_6 + total_strategy_value_6
```

— strictly **before** the triggering deposit or withdrawal is recorded against the
vault's own accounting:

```
deposit_usdc(user, amount_7, min_shares_6):
    transfer USDC from user, floor to 6 decimals, take mint fee
    nav_before_6 = vault.nav_assets_6()          // snapshot FIRST
    vault.record_local_deposit(amount_6)          // THEN record this deposit's assets
    shares = share_token.mint_for_deposit(user, net_6, nav_before_6)

redeem_shares(user, shares_6, min_usdc_out_7):
    nav_before_6 = vault.nav_assets_6()          // snapshot FIRST
    gross_out_6 = share_token.burn_for_withdrawal(user, shares_6, nav_before_6)
    net_out_6 = gross_out_6 - redeem_fee
    vault.record_local_withdrawal(net_out_6)      // THEN remove this withdrawal's assets
```

This ordering exists specifically so a deposit's own just-added assets are never
counted as already backing the shares that same deposit mints — crediting them
first would dilute existing holders by letting a new depositor's money appear to
have already been earning yield before it arrived. Symmetrically, a withdrawal is
valued against the vault as it stood immediately before that withdrawal's assets
leave. The redeem fee is retained in `settled_idle_usdc_6` rather than swept
elsewhere — the same discipline `mint-redeem-controller::burn_liability_for_redemption`
uses for the fUSD peg path.

### 5.3 Financial Invariants and Per-Vault Accounting

#### 5.3.1 The Solvency Invariant

`VaultAccounting.check_invariant_gs()` is called at the end of every state mutation.
If it fails, the entire transaction panics and no state is committed.

```
                    ┌─────────────────────────────────────────────┐
                    │          ASSETS (6-decimal USDC)            │
                    │                                             │
                    │  settled_idle_usdc_6                        │
                    │  + settled_spoke_escrow_usdc_6              │
                    │  + total_strategy_value_6                   │
                    │                                             │
                    │  ≥  total_liabilities_6   (basic solvency)  │
                    │                                             │
                    │  AND                                        │
                    │                                             │
                    │  settled_idle_usdc_6                        │
                    │  ≥  total_liabilities_6 * reserve_bps       │
                    │     ─────────────────────────────           │
                    │              10_000          (liquidity floor)│
                    └─────────────────────────────────────────────┘
```

In Rust:

```rust
fn check_invariant_gs(gs: &GlobalState) -> bool {
    // settled_idle has already been reduced by pending_outbound in
    // burn_liability_for_redemption — no double-subtraction.
    let total_assets = gs.settled_idle_usdc_6
        .saturating_add(gs.settled_spoke_escrow_usdc_6)
        .saturating_add(gs.total_strategy_value_6);

    let basic_solvency = total_assets >= gs.total_liabilities_6;

    let required_idle = gs.total_liabilities_6
        .saturating_mul(gs.required_reserve_bps as i128) / 10_000;
    let liquidity_ok = gs.settled_idle_usdc_6 >= required_idle;

    basic_solvency && liquidity_ok
}
```

#### 5.3.2 Per-Vault Financial Accounting (NAV Vaults)

**Status: Implemented & Tested.**

Every vault deployed by the vault factory (§5.1) gets its own `VaultAccounting`
instance, so the invariant above is checked independently per vault — one vault's
accounting can never mask another's.

For a fUSD-style vault, `GlobalState` carries three distinct notions of value:

| Figure | Meaning | Applies to |
|--------|---------|-----------|
| **Assets (NAV)** | `settled_idle_usdc_6 + settled_spoke_escrow_usdc_6 + total_strategy_value_6` — what the vault actually holds or has deployed | All vaults (`nav_assets_6()`) |
| **Liabilities** | `total_liabilities_6` — fUSD minted and outstanding against a fixed 1:1 claim | fUSD-style (peg) vaults only |
| **Investor equity** | NAV itself — there is no separate liability figure once a vault is share-based | Share-NAV vaults (§5.2) |

A share-NAV vault's `total_liabilities_6` and `mint_allowance_6` fields exist in the
same `GlobalState` struct but are never written by that vault's own code path: the
new `record_local_withdrawal` function mirrors `record_local_deposit` in reverse
and, by design, never touches either field (see the function's own doc comment in
`vault-accounting/src/lib.rs`). A share vault's `check_invariant_gs` therefore holds
**trivially and harmlessly** — `total_assets >= 0` and `settled_idle >= 0` — because
it never exercises the liability path at all; NAV simply floats with
`nav_assets_6()`, and ownership is tracked entirely in `vault-share-token`'s supply
and balances instead.

**No-double-counting discipline**, consistent across both controller contracts:

- A redemption fee is retained in `settled_idle_usdc_6` rather than swept to a
  separate balance — the same pattern in both `mint-redeem-controller`'s
  `burn_liability_for_redemption` (fUSD) and `vault-share-controller`'s
  `redeem_shares` (NAV vaults).
- An outbound reservation for a pending redemption (`pending_outbound_usdc_6`) is
  created once when a redemption is initiated and cleared once when it settles — it
  cannot simultaneously back a new strategy allocation while it is outstanding,
  because `move_idle_to_strategy` draws only from `settled_idle_usdc_6`, which has
  already been reduced by the reservation.

#### 5.3.3 Loss Recognition

**Status: Implemented & Tested.** `vault-accounting::report_strategy_value`.

A strategy's tracked value is replaced wholesale by each `report_strategy_value`
call, but gains and losses are **not** treated symmetrically — and that asymmetry
is the governing principle, not an oversight:

- A **gain** (`new_value_6 > old_value`) is bounded by `max_yield_per_epoch_6`, a
  circuit breaker against a compromised or buggy Allocator key instantly
  fabricating backing in a single call. Cumulative gains within an epoch
  (`yield_credited_this_epoch_6`) are tracked and the call reverts
  (`"yield exceeds per-epoch cap"`) if the cap would be exceeded; the counter resets
  once `epoch_length_ledgers` have elapsed.
- A **loss** (`new_value_6 < old_value`) is **never rate-limited**. It is reflected
  immediately and in full, unconditionally, and then `check_invariant_gs` is
  re-evaluated against the reduced figure.

**The principle stated explicitly**: genuine losses must always be recordable, even
when recording them would otherwise breach a risk threshold — a loss cap would let
the vault's reported backing silently drift ahead of its real backing, which would
make the solvency invariant in §5.3.1 meaningless as a safety property. Only new
*risk-taking* (a gain being credited, or new principal being deployed via
`move_idle_to_strategy`'s debt-ceiling check) may be restricted after a breach or
near a cap — never the recognition of a loss that has already happened.

---

## 6. The fUSD Reference Vault (Hub and Spokes)

fUSD is this repository's original, most complete reference vault: a single,
fixed-1:1-peg stablecoin built before the general vault-factory layer (§5) existed,
and the concrete implementation the general NAV-per-share pattern (§5.2) and the
solvency invariant (§5.3) were later generalized from. It is **not** a vault
deployed by `vault-factory` (§5.1) — it predates the factory and keeps its own
hand-wired `fusd-token` / `vault-accounting` / `mint-redeem-controller` contract
set, by design (see `vault-share-token`'s own doc comment, which explains that
fUSD and the newer share-vault model are two intentionally separate accounting
models). The contracts below are the fullest-worked, most-tested example of the
hub-and-spoke pattern §4 describes — useful because it is real and fully worked
through, not because it is the point of the system.

### 6.1 Soroban Contracts (Hub)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STELLAR HUB — SOROBAN CONTRACTS                       │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐    │
│  │  FusdToken  (fusd-token/src/lib.rs)                                  │    │
│  │                                                                      │    │
│  │  Storage: Balance(Address) · TotalSupply · Admin · Controller        │    │
│  │           Paused · Allowance(Address,Address)                        │    │
│  │                                                                      │    │
│  │  Auth model:                                                         │    │
│  │    transfer/burn   ← requires from.require_auth()                    │    │
│  │    mint            ← requires controller.require_auth()              │    │
│  │    controller_burn ← requires controller.require_auth()              │    │
│  │    pause/unpause   ← requires admin.require_auth()                   │    │
│  └───────────────────────────────┬──────────────────────────────────────┘    │
│                                  │ mint() / controller_burn()                │
│  ┌───────────────────────────────▼──────────────────────────────────────┐    │
│  │  MintRedeemController  (mint-redeem-controller/src/lib.rs)           │    │
│  │                                                                      │    │
│  │  User entry points:                                                  │    │
│  │    deposit_usdc(user, amount_7, min_fee_version)                     │    │
│  │      → floors dust → record_local_deposit() → mint_liability()       │    │
│  │        → fusd.mint(user)                                             │    │
│  │                                                                      │    │
│  │    redeem_local(user, fusd_amount, min_fee_version)                  │    │
│  │      → fusd.controller_burn() → burn_liability_for_redemption()      │    │
│  │        → CCTP burn (usdc → user) → mark_outbound_sent()              │    │
│  │                                                                      │    │
│  │    receive_cctp_settlement(msg_hash, min_fee_version)                │    │
│  │      → reads balance delta → record_inbound_settlement()             │    │
│  │        → authorize_remote_mint() [if remote dest]                    │    │
│  │                                                                      │    │
│  │  Fee config:                                                         │    │
│  │    FeeConfig { mint_fee_bps, redeem_fee_bps, recipient, version }    │    │
│  │    set by admin (recipient) or manager (rates only)                  │    │
│  └───────────────────────────────┬──────────────────────────────────────┘    │
│                                  │ all accounting mutations                  │
│  ┌───────────────────────────────▼──────────────────────────────────────┐    │
│  │  VaultAccounting  (vault-accounting/src/lib.rs)                      │    │
│  │                                                                      │    │
│  │  GlobalState (one instance)                                          │    │
│  │    total_liabilities_6         all fUSD minted across all chains     │    │
│  │    settled_idle_usdc_6         USDC in Stellar hub                   │    │
│  │    settled_spoke_escrow_usdc_6 USDC locked in spoke vaults           │    │
│  │    total_strategy_value_6      conservative strategy NAV             │    │
│  │    mint_allowance_6            unspent deposit credit                │    │
│  │    pending_outbound_usdc_6     reserved for in-flight redemptions    │    │
│  │    pending_fast_credit_6       fast-credit backed by insurance reserve│   │
│  │    required_reserve_bps        10% default liquidity floor           │    │
│  │                                                                      │    │
│  │  ChainState (one per connected chain)                                │    │
│  │    cctp_domain · axelar_chain_name · remote_router (32B)             │    │
│  │    max_mint_6 · outstanding_supply_6 · pending_mint_auth_6           │    │
│  │    daily_redeem_limit_6 · redeemed_today_6                           │    │
│  │                                                                      │    │
│  │  Solvency invariant checked after EVERY mutation:                    │    │
│  │    assets = idle + spoke_escrow + strategy_value                     │    │
│  │    assets >= liabilities  AND  idle >= liabilities * reserve_bps     │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  AllocationManager · XycloansAdapter · DefindexAdapter — strategy layer      │
│  (Implemented & Tested, see §10) · BlendAdapter (retained, not active, §10) ·│
│  GovernanceController (target design, not built, §9) · SfUsdVault (not built)│
└──────────────────────────────────────────────────────────────────────────────┘
```

**Storage TTLs** — Soroban storage expires unless extended. The protocol uses:

| Data | Storage class | TTL strategy |
|------|--------------|--------------|
| GlobalState | Persistent | bumped on every write |
| ChainState | Persistent | bumped on every write |
| consumed CCTP hashes | Persistent | 5-year minimum (replay protection) |
| MintAuth records | Persistent | 5-year minimum |
| Instance (contract metadata) | Instance | bumped at deploy time |

### 6.2 EVM Contracts (Spoke)

```
┌────────────────────────────────────────────────────────────────────────┐
│  EVM SPOKE  (contracts/evm/src/)                                       │
│                                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │  RemoteFusd.sol  (ERC-20)                                       │  │
│  │                                                                 │  │
│  │  Immutable router reference set at deploy                       │  │
│  │  mint()  ← only router                                          │  │
│  │  burn()  ← only router                                          │  │
│  │  transfer/approve ← standard ERC-20, any holder                │  │
│  └────────────────────────────┬────────────────────────────────────┘  │
│                               │ mint / burn                            │
│  ┌────────────────────────────▼────────────────────────────────────┐  │
│  │  RemoteRouter.sol                                               │  │
│  │                                                                 │  │
│  │  depositAndBridge(amount, destChain, destRecipient)             │  │
│  │    1. transfer USDC from user                                   │  │
│  │    2. CCTP burn (USDC → Stellar domain 27)                      │  │
│  │                                                                 │  │
│  │  execute(srcChain, srcAddr, payload)   ← Axelar GMP callback    │  │
│  │    decode payload selector:                                     │  │
│  │      MSG_REMOTE_MINT_AUTH   → validate + mint fUSD to recipient  │  │
│  │      MSG_REMOTE_MINT_EXEC   → ack (no-op for v1)                │  │
│  │    security: validateContractCall() FIRST (CEI order)           │  │
│  │    replay guard: usedMintAuths[mintAuthId] = true               │  │
│  │    expiry guard: block.timestamp < mintAuth.expiryTimestamp      │  │
│  │    source guard: srcChain == hubChain && srcAddr == hubAddress   │  │
│  │                                                                 │  │
│  │  burnRemoteFusdAndRedeem(amount, destDomain, usdcRecipient)     │  │
│  │    1. burn fUSD from user                                       │  │
│  │    2. CCTP burn USDC from router reserve → Stellar             │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  Interfaces: ICCTP.sol · IAxelarGateway.sol                           │
│  Mocks (test only): MockCCTP.sol · MockAxelarGateway.sol              │
└────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Solana Programs (Spoke)

Planned for phase 2. Same hub-authorized pattern as EVM:

```
Solana remote_router (Anchor/Rust)
  ├── DepositAndBurnUsdc    → CCTP burn to domain 27
  ├── ConsumeGmpMessage     → Axelar-authenticated execute
  │     └── AuthorizeRemoteMint → SPL fUSD mint to recipient
  └── BurnRemoteFusdAndRedeem → SPL fUSD burn + CCTP USDC burn
```

SPL fUSD mint authority is the router PDA, locked to hub-only authorization.

### 6.4 Contract Interaction Map

```
User (Stellar)
    │
    │ deposit_usdc / redeem_local
    ▼
MintRedeemController ──────► VaultAccounting  ────► check_invariant_gs (every call)
    │                               │
    │ mint / burn                   │ GlobalState · ChainState
    ▼                               │ updated atomically
FusdToken (SEP-41)                  │
    │                               │
    │ CCTP burn / receive           │
    ▼                               │
Circle CCTP v2 ◄────────────────────┘
    │
    │ Axelar GMP (RemoteMintAuth)
    ▼
RemoteRouter (EVM/Solana)
    │
    │ mint
    ▼
RemoteFusd (ERC-20 / SPL)
    │
    │ Axelar GMP (RemoteMintExecuted ack)
    ▼
MintRedeemController.confirm_remote_mint_executed()
    │
    ▼
VaultAccounting.confirm_remote_mint_executed()
  (clears pending_mint_auth_6 on ChainState)
```

---

## 7. Cross-Chain Flows

### 7.1 Deposit → Mint fUSD

**Case A: User is on an EVM chain, wants fUSD on EVM**

```
Alice (Base)                 RemoteRouter (Base)          Stellar Hub
    │                               │                          │
    ├─ approve USDC ───────────────►│                          │
    ├─ depositAndBridge(100 USDC) ──►│                          │
    │                               ├─ USDC.transferFrom(Alice)│
    │                               ├─ CCTP burn ─────────────►│ (domain 27)
    │                               │   mintRecipient=hub       │
    │                               │                          │ MessageTransmitter.receiveMessage()
    │                               │                          │ balance_after - balance_before = 100M
    │                               │                          │ VaultAccounting.record_inbound_settlement()
    │                               │                          │ VaultAccounting.authorize_remote_mint()
    │                               │◄──── Axelar GMP ─────────┤
    │                               │  RemoteMintAuth {         │
    │                               │    mintAuthId: 0xABC,     │
    │                               │    to: Alice,             │
    │                               │    amount: 100_000_000,   │
    │                               │    expiry: T+10min        │
    │                               │  }                        │
    │                               │                          │
    │                               ├─ gateway.validateContractCall() ✓
    │                               ├─ usedMintAuths[0xABC] = true
    │                               ├─ fusd.mint(Alice, 100_000_000)
    │◄─ 100 fUSD ───────────────────┤                          │
    │                               ├─ Axelar GMP (ack) ──────►│
    │                               │  RemoteMintExecuted       │
    │                               │                          │ confirm_remote_mint_executed()
    │                               │                          │ pending_mint_auth_6 -= 100M
    │                               │                          │ outstanding_supply_6 += 100M
```

**Case B: User deposits on Stellar, wants fUSD on Stellar**

```
Alice (Stellar)              MintRedeemController         VaultAccounting
    │                               │                          │
    ├─ USDC.approve(controller) ───►│                          │
    ├─ deposit_usdc(100 USDC) ──────►│                          │
    │                               ├─ usdc.transfer(Alice→hub)│
    │                               ├─ record_local_deposit() ─►│
    │                               │                          │ settled_idle += 100M
    │                               │                          │ mint_allowance += 100M
    │                               ├─ mint_liability() ───────►│
    │                               │                          │ total_liabilities += 100M
    │                               │                          │ mint_allowance -= 100M
    │                               │                          │ invariant check ✓
    │                               ├─ fusd.mint(Alice, 100M)  │
    │◄─ 100 fUSD ───────────────────┤                          │
```

### 7.2 Redeem fUSD → USDC

```
Alice (Stellar)              MintRedeemController         VaultAccounting
    │                               │                          │
    ├─ redeem_local(500 fUSD) ──────►│                          │
    │                               ├─ fusd.controller_burn()  │
    │                               ├─ burn_liability() ───────►│
    │                               │                          │ total_liabilities -= 500M
    │                               │                          │ net_out = 500M - fee (1.5M at 0.3%)
    │                               │                          │ settled_idle -= net_out (498.5M)
    │                               │                          │ pending_outbound += net_out
    │                               │                          │ invariant check ✓
    │                               ├─ CCTP burn (498.5M USDC → Alice on Stellar or EVM)
    │                               ├─ mark_outbound_sent() ───►│
    │                               │                          │ pending_outbound -= 498.5M
    │◄─ 498.5 USDC ─────────────────┤                          │ (1.5M fee stays in settled_idle)
```

### 7.3 Remote Mint (Stellar deposit → EVM fUSD)

```
Alice (Stellar)              MintRedeemController    VaultAccounting     RemoteRouter (Base)
    │                               │                     │                     │
    ├─ deposit_usdc(100 USDC) ──────►│                     │                     │
    │                               ├─ record_local_dep.─►│                     │
    │                               │                     │ mint_allowance += 100M
    │                               ├─ authorize_remote_mint(chain=Base, to=AliceEVM, 100M)
    │                               │                     │                     │
    │                               │                     │ pending_mint_auth_6 += 100M
    │                               │                     │ mint_allowance -= 100M
    │                               │──── Axelar GMP ─────────────────────────►│
    │                               │     RemoteMintAuth                        │
    │                               │                     │                     ├─ validate ✓
    │                               │                     │                     ├─ mint(AliceEVM, 100M)
    │                               │◄───────────────────────── Axelar GMP ────┤
    │                               │     RemoteMintExecuted                    │
    │                               │ confirm() ──────────►│                    │
    │                               │                     │ pending_mint -= 100M
    │                               │                     │ outstanding_supply_6 += 100M
```

### 7.4 Strategy Allocation

```
AllocationManager (Stellar)        CCTP          xycLoans / deFindex (Stellar)
        │                            │                       │
        ├─ approve route via governance
        ├─ execute_bridge_route(route_id, route_version, 500M USDC)
        │     checks: route exists · version matches · not expired · cap not exceeded
        │                            │                       │
        │                            │ if same-chain:        │
        │                            │─── USDC transfer ─────►
        │                            │                       │ pool/vault deposit
        │                            │                       │ → yield accumulates
        │                            │                       │
        │◄─ report_strategy_value() ─┤──────────────────────┤
        │   strategy_id, value_6     │                       │
        │   (live, never inflates mint_allowance_6)          │
        ├─ VaultAccounting.report_strategy_value()           │
        │   total_strategy_value_6 = reported value          │
        │   invariant re-checked                             │
```

Blend V1/V2 is not used here — see [`CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md` §8](CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md#8-stellar-strategy-adapters)
for why (Blend V2's backstop was drained in the August 2026 Comet AMM exploit and cannot
be repaired) and for the xycLoans/deFindex adapter design.

---

## 8. Cross-Chain Operations — Real Implementation and Known Gaps

§4.4/§4.5 and §7 describe how CCTP and Axelar GMP work in general and show the
message-level flows. This section states, concretely, which of those code paths are
real today, what they are verified against, and what is not yet done — because the
two facts below are easy to blur together and must not be:

> **Tested against real, verified interfaces ≠ executed on live infrastructure.**
> Everything described below as "real" means the Soroban/Solidity code calls a
> hand-written interface trait that has been checked line-by-line against Circle's
> and Axelar's actual deployed contract source, and is exercised in tests against
> **local mock contracts that correctly implement that same real interface**. None
> of it has yet been executed against live Circle/Axelar **testnet** infrastructure
> in an actual submitted cross-chain transaction — no attestation has been fetched
> from Circle's real Iris API, and no message has been relayed through Axelar's
> real relayer network for this protocol. Separately, `fusd-token`,
> `vault-accounting`, and `mint-redeem-controller` genuinely **are** deployed to
> Stellar testnet with real submitted transactions (full addresses and tx hashes in
> [`docs/POC_GUIDE.md`](POC_GUIDE.md)) — but those transactions exercise only the
> **local** (non-cross-chain) deposit/transfer/redeem/pause flow, not a CCTP/Axelar
> round trip. Do not read "deployed to testnet" as "cross-chain tested" — they are
> independent facts and only the first one is currently true.

### Real code paths (interface-accurate, mock-exercised)

| Function | What it does | Verified against |
|----------|--------------|-------------------|
| `receive_cctp_settlement_v2` | Calls the real `MessageTransmitter.receive_message` interface, then computes credited amount as a **real balance delta** (`balance_after - balance_before`), not a parameter | Circle's deployed `MessageTransmitter` interface |
| `accept_spoke_burn` | Calls the real `TokenMessengerMinter.deposit_for_burn` interface to burn-and-send USDC out to a spoke | Circle's deployed `TokenMessengerMinter` interface |
| `send_remote_mint_auth_gmp` → `pay_axelar_gas` | Pays Axelar gas via the real `GasService.pay_gas` interface **before** calling `Gateway.call_contract` — gas-before-send ordering matches Axelar's own reference integration | Axelar's deployed `Gateway`/`GasService` interfaces |
| `execute_gmp` | Calls `Gateway.validate_message` and only trusts the payload **after** it returns true — CEI-before-trust | Axelar's deployed `Gateway` interface |
| `RemoteRouter.sol` | Inherits Axelar's real `AxelarExecutable` base contract (installed as a real `forge` dependency from `axelarnetwork/axelar-gmp-sdk-solidity`), not a hand-rolled Gateway check | Upstream Axelar GMP SDK source |

### A deliberate interface split on the EVM side, with a concrete reason

`RemoteRouter.sol` gets its Axelar interfaces (`IAxelarGateway`, `IAxelarGasService`,
`AxelarExecutable`) from the real, vendored `axelar-gmp-sdk-solidity` package — but
its CCTP interface (`ICCTP.sol`) is a **hand-written, source-verified interface**,
not a vendored import of Circle's own `evm-cctp-contracts` package, even though that
package is also vendored in this repo (`contracts/evm/lib/evm-cctp-contracts`).
This is not an inconsistency: Circle's real CCTP contracts (`TokenMessenger.sol`,
`MessageTransmitter.sol`, `TokenMinter.sol`) are hard-pinned to exactly
`pragma solidity 0.7.6`, which has zero version overlap with this project's
`pragma solidity ^0.8.24` — a direct `import` of them fails to compile
(`No solc version exists that matches the version requirement: =0.7.6`), confirmed
by an actual attempted compile against this project's Foundry config. `ICCTP.sol`
is the correct, justified workaround: a hand-written interface, checked line-by-line
against the real deployed `TokenMessengerV2.sol` source (see the file's own header
comment, which also documents a genuine deploy-breaking bug this verification caught
— CCTP v2's `depositForBurnWithHook` returns nothing, unlike CCTP v1's `uint64 nonce`
return value an earlier draft had assumed).

### Known, documented gaps (residual risk, not silently omitted)

- **`receive_cctp_settlement_v2` does not cross-check the CCTP message's
  `source_sender` against the registered spoke's `ChainState.remote_router` for
  that chain.** The parameter is accepted and threaded through to
  `authorize_remote_mint`/event emission, but nothing currently asserts it matches
  the allowlisted router address for `source_domain`. This validation is not yet
  implemented — the original, simpler `receive_cctp_settlement` function's own code
  comment already flags this as a production TODO (`// TODO production: validate
  source_sender against ChainState.remote_router`), and it remains open in the newer
  `receive_cctp_settlement_v2` function too.
- **`register_strategy` (§12) validates an adapter's asset only at registration
  time**, with no on-chain re-validation if that adapter's own governance later
  repoints its configuration elsewhere — see §12 for the full discussion.
- An older `receive_cctp_settlement` function (which trusts a caller-supplied
  `mock_net_received_6` rather than a real balance delta) still exists in
  `mint-redeem-controller` for backward compatibility with existing mock-based
  tests and call sites. It is **not** the current recommended path — new
  integration work should use `receive_cctp_settlement_v2`.

---

## 9. Governance and Roles

**Status today: Planned, Not Started as a deployed system.** Every contract in this
codebase (`fusd-token`, `vault-accounting`, `mint-redeem-controller`, `vault-factory`,
`vault-share-token`, `vault-share-controller`, `allocation-manager`, every strategy
adapter) uses a **flat, single-admin-per-contract model** today: `assert!(*caller ==
admin)` followed by `caller.require_auth()`, repeated independently in each contract
(see e.g. `vault-factory::auth_admin`, `vault-accounting::auth_admin`,
`vault-share-token::auth_admin`). There is **no deployed `RoleRegistry` contract, no
deployed `Timelock` contract, and no deployed `GovernanceController` contract**
anywhere in this repository. `mint-redeem-controller::manager_set_fees` contains its
own code comment marking this explicitly: `// In production: verify manager role
against RoleRegistry.` — a currently-open production TODO, not yet built.

The diagram and role table below describe the **target governance design** this
codebase intends to grow into — multi-role, timelocked, with a dedicated guardian
fast-path — kept here because it is useful as an intended architecture, not because
any of it exists on-chain today. Treat every box below as **Planned, Not Started**
unless this document says otherwise.

```
                  ┌──────────────────────────────────────────────────────┐
                  │  GovernanceController  (Soroban) — TARGET, NOT BUILT │
                  │                                                      │
                  │  Timelock delays:                                    │
                  │    Standard      48 h  (~138,240 ledgers)            │
                  │    RiskReducing  0-6 h (including emergency unpause) │
                  │    Immediate     0     (guardian pause / exit)       │
                  └────────────────────────────┬─────────────────────────┘
                                               │
                 ┌─────────────────────────────┼──────────────────────────┐
                 │                             │                          │
         ┌───────▼────────┐          ┌─────────▼────────┐      ┌─────────▼──────┐
         │   Timelock     │          │    Guardian       │      │    Manager     │
         │                │          │                   │      │                │
         │ add chains     │          │ emergency pause   │      │ set fee rates  │
         │ upgrade code   │          │ emergency exit    │      │ pause strategy │
         │ raise caps     │          │ self-revoke       │      │ select whitel. │
         │ register strat │          │ (within ~1h)      │      │ strategies     │
         └───────┬────────┘          └───────────────────┘      └────────────────┘
                 │
         ┌───────▼────────┐
         │    Trader /    │
         │    Alloc Op    │
         │                │
         │ execute bridge │
         │ routes (within │
         │ approved caps) │
         │ run strategies │
         └────────────────┘
```

**What each role is intended to never do, once built:**

| Role | Hard limits (target design) |
|------|------------|
| Guardian | Cannot mint, raise caps, upgrade, or add chains — even during incident |
| Manager | Cannot set fee_recipient, add strategies, mint, or alter liabilities |
| Trader | Cannot register routes/guards, change caps/reserves, or create mint allowance |
| CCTP Relayer | Cannot alter amount or recipient of the CCTP message. Implemented today as a single admin-appointed address (`MintRedeemController.set_relayer`) — this bounds *who* can submit a settlement. The recommended path, `receive_cctp_settlement_v2`, now computes the credited amount as a real balance delta against the real `MessageTransmitter.receive_message` interface (see §8) rather than trusting a caller-supplied figure, closing the amount-injection gap the original `receive_cctp_settlement` function still has. The remaining open gap on both functions is that `source_sender` is not yet cross-checked against `ChainState.remote_router` (§8) |
| Axelar Relayer | Gateway verification is the security boundary; relayer is operational only |

**What exists today, concretely**: a per-contract `Admin` address, checked and
authorized independently by each contract; an `allocator`/`controller`/`relayer`
single-address role on specific contracts (`vault-accounting::auth_allocator`,
`mint-redeem-controller::auth_relayer`, etc.), each likewise a flat address
comparison plus `require_auth()`. No role is timelocked. No role is enforced by a
shared registry contract — every contract's admin is set independently at that
contract's own `initialize` call and can differ from every other contract's admin.

---

## 10. Strategy Adapters

**Status: Implemented & Tested** (unit-level, all three adapters); `xycloans-adapter`
and `defindex-adapter` are also **Real-Testnet-Deployed** (deployed to Stellar
testnet 2026-09-02, per [`docs/POC_GUIDE.md`](POC_GUIDE.md) — not necessarily
executed against the live xycLoans/deFindex pools, only deployed). `blend-adapter`
is **retained source-only, deliberately inert** — see below.

### A shared, reusable adapter interface

All three strategy adapters — `xycloans-adapter`, `defindex-adapter`, and
`blend-adapter` — implement the same `StrategyAdapterInterface`
(`allocation-manager/src/lib.rs`):

```rust
pub trait StrategyAdapterInterface {
    fn asset(e: Env) -> Address;
    fn deposit(e: Env, caller: Address, amount_6: i128, min_shares: i128);
    fn withdraw(e: Env, caller: Address, amount_6: i128, min_out_6: i128) -> i128;
    fn withdraw_all(e: Env, caller: Address, min_out_6: i128) -> i128;
    fn emergency_exit(e: Env, caller: Address, min_out_6: i128) -> i128;
    fn value_usdc_6(e: Env) -> i128;
    fn sweep(e: Env, caller: Address, to: Address, amount_6: i128);
}
```

This is what makes the adapter layer genuinely reusable for a new venue: adding a
fourth lending/DEX venue means writing one new crate against this interface, not
touching `allocation-manager` or `vault-accounting` at all. `AllocationManager`'s
own test suite exercises this via a `MockAdapter` that implements the identical
trait, confirming the orchestration layer only ever depends on the interface, never
on any one adapter's internals.

### Blend adapter: retained, not active

`blend-adapter` is kept in the workspace as source and compiles, but is
**deliberately inert** — its own `initialize` requires an explicit
`deprecation_acknowledged: true` config flag before it will even construct, with a
panic message naming the reason: Blend V2's backstop was drained in the August 2026
Comet AMM exploit and cannot be repaired. This is "retained, not active," not a
supported route — do not register a `blend-adapter` instance against live funds.
`xycloans-adapter` and `defindex-adapter` are the active strategy adapters; see
§7.4 for the allocation flow.

### Residual risk: registration-time-only asset validation

`AllocationManager::register_strategy` validates an adapter's configured asset
against the hub's actual USDC SAC **only at registration time** — it calls
`adapter.asset()` once, at the moment `register_strategy` runs, and asserts it
equals `hub_usdc`. There is **no on-chain re-validation** afterward. If that
adapter's own governance later repoints its own configuration to a different
underlying venue or asset, nothing in `allocation-manager` or `vault-accounting`
would detect the drift automatically — the next `report_strategy_value` call would
simply be trusted. This is a **governance-trust assumption inherent to the current
design, not a bug**: the adapter's own admin is trusted not to redirect it after
registration. It is a residual risk, stated here rather than left implicit; see
§14 for the operational mitigation (`set_strategy_flags`/`deposit_enabled`) and the
re-qualification process this implies.

---

## 11. dApp Architecture (Target Design)

**Status: Planned, Not Started.** Nothing in this section exists as code in this
repository today — no `apps/` directory, no Next.js project, no Node.js backend.
It is kept here as the intended frontend/backend architecture for when that work
begins; see §12 for the current, honest state of developer-facing infrastructure
(`packages/sdk`).

### 11.1 Frontend Stack

```
┌────────────────────────────────────────────────────────────────────────────┐
│  apps/web/  (Next.js · TypeScript · TanStack Query)                        │
│                                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  ROUTES                                                             │  │
│  │  /mint       /redeem      /stake      /portfolio                    │  │
│  │  /proof      /governance                                            │  │
│  └────────────────────────────────┬────────────────────────────────────┘  │
│                                   │                                        │
│  ┌────────────────────────────────▼────────────────────────────────────┐  │
│  │  COMPONENTS                                                         │  │
│  │  ChainSelector        which chain to deposit from / receive to      │  │
│  │  RouteQuote           shows fee, slippage, estimated CCTP time      │  │
│  │  TransactionTimeline  live status: CCTP pending → GMP → minted      │  │
│  │  WalletSwitcher       manages EVM + Stellar + Solana sessions       │  │
│  │  LiquidityWarning     shows if redemption will exceed daily limit   │  │
│  │  ProofOfBacking       on-chain backed supply attestation            │  │
│  └────────────────────────────────┬────────────────────────────────────┘  │
│                                   │                                        │
│  ┌────────────────────────────────▼────────────────────────────────────┐  │
│  │  CLIENT LIBS                                                        │  │
│  │  evmClient       wagmi + viem, RainbowKit                           │  │
│  │  stellarClient   Stellar SDK, Freighter/Lobstr wallet              │  │
│  │  solanaClient    @solana/web3.js, Wallet Adapter                    │  │
│  │  cctpStatus      polls Circle Iris API for attestation status       │  │
│  │  axelarStatus    polls Axelar API for GMP delivery status           │  │
│  │  amountConversion 6-dec / 7-dec conversion, fee math               │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────┘
```

**Multi-wallet session model:**

The dApp can hold sessions for up to three runtimes simultaneously. This is required
when a user deposits USDC from Base (EVM session) but wants fUSD on Stellar (Stellar session).

```ts
type WalletSession =
  | { runtime: "evm";     chainId: number;  address: `0x${string}` }
  | { runtime: "stellar"; publicKey: string; contractAddress?: string }
  | { runtime: "solana";  publicKey: string }

interface AppSession {
  source: WalletSession
  destination: WalletSession
}
```

### 11.2 Backend and Indexer

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Backend / Indexer  (Node.js · TypeScript · PostgreSQL)                    │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │  CCTP Relayer Service                                                │ │
│  │    polls Circle Iris API for pending attestations                    │ │
│  │    submits receiveMessage() to destination chain                     │ │
│  │    writes tx hash + status to DB                                     │ │
│  └──────────────────────────┬───────────────────────────────────────────┘ │
│                             │                                              │
│  ┌──────────────────────────▼───────────────────────────────────────────┐ │
│  │  Axelar GMP Monitor                                                  │ │
│  │    tracks RemoteMintAuth delivery status via Axelar Scan API         │ │
│  │    tracks RemoteMintExecuted ack delivery                            │ │
│  │    triggers force_reconcile_mint_auth if ack never arrives           │ │
│  └──────────────────────────┬───────────────────────────────────────────┘ │
│                             │                                              │
│  ┌──────────────────────────▼───────────────────────────────────────────┐ │
│  │  Stellar Event Indexer                                               │ │
│  │    subscribes to Stellar contract events via Horizon or Soroban RPC  │ │
│  │    indexes: DepositLocal · DepositRemoteSettled · MintLiab           │ │
│  │             RedeemLocal · CctpMessageConsumed · GmpMessageConsumed   │ │
│  │             StrategyValueReported · InvariantChecked                 │ │
│  └──────────────────────────┬───────────────────────────────────────────┘ │
│                             │                                              │
│  ┌──────────────────────────▼───────────────────────────────────────────┐ │
│  │  Proof-of-Backing API                                                │ │
│  │    reads VaultAccounting.global_state() on-chain                     │ │
│  │    anchors snapshot to Stellar ledger hash                           │ │
│  │    serves /api/v1/proof endpoint to frontend                         │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────┘
```

### 11.3 Transaction State Machine

Every cross-chain operation produces a status record that the dApp polls and displays.

```
quote_created
      │
      ▼
source_approval_required ────(auto-approve)───►
      │                                         │
      ▼                                         ▼
source_tx_pending_signature ──────────► source_tx_submitted
                                               │
                                               ▼
                                       source_tx_confirmed
                                               │
                              ┌────────────────┴──────────────────┐
                              │ EVM/Solana deposit                 │ Stellar deposit
                              ▼                                    ▼
                    cctp_attestation_pending             stellar_accounting_confirmed
                              │                                    │
                              ▼                                    │
                    cctp_attestation_ready                         │
                              │                                    │
                              ▼                                    │
                    destination_receive_submitted                  │
                              │                                    │
                              ▼                                    │
                    stellar_accounting_confirmed ◄─────────────────┘
                              │
                     ┌────────┴─────────┐
                     │ local fUSD       │ remote fUSD
                     ▼                  ▼
                 completed         gmp_ack_pending
                                        │
                                        ▼
                                 remote_mint_pending
                                        │
                                        ▼
                                    completed
                              (or failed_recoverable
                               → user claim required)
```

---

## 12. Developer Infrastructure

**Status: Planned, Not Started.** No indexer, SDK, or public API exist today. A
`packages/sdk` directory exists in this repository (`packages/sdk/src/`), but it is
currently **empty** — no package manifest, no published interface, no code.

The intended scope, once built, mirrors §11's target backend:

- **Vault discovery** — enumerate vaults deployed by `vault-factory`
  (`list_vaults`/`vault`/`vault_count` already exist on-chain and are readable
  today without an SDK, via direct contract calls; the SDK's job would be to wrap
  that in a typed client).
- **Ownership reads** — balances and NAV for both the fUSD peg (§6) and NAV-per-share
  vaults (§5.2), including the proportional-ownership math in §5.2 so a consumer does
  not have to reimplement the mint/burn formulas client-side.
- **CCTP/GMP operation-status tracking** — correlating a user-initiated deposit or
  redemption with its CCTP attestation state and Axelar GMP delivery state, the
  same status-tracking role §11.3's transaction state machine describes for the
  (also not-yet-built) dApp.

None of this should be read as implemented. The only thing that exists today under
`packages/` is the empty directory itself.

---

## 13. Security and Production Deployment

### 13.1 Security Properties

| Property | Mechanism | Where enforced |
|----------|-----------|---------------|
| No relayer-injectable amount | Balance delta, not param | `MintRedeemController.receive_cctp_settlement_v2()` (the original `receive_cctp_settlement()` still trusts a caller-supplied mock amount — see §8) |
| Mint auth replay protection | `consumed_hashes` set (Persistent, 5yr TTL) | `VaultAccounting` + EVM `usedMintAuths` map |
| Expired mint auth rejection | `block.timestamp < expiryTimestamp` | EVM `RemoteRouter.execute()` |
| Unknown hub rejection | `srcChain == hubChain && srcAddr == hubAddr` | EVM `RemoteRouter.execute()` |
| Unvalidated GMP rejection | `validateContractCall()` must return true FIRST | EVM `RemoteRouter.execute()` (CEI order, now via the real inherited `AxelarExecutable` — see §8) |
| Collateral release race guard | `panic if pending_mint_auth_6 > 0` | `VaultAccounting.record_spoke_collateral_released()` |
| No double-mint on fast credit | `pending_fast_credit -= amount` (no allowance increase) | `VaultAccounting.finalize_fast_credit()` |
| Stuck ack recovery | `force_reconcile_mint_auth` after timeout | `VaultAccounting` (governance callable after `mint_auth_ack_timeout_ledgers`) |
| Fee recipient separation | `manager_set_fees` only accepts rate fields | `MintRedeemController` |
| Fee version guard | caller passes `min_fee_version`; reverts if stale | `MintRedeemController` |
| Solvency invariant | `check_invariant_gs` panics on breach | Every `VaultAccounting` mutation (one instance per vault — §5.3.2) |
| Route version binding | `route.version == caller_version` | `AllocationManager.execute_bridge_route()` |
| Floor-only share redemption | `burn_for_withdrawal` floors, never rounds up | `vault-share-token` (§5.2) |
| Admin/controller dual check | Address equality check AND `require_auth()`, both layers | Every `auth_admin`/`auth_controller`/`auth_allocator`/`auth_relayer` helper in every contract |

### 13.2 Trust Boundaries

Every privileged call in this codebase is gated by **two independent layers**,
consistently, across every contract: (1) an application-level check that the
caller address equals the stored role address (`assert!(*caller == admin)` or
equivalent), and (2) Soroban's own `caller.require_auth()`, which cryptographically
requires that address to have actually authorized this invocation. Neither layer
alone is sufficient — an address match without `require_auth()` would let anyone
pass in that address as a parameter; `require_auth()` alone without the stored-role
check would authenticate *a* caller but not verify they hold *the* privileged role.
This pattern is applied uniformly: `vault-factory::auth_admin`,
`vault-accounting::auth_admin`/`auth_controller`/`auth_allocator`,
`vault-share-token::auth_admin`/`auth_controller`,
`mint-redeem-controller::auth_admin`/`auth_allocator`/`auth_relayer`, and every
strategy adapter's own admin/operator checks all follow the identical two-layer
shape.

### 13.3 Threat Modeling Status

**No formal STRIDE (or equivalent) threat-modeling document exists.** Security
reasoning today lives informally in code comments and test names, tagged with
internal identifiers referenced throughout this codebase and in
[`docs/POC_GUIDE.md`](POC_GUIDE.md): `CC-CRIT-1` (balance-delta CCTP amount),
`CC-HIGH-1`–`3` (route version binding, fee version guard, collateral release
guard), `CC-MED-1`–`2` (fast-credit double-mint guard, stuck-ack recovery), and
`CRIT-1` (manager/fee-recipient authority separation). This is real, substantive
security reasoning — but it is ad hoc, distributed across the codebase rather than
collected into a standalone risk register, and has not been organized into a
formal threat model.

### 13.4 Mainnet and Production Status

**Nothing in this repository is deployed to mainnet, and no mainnet cross-chain
transfer or mainnet strategy activation has occurred.** Everything mainnet-related
— mainnet vault/governance deployment, mainnet cross-chain transfers, mainnet yield
strategy activation, and a public mainnet application — is target/future work, not
current state. The only real deployments that exist today are the Stellar
**testnet** deployments of `fusd-token`, `vault-accounting`, and
`mint-redeem-controller` documented in [`docs/POC_GUIDE.md`](POC_GUIDE.md), plus the
`xycloans-adapter`/`defindex-adapter` testnet deployments noted in §10 — all
testnet, all exercising local (non-cross-chain) flows only, per §8's distinction.

---

## 14. Maintenance and Release Policy

This section is the maintenance policy for this repository, written for long-term
open-source maintenance of financial infrastructure. It covers contract maintenance
and cross-chain compatibility maintenance — the two kinds of maintenance this
repository actually has code for today. Developer-tooling maintenance (SDK/CLI/API/
docs) and operational maintenance (indexers/keepers/monitoring/relayers) are listed
for completeness but are **target scope** — see §11–§12 — since there is no shipped
tooling or operational infrastructure to maintain yet.

### Scope split

| Maintenance area | Covers | Status |
|---|---|---|
| Contract maintenance | Soroban accounting, custody, ownership, governance, strategy adapters | Exists — this is the bulk of this repository |
| Cross-chain compatibility maintenance | CCTP/Axelar interfaces, EVM routers | Exists — see below |
| Developer tooling maintenance | SDK/CLI/API/docs | Target scope only (§12) — nothing to maintain yet |
| Operational maintenance | Indexers/keepers/monitoring/relayers | Target scope only (§11) — nothing to maintain yet |
| Security maintenance | Vulnerability handling, remediation, release qualification | Exists in practice (see below); not formalized as a standalone document (§13.3) |

### Stellar/Soroban compatibility

Track Stellar protocol upgrades, Soroban SDK releases, Rust toolchain changes, and
storage TTL/archival behavior. `soroban-sdk` is currently pinned at `29.0.1`,
workspace-wide, in the root `Cargo.toml`.

**This pin was deliberately chosen to match Mainnet, not the newest publish —
verified 2026-11-28:** `crates.io` reports `30.0.0` as the latest published
`soroban-sdk` release, but Stellar's own
[software-versions page](https://developers.stellar.org/docs/networks/software-versions)
lists **Protocol 30 on Mainnet (since 2026-11-23) running Smart Contract Rust SDK
`29.0.1`**, with Testnet ahead of Mainnet on the `30.0.0-rc.1` SDK (a release
candidate, not yet a full stable release). `29.0.1` is the conservative,
"match-production" choice: building against the exact SDK version the live network
actually runs avoids both the staleness of an old pin and the risk of a
days-old release the surrounding tool/dependency ecosystem hasn't caught up to yet.
This replaces a prior `21.7.1` pin that had drifted roughly eight to nine major
releases behind Mainnet by late 2026. The bump itself compiled and passed this
workspace's own test suite (`cargo test --workspace`: 167/167, unchanged) with zero
required source changes — every affected call site was merely *deprecated*, not
broken — but it did surface two concrete build-process changes, one of which was
worth fixing properly rather than leaving as a warning:

1. **The deploy-target build command changed.** A bare
   `cargo build --target wasm32v1-none --release` now hard-fails under `29.0.1`
   (`error: soroban-sdk requires stellar-cli v25.2.0+ to build a contract` — the
   SDK's build script now requires the `stellar` CLI wrapper's build-metadata env
   vars). `stellar contract build --optimize` is the current correct command (see
   §4.1) — this is exactly the kind of gap `cargo test` cannot surface, since tests
   run natively rather than through this build path, confirmed by actually hitting
   the failure rather than assumed.
2. **`vault-factory`'s deployer call migrated off a deprecated API.**
   `Deployer::deploy(wasm_hash)` is deprecated in `29.0.1` in favor of
   `deploy_contract(ContractExecutable::Wasm(wasm_hash), constructor_args)`; since
   none of the four contracts `vault-factory` deploys defines a `#[contract]`
   constructor (each is wired via a separate, explicit `initialize()` call, as §5.1
   describes), `()` is the correct no-op `constructor_args` value — behaviorally
   identical to the old call, confirmed by the full test suite passing unchanged
   after the migration.

**Known, deliberately deferred follow-up**: `Events::publish(topics, data)` — used
throughout every contract in this workspace for event emission — is also deprecated
under `29.0.1` in favor of defining `#[contractevent]`-annotated event types, but
remains fully functional (a warning, not an error). Migrating ~40 call sites across
all 10 crates to the new event-type pattern was judged out of scope for an SDK
version bump specifically (a cosmetic, non-breaking warning, not a correctness or
compatibility issue) — tracked here as a known item for a future, dedicated pass
rather than silently left undocumented.

This pin was also reconsidered against Axelar's own Soroban crates (previously
found, as of the `21.7.1` pin, to require `soroban-sdk ^25.3.1` — standard Cargo
semver, so `>=25.3.1, <26.0.0`). `29.0.1` falls **outside** that range, so it does
not satisfy Axelar's old stated requirement either — Axelar's crate has almost
certainly moved its own requirement forward again since that finding, given how
fast this SDK has moved, but **this repository has not re-verified what Axelar's
current crate actually requires**, and should check that before switching off the
hand-written `contractclient` interface traits this repository currently uses
instead of depending on Axelar's Soroban crates directly. Historical releases should remain
reproducible against whichever version they were built with; this repository does
not commit to automatically upgrading pinned dependencies going forward, and any
future bump should be a deliberate, reviewed decision — exactly as this one was.

### Circle CCTP maintenance

Track supported CCTP versions, `TokenMessenger`/`MessageTransmitter` deployments,
domain configuration, Iris attestation API changes, fee semantics, and finality
thresholds. A Circle-side integration change (a new contract version, a domain
reassignment, an attestation API change) should be reviewed before the
corresponding route stays enabled — this repository's CCTP interfaces are
hand-verified against a specific snapshot of Circle's deployed source (§8), and
Circle shipping a new version does not automatically make this repository's
interfaces correct against it.

### Axelar maintenance

Track Gateway/GasService versions, message encoding compatibility, replay
protection, and gas configuration. Axelar's Stellar **testnet** chain-name/chain-id
has already changed format once in Axelar's own testnet configuration — a network
reset of this kind means testnet deployment identities (chain names, gateway
addresses) must be **revalidated after a reset**, not assumed stable indefinitely.
Do not treat an old wiring manifest as still valid without rechecking it against
Axelar's current published testnet config.

### Strategy adapter maintenance

Track approved provider versions and underlying exposure per adapter. The
registration-time-only asset-validation gap documented in §10 is the specific
venue-drift risk this maintenance process exists to catch procedurally, since the
contracts do not catch it automatically. The operational lever already built for
this is `AllocationManager::set_strategy_flags`'s `deposit_enabled` field: disabling
new deposits into an adapter pending re-qualification does not require a contract
upgrade, only a governance call — use it the moment a venue's underlying exposure
is in question, before investigating further.

### Financial accounting maintenance

Any change to accounting or ownership logic (`vault-accounting`,
`vault-share-token`, `vault-share-controller`, `fusd-token`,
`mint-redeem-controller`) requires regression tests against: vault custody, share
supply, investor equity, pending obligations (`pending_outbound_usdc_6`,
`pending_mint_auth_6`, `pending_fast_credit_6`), and cross-chain replay protection.
No upgrade may silently redefine existing investor claims or release reserved
funds — a change that would alter what a currently-outstanding share or liability
is worth needs to be treated as a breaking change to investor-facing semantics, not
a routine upgrade.

### Licensing status

No root `LICENSE` file exists today. No license field is declared in the Rust
workspace `Cargo.toml` or any individual crate's manifest. The EVM `.sol` files
individually carry `SPDX-License-Identifier: MIT` headers, but there is no root
license grant backing them. Every vendored dependency actually present in this
repository is permissively licensed: `axelar-gmp-sdk-solidity` (MIT),
`evm-cctp-contracts` (Apache-2.0), OpenZeppelin (MIT), `forge-std` (dual
MIT/Apache-2.0), and `soroban-sdk` (Apache-2.0) — all compatible with either an
MIT or an Apache-2.0 root choice. **MIT and Apache-2.0 are the two viable candidate
licenses; the actual choice is a decision for this project's rights holders and has
not yet been made.** No `LICENSE` file should be added without that explicit
authorization. See [`README.md`](../README.md) §11 for the same statement in the
repository's top-level overview.

Separately, a real `cargo audit` finding to track, not a problem this document
fixes: one transitive advisory, `RUSTSEC-2026-0387` in `crypto-bigint` (pulled in
via `soroban-sdk`, not a first-party dependency choice), plus two maintenance
warnings (`paste` unmaintained, `spin` yanked). Track these via `cargo audit` on a
regular cadence; a transitive advisory through a pinned upstream SDK is exactly the
kind of thing the Stellar/Soroban-compatibility review above should catch before it
becomes a surprise.

### Release management

Treat each of the following as an independent step with a different risk level —
completing one does not imply the next has happened:

1. Source merge
2. Versioned release
3. Reproducible contract build — `stellar contract build --optimize` (§4.1)
4. Deployment manifest (recorded addresses/hashes)
5. Actual contract deployment — real, for three Stellar contracts and two strategy
   adapters today, per [`docs/POC_GUIDE.md`](POC_GUIDE.md) and §10/§13.4
6. Strategy qualification — an adapter actually approved for live allocation
7. Cross-chain route qualification — a CCTP/Axelar route actually exercised
   end-to-end, which per §8 has not happened yet for any route
8. SDK publication (future — §12)
9. Mainnet activation (future — §13.4)

Do not describe an artifact as independently attested or verified beyond what
[`docs/POC_GUIDE.md`](POC_GUIDE.md)'s own testnet deployment records actually show.

### Security vulnerability handling

A practical flow this repository follows in spirit even without a formal document:
report → triage → remediate → regression-test → release, prioritizing risks that
involve investor funds, custody, double-issuance, or replay — the same categories
the informal `CC-CRIT`/`CC-HIGH`/`CC-MED` tags in §13.3 already track. Any fix
touching accounting, custody, or authorization should go through the regression
testing described above under "Financial accounting maintenance" before release,
regardless of how the issue was found.

### Contribution guidance

Run `cargo test --workspace` for Soroban contract changes and `forge test` (from
`contracts/evm/`) for EVM changes before proposing any change. Anything touching
custody, authorization, or accounting — any `auth_*` helper, any `GlobalState`
mutation, any mint/burn path, any strategy adapter's transfer path — should receive
stronger review than a documentation or test-only change, given what this document
exists to protect.

---

## 15. Deliverable Traceability

Status data below reflects direct code and test inspection as of 2026-11-15, and is
not altered by this document — it names, for each deliverable, the section of this
document where the corresponding implementation (or honest gap) is described.

| ID | Description | Status | Evidence | Section |
|----|--------------|--------|----------|---------|
| D1.1 | Vault Factory | Implemented & Tested | `vault-factory::create_vault` | §5.1 [Independent Vault Factory](#51-independent-vault-factory) |
| D1.2 | Per-vault accounting/asset protection | Implemented & Tested | `vault-accounting::check_invariant_gs`, structural per-vault isolation | §5.3.2 [Per-Vault Financial Accounting](#532-per-vault-financial-accounting-nav-vaults) |
| D1.3 | Ownership, shares, redemption | Implemented & Tested | `vault-share-token`, `vault-share-controller` | §5.2 [Ownership and Redemption](#52-ownership-and-redemption--nav-per-share-model) |
| D1.4 | Base-to-Stellar CCTP | Implemented & Tested against interface-accurate mocks; not yet executed on live testnet | `receive_cctp_settlement_v2` | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D1.5 | Stellar USDC settlement/crediting | Implemented & Tested | `record_inbound_settlement`, replay-guarded | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D1.6 | Axelar confirmation/ack | Implemented & Tested against interface-accurate mocks; EVM side uses real upstream `AxelarExecutable` | `send_remote_mint_auth_gmp`/`execute_gmp`, `RemoteRouter.sol` | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D1.7 | Cross-chain tracking/recovery | Mock-Based Prototype; retry/remint path currently unreachable from the real synchronous CCTP send (kept as forward-compatible plumbing) | `force_reconcile_mint_auth` | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D1.8 | End-to-end Testnet infrastructure | Partial: 3 Stellar contracts genuinely deployed+transacted on testnet (local flow only); no EVM spoke deployment or cross-chain round trip executed yet | `docs/POC_GUIDE.md` deployment records | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D2.1 | Governance, roles, timelocks | Planned, Not Started | flat single-admin model only; no RoleRegistry/Timelock contract exists | §9 [Governance and Roles](#9-governance-and-roles) |
| D2.2 | Strategy allocation/risk controls | Implemented & Tested | `allocation-manager`, debt ceilings, per-epoch yield cap | §10 [Strategy Adapters](#10-strategy-adapters) |
| D2.3 | Reusable strategy adapter framework | Implemented & Tested | shared `StrategyAdapterInterface` across 3 adapters | §10 [Strategy Adapters](#10-strategy-adapters) |
| D2.4 | Stellar yield strategy integration | Implemented & Tested (unit); `xycloans-adapter`/`defindex-adapter` also deployed to Stellar testnet (not necessarily executed) | `xycloans-adapter`, `defindex-adapter` | §10 [Strategy Adapters](#10-strategy-adapters) |
| D2.5 | Cross-chain CCTP withdrawals | Implemented & Tested against interface-accurate mocks | `accept_spoke_burn` | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D2.6 | Ethereum and Arbitrum integration | Depends on External Infrastructure / Planned: router is chain-agnostic by construction, no deployed instance on either network | `RemoteRouter.sol` | §8 [Cross-Chain Operations](#8-cross-chain-operations--real-implementation-and-known-gaps) |
| D2.7 | Cross-chain indexer and monitoring | Planned, Not Started | — | §12 [Developer Infrastructure](#12-developer-infrastructure) |
| D2.8 | Vault management application | Planned, Not Started | — | §12 [Developer Infrastructure](#12-developer-infrastructure) |
| D2.9 | STRIDE threat modeling | Planned, Not Started as a formal artifact (informal security reasoning exists in code) | `CC-CRIT-1`/`CC-HIGH-1-3`/`CC-MED-1-2`/`CRIT-1` tags | §13.3 [Threat Modeling Status](#13-security-and-production-deployment) |
| D3.1 | Mainnet vault/governance deployment | Planned, Not Started | — | §13.4 [Security and Production Deployment](#13-security-and-production-deployment) |
| D3.2 | Mainnet cross-chain transfers | Planned, Not Started | — | §13.4 [Security and Production Deployment](#13-security-and-production-deployment) |
| D3.3 | Mainnet yield strategy activation | Planned, Not Started | — | §13.4 [Security and Production Deployment](#13-security-and-production-deployment) |
| D3.4 | Public TypeScript SDK | Planned, Not Started (`packages/sdk` exists, empty) | — | §12 [Developer Infrastructure](#12-developer-infrastructure) |
| D3.5 | Cross-chain SDK/operation tracking | Planned, Not Started | — | §12 [Developer Infrastructure](#12-developer-infrastructure) |
| D3.6 | Public accounting API | Planned, Not Started | — | §12 [Developer Infrastructure](#12-developer-infrastructure) |
| D3.7 | Mainnet application + open-source release | Planned, Not Started | — | §13.4 [Security and Production Deployment](#13-security-and-production-deployment) |

---

## Repository Layout

```
frgmnt_stellar/
├── contracts/
│   ├── soroban/
│   │   ├── fusd-token/              SEP-41 fUSD token on Stellar (fixed 1:1 peg)
│   │   │   └── src/lib.rs
│   │   ├── vault-accounting/        Canonical per-vault accounting state machine
│   │   │   └── src/lib.rs
│   │   ├── mint-redeem-controller/  fUSD peg user entry point
│   │   │   └── src/lib.rs
│   │   ├── vault-factory/           Deploys+wires a fresh vault's 4 contracts (§5.1)
│   │   │   └── src/lib.rs
│   │   ├── vault-share-token/       NAV-per-share ownership token (§5.2)
│   │   │   └── src/lib.rs
│   │   ├── vault-share-controller/  NAV-per-share vault user entry point (§5.2)
│   │   │   └── src/lib.rs
│   │   ├── allocation-manager/      Strategy orchestration (idle USDC <-> adapters)
│   │   │   └── src/lib.rs
│   │   ├── xycloans-adapter/        Active adapter — Real-Testnet-Deployed (§10)
│   │   │   └── src/lib.rs
│   │   ├── defindex-adapter/        Active adapter — Real-Testnet-Deployed (§10)
│   │   │   └── src/lib.rs
│   │   └── blend-adapter/           Retained, not active — deprecation-gated (§10)
│   │       └── src/lib.rs
│   └── evm/
│       ├── lib/                     Vendored: axelar-gmp-sdk-solidity, evm-cctp-contracts,
│       │                            OpenZeppelin, forge-std (git submodules)
│       ├── src/
│       │   ├── RemoteFusd.sol       ERC-20 fUSD
│       │   ├── RemoteRouter.sol     EVM spoke router (inherits real AxelarExecutable)
│       │   ├── interfaces/          ICCTP.sol (hand-written, source-verified — §8)
│       │   └── mocks/               MockCCTP.sol · MockAxelarGateway.sol
│       └── test/
│           └── CrossChainFlow.t.sol Foundry integration tests
├── packages/
│   └── sdk/                         Empty — target scope only (§12)
├── docs/
│   ├── ARCHITECTURE.md              ← this document
│   ├── CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md   full contract spec
│   └── POC_GUIDE.md                 testnet deployment + demo txs
└── Cargo.toml                       Rust workspace (soroban-sdk pinned 29.0.1 — §14)
```
