# Frgmnt — Cross-Chain Asset-Management Infrastructure on Stellar

Frgmnt builds developer infrastructure for cross-chain, vault-based asset management,
with **Stellar as the canonical accounting hub** and EVM chains as external liquidity
sources and supported execution environments.

This repository is Frgmnt's Stellar-centered body of work. It does not depend on, nor
does it duplicate, any other Frgmnt codebase.

---

## 1. Project Overview

Frgmnt's work on this problem has moved through three stages:

1. **Base (EVM), already shipped, separate codebase.** Frgmnt built and launched
   asset-management products on Base — **fUSD**, a collateral-backed stablecoin, and
   **sfUSD**, its yield-bearing staking counterpart — to validate investment-strategy
   and financial-operations design in a live EVM environment. That work lives in its
   own repository and is out of scope here.
2. **This repository, Stellar-centered proof of concept.** An fUSD-style
   single-stablecoin hub-and-spoke system: a Soroban accounting hub on Stellar, EVM
   spoke contracts, USDC settlement via Circle's CCTP v2, and cross-chain
   authorization via Axelar GMP. This PoC exists to prove the cross-chain settlement
   and accounting primitives — balance-delta-verified deposits, replay-safe mint
   authorizations, a hub-side solvency invariant — on real infrastructure before
   generalizing them.
3. **Target infrastructure, now under active construction in this repository.** An
   open multi-vault layer: independent, manager-created investment vaults, each with
   its own custody, accounting, investor ownership (NAV-per-share, not a 1:1 peg),
   governance, and risk controls — with Stellar coordinating cross-chain
   subscriptions and redemptions as the canonical ledger, and EVM chains serving as
   external liquidity sources and supported execution environments. Stellar is the
   canonical ownership record; an EVM-side deposit receipt is not an alternative
   ledger, it is an input into Stellar's own accounting.

The architecture is its own thing: open vault creation via an on-chain factory,
role-gated multi-venue strategy execution through a shared adapter interface (not
guard-gated arbitrary contract calls), and Stellar as the single canonical accounting
hub for every vault's cross-chain-settled capital.

---

## 2. The Problem

- **Fragmented stablecoin and USDC liquidity across chains.** Capital sits in
  per-chain silos; moving it reliably between chains requires bespoke bridging logic
  per integration.
- **Per-chain DeFi/RWA integration overhead.** Every chain a manager wants to deploy
  strategy on requires its own custody, accounting, and risk-control re-implementation.
- **Cost of deploying an investment vault.** Building solvency-safe custody,
  NAV accounting, and investor-ownership tracking from scratch is expensive and
  error-prone for every new vault, on every new chain.
- **Cross-chain reconciliation difficulty.** Without one canonical ledger, verifying
  that a cross-chain deposit was genuinely settled — not just claimed — requires
  trusting whichever side reports the number, rather than independently verifying it
  on-chain.

---

## 3. How Frgmnt Works

The target lifecycle a vault goes through, end to end:

```mermaid
sequenceDiagram
    participant M as Vault Manager
    participant F as vault-factory (Stellar)
    participant I as Investor
    participant E as EVM Spoke (RemoteRouter)
    participant H as Stellar Hub (VaultAccounting + ShareController)
    participant A as Strategy Adapter

    M->>F: create_vault(name, config)
    F->>H: deploy + wire VaultAccounting, ShareController, ShareToken, AllocationManager
    Note over F,H: Implemented — vault-factory deploys by WASM hash, no cross-crate coupling

    I->>E: depositAndBridge(USDC) — on a supported EVM network
    E->>H: CCTP v2 burn → settlement
    H->>H: record_inbound_settlement (real balance-delta, not caller-supplied)
    H->>H: mint vault shares proportional to amount / current NAV-per-share
    Note over E,H: CCTP/Axelar code paths implemented and tested against<br/>mock contracts implementing the real interfaces — not yet<br/>proven against a live cross-chain testnet transaction

    I->>H: deposit_usdc — on Stellar directly
    H->>H: snapshot NAV before recording deposit, mint shares
    Note over I,H: Implemented and testnet-deployed (local flow only)

    M->>A: allocate idle USDC to a registered strategy adapter
    A->>H: report_strategy_value (rate-limited gains, uncapped losses)
    Note over M,A: Implemented — xycloans-adapter, defindex-adapter active;<br/>blend-adapter retained but deliberately inert

    I->>H: redeem_shares (local) or burn + CCTP redeem (cross-chain)
    H->>H: check_invariant_gs — assets ≥ liabilities + liquidity floor
    H->>I: USDC released, net of fees

    Note over M,I: Every step is independently verifiable against on-chain<br/>state and events — reconciliation never depends on a party's<br/>self-report
```

