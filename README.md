# Frgmnt — Cross-Chain Asset-Management Infrastructure on Stellar

Frgmnt builds developer infrastructure for cross-chain, vault-based asset management,
with **Stellar as the canonical accounting hub** and EVM chains as external liquidity
sources and supported execution environments, bridged to Stellar via Circle CCTP and
Axelar GMP. (This paragraph describes the full project; see
[§6, Current Implementation](#6-current-implementation) for exactly what is built
today versus still a target.)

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
2. **This repository, built first as a single reference vault to prove the
   primitives.** Before this repository could generalize to an open multi-vault
   layer, it had to prove that cross-chain settlement and accounting could be made
   solvency-safe on real infrastructure. **fUSD — a fixed 1:1-peg stablecoin
   hub-and-spoke system (Soroban accounting hub on Stellar, EVM spoke contracts, USDC
   settlement via Circle's CCTP v2, cross-chain authorization via Axelar GMP) — is
   this repository's reference vault**, built and testnet-deployed to prove exactly
   those primitives: balance-delta-verified deposits, replay-safe mint
   authorizations, a hub-side solvency invariant. It is one concrete, fully worked
   example that the underlying infrastructure holds up on real infrastructure — not
   the subject of this repository, and not a vault produced by the general
   infrastructure described next.
3. **Target infrastructure, now under active construction in this repository.** An
   open multi-vault layer that generalizes the primitives fUSD proved out: independent,
   manager-created investment vaults, each with its own custody, accounting, investor
   ownership (NAV-per-share, not a 1:1 peg), governance, and risk controls — with
   Stellar coordinating cross-chain subscriptions and redemptions as the canonical
   ledger, and EVM chains serving as external liquidity sources and supported
   execution environments. Stellar is the canonical ownership record; an EVM-side
   deposit receipt is not an alternative ledger, it is an input into Stellar's own
   accounting.

**fUSD and the general vault layer are two different, non-interchangeable contract
sets.** fUSD predates `vault-factory` and is not one of its deployments: it uses its
own fixed-peg mint/burn accounting (`fusd-token`), not `vault-share-token`, the
NAV-per-share template `vault-factory` wires into every new vault it creates. Both
share the same underlying `vault-accounting` hub and solvency invariant — fUSD is
this repository's reference vault for that hub, not an example of what the factory
outputs.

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
    participant F as vault-factory on Stellar
    participant I as Investor
    participant E as EVM Spoke RemoteRouter
    participant H as Stellar Hub Accounting and Controller
    participant A as Strategy Adapter

    M->>F: create_vault(name, config)
    F->>H: deploy and wire VaultAccounting, ShareController, ShareToken, AllocationManager
    Note over F,H: Implemented. vault-factory deploys by WASM hash, no cross-crate coupling

    I->>E: depositAndBridge(USDC) on a supported EVM network
    E->>H: CCTP v2 burn and settlement
    H->>H: record_inbound_settlement using a real balance delta, not a caller-supplied amount
    H->>H: mint vault shares proportional to amount divided by current NAV per share
    Note over E,H: CCTP and Axelar code paths are implemented and tested against mocks of the real interfaces, not yet proven on a live cross-chain testnet transaction

    I->>H: deposit_usdc on Stellar directly
    H->>H: snapshot NAV before recording deposit, then mint shares
    Note over I,H: Implemented and testnet-deployed, local flow only

    M->>A: allocate idle USDC to a registered strategy adapter
    A->>H: report_strategy_value with rate-limited gains and uncapped losses
    Note over M,A: Implemented. xycloans-adapter and defindex-adapter are active, while blend-adapter is retained but deliberately inert

    I->>H: redeem_shares locally, or burn fUSD and CCTP-redeem cross-chain
    H->>H: check_invariant_gs, assets at least equal to liabilities plus a liquidity floor
    H->>I: USDC released, net of fees

    Note over M,I: Every step is independently verifiable against on-chain state and events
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

- **Independent asset managers.** Launching a vault today means building custody,
  solvency-safe accounting, investor-ownership tracking, and cross-chain settlement
  from scratch, per chain, before a single dollar of strategy can be deployed.
  `vault-factory` collapses that into one call: `create_vault` deploys and wires a
  fresh `vault-accounting` + `vault-share-token` + `vault-share-controller` +
  `allocation-manager` set, each vault with its own independent custody and NAV-per-
  share ownership — a manager brings a strategy and a risk policy, not a settlement
  layer. Current limitation: vault creation is admin-gated today, not yet
  permissionless (see [§6.3](#63-not-yet-built)).
- **DeFi treasury management.** A protocol or DAO holding USDC across several chains
  today reconciles its own position by trusting whichever side reports a number.
  A vault backed by this infrastructure has one canonical ledger — `vault-accounting`'s
  `nav_assets_6` — that sums idle, spoke-escrow, and strategy-deployed USDC under a
  solvency invariant checked after every mutation, so "what do we actually hold" is
  always a verifiable on-chain read, not a reconciliation exercise.
- **Fintech and wallet integrations.** A wallet or app that wants to offer a vault
  product without running its own accounting backend can rely on Stellar's own ledger
  as the source of truth for ownership and NAV, rather than maintaining a parallel
  off-chain database that could drift from what's actually on-chain.
- **Cross-chain investment distribution.** A vault's strategy can execute on one chain
  — today an EVM spoke via `RemoteRouter.sol`, or Stellar-native venues via
  `xycloans-adapter`/`defindex-adapter` — while investors subscribe and redeem from
  another, with Stellar as the canonical settlement point in between. The CCTP/Axelar
  code paths that make this possible are real and interface-verified, but not yet
  proven on a live cross-chain testnet transaction (see
  [§6.2](#62-tested-against-mocks--not-yet-proven-on-a-live-cross-chain-testnet)) —
  this is where this infrastructure is headed, not a fully proven capability today.
- **Longer-term, as a future direction, not a current capability.** Eligible
  real-world-asset (RWA) portfolios — tokenized treasuries, money-market exposure, or
  similar instruments with their own issuer-level eligibility and transfer
  restrictions — are a plausible vault mandate once governance (a real `RoleRegistry`/
  timelock, not today's flat admin model), custody, and compliance layers this
  repository has not yet built are in place. Nothing in this repository's strategy-
  adapter interface currently enforces investor eligibility or issuer-level transfer
  restrictions, so this is explicitly a target direction, not a supported mandate yet.

---

## 6. Current Implementation

This section distinguishes precisely between what exists and runs today, what is
tested only against mocks, and what is not yet started.

### 6.1 Built and tested

**General, multi-vault infrastructure** — the open vault layer this repository is
building toward:
- `vault-factory` — admin-gated; deploys and wires a fresh `vault-share-token` +
  `vault-accounting` + `vault-share-controller` + `allocation-manager` set per vault,
  addressed by WASM hash rather than a compile-time `contractimport!`, so the factory
  carries no cross-crate coupling to the contracts it deploys.
- `vault-accounting` — the canonical per-vault accounting hub, shared by every vault
  the factory deploys *and* by the fUSD reference vault described below. It enforces
  a solvency invariant — `assets ≥ liabilities`, plus a liquidity-floor check — after
  every state mutation; a failing invariant panics the transaction, so no inconsistent
  state is ever committed.
- `vault-share-token` — NAV-per-share accounting. Deposits mint shares proportional to
  `amount / current_NAV_per_share` (not a fixed 1:1 peg the way fUSD is), and
  withdrawals floor-round against the withdrawer rather than existing holders.
- `vault-share-controller` — the deposit/redeem entry point for a share-NAV vault. It
  snapshots NAV *before* each deposit or withdrawal is recorded, specifically to avoid
  diluting existing holders when new capital arrives.
- `allocation-manager` — role-gated strategy orchestration (idle USDC <-> adapters),
  also shared between the factory-deployed vaults and the fUSD reference vault.

**The fUSD reference vault** (`fusd-token`, `mint-redeem-controller`): this
repository's original hub-and-spoke design, built first and used to prove the
cross-chain accounting primitives — real balance-delta CCTP settlement, replay-safe
mint authorization, the solvency invariant above — before they were generalized into
the vault-factory layer. It is a fixed 1:1-peg vault (`fusd-token`'s mint/burn), not a
vault the factory produces, and it is deliberately not built on `vault-share-token`.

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
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). The generalization from fUSD — this
repository's reference vault — to the open multi-vault layer is documented in
[`docs/VAULT_FACTORY_ARCHITECTURE.md`](docs/VAULT_FACTORY_ARCHITECTURE.md), and the
original cross-chain fUSD specification is in
[`docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md`](docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md).
This README does not duplicate those documents — read them for the full reference.

### Repository layout

```
contracts/
  soroban/
    vault-factory/           Deploys and wires a fresh per-vault contract set
    vault-accounting/        Canonical per-vault accounting hub (shared with fUSD)
    vault-share-token/       NAV-per-share accounting for the open vault layer
    vault-share-controller/  Deposit/redeem entry point for a share-NAV vault
    allocation-manager/      Role-gated strategy orchestration (idle USDC <-> adapters)
    xycloans-adapter/        Active strategy adapter — xycLoans flash-loan liquidity pool
    defindex-adapter/        Active strategy adapter — deFindex vault
    blend-adapter/           Retained, deliberately inert — see §6.1
    fusd-token/              SEP-41 fUSD token — this repository's reference vault
                             (fixed 1:1 peg; not a vault-factory deployment)
    mint-redeem-controller/  fUSD reference vault's user entry point — deposit,
                             redeem, remote mint auth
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
# From repo root — builds and optimizes every Soroban crate with a cdylib target
stellar contract build --optimize
```

Two things changed with the `soroban-sdk 29.0.1` upgrade (verified 2026-11-28, both by
actually hitting the failure/running the real command, not assumed):

1. **A bare `cargo build --workspace --target wasm32v1-none --release` now hard-fails** —
   `soroban-sdk 29.0.1`'s build script requires `stellar-cli >= 25.2.0` and the
   environment variables `stellar contract build` sets
   (`SOROBAN_SDK_BUILD_SYSTEM_SUPPORTS_SPEC_SHAKING_V2`, among others); invoking `cargo`
   directly now exits with `error: soroban-sdk requires stellar-cli v25.2.0+ to build a
   contract`. Use `stellar contract build` (optionally `--package <crate>` to build one
   contract) instead of raw `cargo build` for this target from now on.
2. **`stellar contract optimize` is itself deprecated** in favor of `stellar contract
   build --optimize`, which does both steps in one command — calling
   `stellar contract optimize --wasm <file>` directly on an already-built artifact
   still works but prints its own deprecation notice.

`wasm32v1-none`, not `wasm32-unknown-unknown`, is still the correct target — on current
Rust, `wasm32-unknown-unknown` produces a module the Soroban host rejects at deploy time
(`"reference-types not enabled: zero byte expected"`); `cargo test` never surfaces this,
or the `stellar-cli` version requirement above, because it runs natively, not through
the wasm host or the `stellar` build wrapper — only an actual build/deploy attempt does.
See [`docs/POC_GUIDE.md` "Build reproducibility"](docs/POC_GUIDE.md#build-reproducibility)
for the full explanation.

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