Steps implemented today versus planned are called out explicitly in
[§6, Current Implementation](#6-current-implementation) — read that section before
assuming any step above is production-ready.

---

## 4. Why Stellar

- **Canonical vault accounting.** Soroban's per-contract isolated storage gives each
  vault its own `VaultAccounting` instance, deployed by `vault-factory` — vaults are
  independently governable and pausable rather than sharing one global ledger.
- **USDC settlement via CCTP v2.** Circle's native issuance path means settled
  balances are the real asset, not a wrapped representation.
- **Soroban's native authorization model.** `require_auth`/`require_auth_for_args`
  give fine-grained, per-call authorization that composes cleanly with role-gated
  entry points, without a general-purpose guard-registry contract.
- **Governance potential.** Soroban contract upgradeability and Stellar's low,
  predictable fee environment make on-chain timelock/role-registry governance (see
  §6 and §8 for current status — not yet built) practical to add without redesigning
  the accounting layer.
- **Resource and fee economics.** Soroban's resource-metered execution model and
  Stellar's XLM-denominated base fees keep settlement and accounting operations cheap
  and predictable relative to general-purpose EVM gas markets — relevant to a hub that
  processes every vault's settlement traffic.

---

## 5. Differentiation and Use Cases

- **Independent asset managers** who want to launch a vault without building custody,
  accounting, and cross-chain settlement infrastructure themselves.
- **DeFi treasury management** for protocols or DAOs that hold USDC across multiple
  chains and want one canonical, auditable accounting ledger.
- **Fintech and wallet integrations** that want to offer vault products backed by
  verifiable on-chain accounting rather than an off-chain ledger.
- **Cross-chain investment distribution** — a vault's strategy can execute on one
  chain while investors subscribe and redeem from another, settled through Stellar.
- **Longer-term, as a future direction, not a current capability**: eligible
  real-world-asset (RWA) portfolios, once the governance, custody, and compliance
  layers this repository has not yet built are in place.

---

## 6. Current Implementation

This section distinguishes precisely between what exists and runs today, what is
tested only against mocks, and what is not yet started.

### 6.1 Built and tested

**Original single-stablecoin PoC** (`fusd-token`, `vault-accounting`,
`mint-redeem-controller`, `allocation-manager`): the hub-and-spoke fUSD design.
`vault-accounting` enforces a solvency invariant — `assets ≥ liabilities`, plus a
liquidity-floor check — after every state mutation; a failing invariant panics the
transaction, so no inconsistent state is ever committed.

**New, generalized multi-vault layer:**
- `vault-factory` — admin-gated; deploys and wires a fresh `vault-share-token` +
  `vault-accounting` + `vault-share-controller` + `allocation-manager` set per vault,
  addressed by WASM hash rather than a compile-time `contractimport!`, so the factory
  carries no cross-crate coupling to the contracts it deploys.
- `vault-share-token` — NAV-per-share accounting. Deposits mint shares proportional to
  `amount / current_NAV_per_share` (not a fixed 1:1 peg the way fUSD is), and
  withdrawals floor-round against the withdrawer rather than existing holders.
- `vault-share-controller` — the deposit/redeem entry point for a share-NAV vault. It
  snapshots NAV *before* each deposit or withdrawal is recorded, specifically to avoid
  diluting existing holders when new capital arrives.

**Strategy adapters**, all implementing one shared `StrategyAdapterInterface`
(`asset`, `deposit`, `withdraw`, `withdraw_all`, `emergency_exit`, `value_usdc_6`,
`sweep`):
- `xycloans-adapter` and `defindex-adapter` — the currently viable, active Stellar-
  native yield venues.
- `blend-adapter` — retained in source but deliberately inert. It requires an
  explicit `deprecation_acknowledged=true` flag to even initialize, because Blend V2's
  backstop was drained in an August 2026 exploit. It is not an active integration;
  it is kept only so a future, independently audited Blend V3 could be evaluated
  later without a rewrite.

**CCTP v2 + Axelar GMP integration code paths** — `mint-redeem-controller`'s
`receive_cctp_settlement_v2`, `accept_spoke_burn`, `execute_gmp`, and
`send_remote_mint_auth_gmp`/`pay_axelar_gas` call real, verified-interface CCTP and
Axelar contract signatures. On the EVM side, `RemoteRouter.sol` genuinely inherits
Axelar's own upstream `AxelarExecutable` base contract (from
`axelarnetwork/axelar-gmp-sdk-solidity`, a real forge dependency, not a hand copy), and
uses a hand-written, source-verified interface for CCTP — Circle's own CCTP contracts
are pinned to Solidity `0.7.6`, a genuine, structural pragma incompatibility with this
project's `0.8.24` (confirmed by directly trying to import them and getting a compiler
version conflict), so a hand-verified interface is the correct approach there, not a
shortcut.

An older, simpler `receive_cctp_settlement` function (which accepts a caller-supplied
mock amount) is still present for backward compatibility and testing, but it is **not**
the current recommended path. `receive_cctp_settlement_v2` — which measures a real
balance delta against the real `MessageTransmitter.receive_message` call — is.

**Test counts** (verified by actually running the suites, 2026-11-15):
- `cargo test --workspace` → **167 passing Soroban unit tests across 10 crates, 0
  failures.**
- `forge test` (inside `contracts/evm/`) → **27 passing Foundry tests, 0 failures.**

### 6.2 Tested against mocks — not yet proven on a live cross-chain testnet

The CCTP/Axelar integration code paths above are tested against local mock contracts
that correctly implement the real, verified interfaces. **No file in this repository
shows an actual submitted Stellar/EVM testnet transaction exercising
`receive_cctp_settlement_v2`, `accept_spoke_burn`, or `execute_gmp` against Circle's or
Axelar's real testnet infrastructure.** That cross-chain round trip has not been run.

Separately — and this is a different claim — three of this repository's Soroban
contracts (`fusd-token`, `vault-accounting`, `mint-redeem-controller`) **have** been
genuinely deployed to Stellar testnet with real submitted transactions (see
[`docs/POC_GUIDE.md`](docs/POC_GUIDE.md)). Those transactions exercise only the local,
Stellar-only deposit/redeem/pause/unpause flow — not a cross-chain CCTP/Axelar round
trip. Do not conflate "deployed to testnet" with "cross-chain flow proven on testnet":
only the first is backed by an actual transaction today.

### 6.3 Not yet built

- **Governance beyond a flat admin model.** Every contract today gates privileged
  calls with `assert!(*caller == admin)`. There is no on-chain `RoleRegistry` or
  timelock contract yet — `mint-redeem-controller::manager_set_fees`'s own code
  comment states that role verification against a `RoleRegistry` is a production
  TODO, not built.
- **Off-chain indexer** — not started.
- **SDK** — `packages/sdk` exists as a directory but is empty; no implementation.
- **API** — not started.
- **Frontend application** — not started.
- **Formal STRIDE threat model** — extensive ad hoc security reasoning exists in code
  comments and tests (referenced by internal tags such as `CC-CRIT-1`, `CC-HIGH-1`–`3`,
  `CC-MED-1`–`2`, `CRIT-1`), but no formal STRIDE artifact exists.
- **Mainnet anything.** Nothing in this repository is deployed to mainnet.

---

## 7. Architecture Overview

The full technical stack — Soroban contract architecture and interaction maps, SEP-41
and decimal handling, CCTP v2 and Axelar GMP integration detail, all cross-chain flow
sequence diagrams, and the governance model and role limits — lives in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). The generalization from the
single-stablecoin PoC to the open multi-vault layer is documented in
[`docs/VAULT_FACTORY_ARCHITECTURE.md`](docs/VAULT_FACTORY_ARCHITECTURE.md), and the
original cross-chain fUSD specification is in
[`docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md`](docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md).
This README does not duplicate those documents — read them for the full reference.

### Repository layout

```
contracts/
  soroban/
    fusd-token/              SEP-41 fUSD token (single-stablecoin PoC)
    vault-accounting/        Canonical per-vault accounting hub
    mint-redeem-controller/  User entry point — deposit, redeem, remote mint auth
    allocation-manager/      Role-gated strategy orchestration (idle USDC <-> adapters)
    vault-factory/           Deploys and wires a fresh per-vault contract set
    vault-share-token/       NAV-per-share accounting for the open vault layer
    vault-share-controller/  Deposit/redeem entry point for a share-NAV vault
    xycloans-adapter/        Active strategy adapter — xycLoans flash-loan liquidity pool
    defindex-adapter/        Active strategy adapter — deFindex vault
    blend-adapter/           Retained, deliberately inert — see §6.1
  evm/
    src/
      RemoteFusd.sol         ERC-20 fUSD token on EVM spokes
      RemoteRouter.sol       EVM spoke — depositAndBridge, execute (GMP), burnRemoteFusdAndRedeem
      interfaces/            ICCTP.sol (hand-verified; see §6.1)
      mocks/                 MockCCTP.sol, MockAxelarGateway.sol
    test/
      CrossChainFlow.t.sol   Foundry integration tests
    lib/                     axelar-gmp-sdk-solidity, evm-cctp-contracts (real forge deps)
packages/
  sdk/                       Empty — not started (see §6.3)
docs/
  ARCHITECTURE.md                      Full technical stack, contracts, governance model
  VAULT_FACTORY_ARCHITECTURE.md        Multi-vault generalization design
  CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md   Original cross-chain flow specification
  POC_GUIDE.md                         PoC setup, deployment guide, testnet evidence
```

---

## 8. Developer Quick Start

### Prerequisites

| Tool | Version |
|------|---------|
| Rust + `cargo` | stable ≥ 1.78 |
| `stellar` CLI (formerly `soroban-cli`) | ≥ 22.x |
| Foundry (`forge`) | latest |
| Node.js (optional, for scripts) | ≥ 18 |

### Running Soroban tests

```bash
# From repo root
cargo test --workspace
```

This runs all unit tests across the 10 Soroban crates listed in the root `Cargo.toml`
workspace (167 tests at time of writing — see §6.1).

### Building the Soroban contracts for deployment

```bash
# From repo root — builds every Soroban crate
cargo build --workspace --target wasm32v1-none --release
```

Use `wasm32v1-none`, not `wasm32-unknown-unknown`. On current Rust,
`wasm32-unknown-unknown` produces a module the Soroban host rejects at deploy time
(`"reference-types not enabled: zero byte expected"`); `cargo test` never surfaces this
because it runs natively, not through the wasm host — only an actual deploy does. See
[`docs/POC_GUIDE.md` "Build reproducibility"](docs/POC_GUIDE.md#build-reproducibility)
for the full explanation and the per-contract `stellar contract optimize` commands.

### Running EVM (Foundry) tests

```bash
cd contracts/evm
forge test -vvv
```

27 tests covering the three cross-chain flows (deposit-and-bridge, redeem, remote
mint) plus replay/expiry/unknown-hub/unapproved-GMP rejection paths. See
[`docs/POC_GUIDE.md`](docs/POC_GUIDE.md) for the full per-test breakdown and the real
testnet contract-address/ID reference table for CCTP v2 and Axelar GMP.

---

## 9. Testnet Evidence

`fusd-token`, `vault-accounting`, and `mint-redeem-controller` are genuinely deployed
on Stellar testnet with real submitted, explorer-verifiable transactions — deposit,
transfer, redeem (with fee), pause, and unpause, all exercised against live contract
state. See [`docs/POC_GUIDE.md` "Stellar Testnet Deployment"](docs/POC_GUIDE.md) for
contract addresses, transaction hashes, and explorer links.

**This evidence covers the local, Stellar-only flow only.** No cross-chain CCTP/Axelar
round trip has been executed against live Circle or Axelar testnet infrastructure from
this repository — the CCTP/Axelar code paths described in §6.1 are real, verified-
interface implementations, tested against mocks that correctly implement those
interfaces, but not yet exercised end-to-end on testnet. `defindex-adapter`'s interface
has additionally been verified against a real, live deFindex vault on Stellar testnet
(not just read from source) — see
[`docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md` §8.6](docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md)
for exactly what that covered.

---

## 10. Security and Limitations

This is an honest disclosure of the current state, not an exhaustive audit report.

**Known, documented gaps:**

1. **`receive_cctp_settlement_v2` does not yet cross-check the CCTP message's
   `source_sender` against the registered spoke router address for that chain.** This
   is a code-level TODO, not yet closed.
2. **A strategy adapter's underlying venue is validated against the hub's USDC asset
   only at registration time** (`register_strategy`). There is no on-chain
   re-validation if that adapter's own governance later repoints it to a different
   venue. This is a governance-trust assumption on the adapter's own admin key, not a
   contract bug in the hub — but it should be stated plainly rather than assumed away.

**Other current limitations, restated from §6 for completeness:**

- CCTP/Axelar integration is tested against mocks implementing the real interfaces,
  not yet proven on a live cross-chain testnet transaction (§6.2, §9).
- Governance is a flat single-admin model today; a `RoleRegistry`/timelock is planned,
  not built (§6.3).
- No off-chain indexer, SDK, API, or frontend application exist yet (§6.3).
- No formal STRIDE threat-modeling artifact exists; security reasoning currently lives
  in code comments and tests, tagged by internal identifiers (`CC-CRIT-1`,
  `CC-HIGH-1`–`3`, `CC-MED-1`–`2`, `CRIT-1`) rather than in a standalone document.
- Nothing in this repository is deployed to mainnet.

Protocol-level financial parameters already enforced on testnet — e.g. a 0.3% redeem
fee, a 10% required-reserve liquidity floor — are documented in
[`docs/POC_GUIDE.md`](docs/POC_GUIDE.md); CCTP transfer and Axelar GMP gas costs are
discussed in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## 11. Open-Source License and Maintenance

This repository's licensing status is **currently undetermined at the repository
level**: there is no root `LICENSE` file, and no license field is declared in the Rust
workspace or any individual crate. The EVM `.sol` files individually carry
`SPDX-License-Identifier: MIT` headers, but there is no root license grant backing
that.

Every vendored dependency in this repository (`axelar-gmp-sdk-solidity`: MIT,
`evm-cctp-contracts`: Apache-2.0, OpenZeppelin: MIT, `forge-std`: dual MIT/Apache-2.0,
`soroban-sdk`: Apache-2.0) is permissively licensed and compatible with either an MIT
or an Apache-2.0 root license — **MIT and Apache-2.0 are the two compatible candidate
licenses**, and the actual choice is pending a decision by this project's rights
holders.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)'s maintenance section for the fuller
licensing and maintenance discussion.
