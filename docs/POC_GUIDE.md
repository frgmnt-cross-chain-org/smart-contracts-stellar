# fUSD Cross-Chain PoC — Developer Guide

> **Scope**: This document covers only the soft PoC under `contracts/`.
> For the full production architecture, security model, and protocol invariants see
> [`CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md`](CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md).

---

## What the PoC covers

The PoC is a runnable demonstration of the three core cross-chain flows and the
critical security invariants that the production system must enforce. It is **not**
a production-ready deployment — mocks replace Circle CCTP and Axelar, and the
Soroban contracts omit governance, strategy allocation, and the full fee engine.

| Layer | What is implemented |
|-------|---------------------|
| Soroban (Stellar hub) | SEP-41 fUSD token, canonical vault accounting, mint/redeem controller |
| EVM spoke | ERC-20 fUSD, `RemoteRouter` (deposit/GMP receive/redeem) |
| Cross-chain transport | Mock CCTP v2, Mock Axelar Gateway |
| Tests | 167 Soroban unit tests across 10 crates (workspace-wide), 27 Foundry integration tests |

---

## Contract map

```
contracts/
├── soroban/
│   ├── fusd-token/               SEP-41 fUSD on Stellar
│   │   └── src/lib.rs
│   ├── vault-accounting/         Hub state machine — the accounting authority
│   │   └── src/lib.rs
│   └── mint-redeem-controller/   User-facing entry point
│       └── src/lib.rs
└── evm/
    ├── foundry.toml
    ├── src/
    │   ├── RemoteFusd.sol         ERC-20 fUSD on EVM spokes
    │   ├── RemoteRouter.sol       EVM spoke router
    │   ├── interfaces/
    │   │   ├── ICCTP.sol          Circle CCTP v2 minimal interface
    │   │   └── IAxelarGateway.sol Axelar GMP minimal interface
    │   └── mocks/
    │       ├── MockCCTP.sol       Simulates Circle burn + USDC delivery
    │       └── MockAxelarGateway.sol  Simulates Axelar consensus + GMP relay
    └── test/
        └── CrossChainFlow.t.sol   Foundry integration tests
```

---

## Prerequisites

| Tool | Minimum version | Install |
|------|----------------|---------|
| Rust + cargo | stable ≥ 1.78 | https://rustup.rs |
| soroban-cli | 21.x | `cargo install --locked soroban-cli` |
| Foundry (forge) | latest | https://getfoundry.sh |

---

## Running Soroban tests

```bash
# From the repo root
cargo test --workspace
```

Expected output — `cargo test --workspace` now runs **167 passing tests, 0 failed**,
across all 10 Soroban member crates in this repo's workspace: `fusd-token`,
`vault-accounting`, `mint-redeem-controller`, `blend-adapter`, `allocation-manager`,
`xycloans-adapter`, `defindex-adapter`, `vault-share-token`, `vault-share-controller`,
and `vault-factory`. The PoC's own contract map below covers only the first three —
the other seven belong to the strategy-allocation and vault-factory layers documented
in `docs/ARCHITECTURE.md`, not the soft PoC scope of this document, but they are part
of the same workspace and the same `cargo test --workspace` run.

---

## Running EVM tests

```bash
cd contracts/evm

# Install Foundry dependencies (first time only)
forge install foundry-rs/forge-std --no-git
forge install OpenZeppelin/openzeppelin-contracts --no-git

# Run all tests with full trace
forge test -vvv
```

Expected output:

```
Suite result: ok. 27 passed; 0 failed
```

### Test coverage

| Test | Flow demonstrated |
|------|------------------|
| `test_flowA_depositAndBridge` | Alice deposits USDC → CCTP burn → hub issues GMP mint auth → router mints fUSD |
| `test_flowB_redeemLocalFusd` | Alice burns fUSD → router burns USDC via CCTP → hub credits USDC |
| `test_flowC_mintAuthReplayReverts` | Same `mintAuthId` on a second call reverts with `MintAuthAlreadyUsed` |
| `test_flowC_expiredMintAuthReverts` | Past-expiry auth reverts with `MintAuthExpired` |
| `test_flowC_unknownHubReverts` | Wrong Axelar source chain/address reverts with `UnknownHub` |
| `test_flowC_unapprovedGmpReverts` | GMP call not validated by gateway reverts with `IAxelarExecutable.NotApprovedByGateway` (from the real inherited `AxelarExecutable` base) |
| `test_fullRoundTrip` | Deposit → receive fUSD → redeem fUSD → USDC burn confirmed end-to-end |
| `test_depositZeroReverts` | Zero-amount deposit reverts |
| `test_redeemZeroReverts` | Zero-amount redeem reverts |
| `test_setAdmin_*` | Admin transfer with zero-address guard |
| `test_rescueUsdc_*` | Emergency USDC rescue (admin only) |
| `test_fusd_*` | RemoteFusd unit checks (non-router can't mint/burn, decimals, immutability) |
| `test_ackPayloadContainsMintAuthId` | MintExecuted ack encodes the correct mintAuthId |
| `test_multipleUsersIndependent` | Two users can deposit/redeem without interference |
| `test_receiveCctpRebalance_measuresRealBalanceDelta` | Router reserve top-up measured from the real USDC balance delta, not a declared amount |
| `test_receiveCctpRebalance_emitsEventWithMeasuredDelta` | `CctpRebalanceReceived` event carries the measured delta |
| `test_receiveCctpRebalance_isPermissionless` | Any caller may relay a valid CCTP rebalance attestation |
| `test_receiveCctpRebalance_rejectsReplayedMessage` | Replaying the same message reverts (via the real transmitter's own consumed-message tracking) |

---

## ✅ Stellar Testnet Deployment

All three Soroban contracts are live on Stellar testnet.

> **What this section is, and isn't, evidence of.** Every transaction below is real
> and was actually submitted to Stellar testnet — but every one of them exercises only
> the **local (non-cross-chain)** flow: deposit, transfer, redeem (with fee), pause,
> unpause. None of them calls `receive_cctp_settlement_v2`, `accept_spoke_burn`, or
> `execute_gmp` against live Circle/Axelar testnet infrastructure, and no file in this
> repository shows an actual submitted testnet transaction doing so. The "Real testnet
> wiring: CCTP v2 + Axelar GMP" section further below documents real, verified contract
> **interfaces** and real testnet **contract addresses** these functions can be pointed
> at — that work is genuine and is the precondition for a cross-chain testnet run, but
> it is not itself a cross-chain testnet run. No end-to-end CCTP/Axelar round trip has
> been executed on testnet yet. See `docs/ARCHITECTURE.md` §9 for the fuller discussion
> of this distinction.

### Contract Addresses

| Contract | Address |
|----------|---------|
| **fUSD Token** (SEP-41) | `CABKKCFL6OSJP3GTNFTQB67LB4PH5DLV6OZE7OT7ZZBSVNZDNTXPRW6C` |
| **Vault Accounting** | `CCIJIPNDCOZDARVZ5SRVTRAWORS6WOU3TBT2BZW2VVPYK7JZQ2BLU7UW` |
| **Mint-Redeem Controller** | `CB2YGF2B63E4VAKNVAYPTG2PDDHZVLTEWZLGDM4XQMS4G5LHPIHBD2CT` |

Supporting addresses:

| Role | Address |
|------|---------|
| Deployer / Admin | `GB2HC2NLXR7LHKXGS2IZL4F5LZVQVKRBKCWONQQW4WIYUXDILHORWQPZ` |
| Demo User | `GCZZW2O23FN6IULHJF7R3JLZVQ2MCG2TYSQFYPG7WQGWUZFTT7X75RTI` |
| Testnet USDC SAC | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |

### Initialization Transactions

| Step | Transaction Hash |
|------|-----------------|
| Initialize Vault Accounting | [`1ec76ba0...`](https://stellar.expert/explorer/testnet/tx/1ec76ba00a65812dfb1078002801a3b235fe81bdfddba4d82ae5ad0d7a98df04) |
| Initialize fUSD Token | [`f363e2bf...`](https://stellar.expert/explorer/testnet/tx/f363e2bf27bc5dabb9797176744daadb0a428265da92290c2855d40ac396d106) |
| Initialize Controller | [`4b34abe9...`](https://stellar.expert/explorer/testnet/tx/4b34abe933c9f87530aa4e79c941a55d176bfbd665de6e9a766b2e6ba9ae45fd) |

Configuration: `mint_fee_bps=0`, `redeem_fee_bps=30` (0.3%), `required_reserve_bps=1000` (10%), `hub_cctp_domain=27`.

---

### Demo Transactions

#### Tx 1 — Deposit 1 000 USDC → Mint 1 000 fUSD

Depositor calls `deposit_usdc` on the controller with 1 000 USDC (10 000 000 000 in 7-decimal Stellar units).

The controller:
1. Records the deposit in vault (`settled_idle_usdc_6 += 1 000 000 000`)
2. Creates a fUSD liability (`total_liabilities_6 += 1 000 000 000`)
3. Mints 1 000 fUSD to the depositor

```
Transaction: c32e52062597589bcce82690807e08abfed9eeb04114069a1be1e6bdf880b79c
Explorer:    https://stellar.expert/explorer/testnet/tx/c32e52062597589bcce82690807e08abfed9eeb04114069a1be1e6bdf880b79c

Events emitted:
  UsdcXfr  deployer → controller  10 000 000 000 (7 dec, mocked)
  LocDep   1 000 000 000
  MintLiab 1 000 000 000
  Mint     → deployer  1 000 000 000

Post-state:
  deployer fUSD balance:   1 000 000 000  (1 000.000000 fUSD)
  vault settled_idle:      1 000 000 000
  vault total_liabilities: 1 000 000 000
```

#### Tx 2 — Transfer 200 fUSD to Demo User

Deployer transfers 200 fUSD to a second wallet to demonstrate the SEP-41 transfer interface.

```
Transaction: 9e7419c33c6a08eeab40292ce6956bfbd09dfd4d24d72a4ce2ca3af3aa0766af
Explorer:    https://stellar.expert/explorer/testnet/tx/9e7419c33c6a08eeab40292ce6956bfbd09dfd4d24d72a4ce2ca3af3aa0766af

Post-state:
  deployer fUSD balance:   800 000 000  (800.000000 fUSD)
  demo_user fUSD balance:  200 000 000  (200.000000 fUSD)
  total_supply:          1 000 000 000  (unchanged — transfer ≠ mint)
```

#### Tx 3 — Redeem 500 fUSD → Receive USDC (0.3% fee)

Deployer burns 500 fUSD and receives 499.5 USDC (net of 0.3% = 1.5 USDC fee which stays in vault as protocol income).

The controller:
1. Burns 500 fUSD from deployer
2. Reduces liability by full 500M burned
3. Moves only 498.5M (net) from idle to pending_outbound
4. Sends USDC to user (mocked in PoC)
5. Clears pending_outbound via `mark_outbound_sent`

```
Transaction: 0d361e67b5e40d52a485c809d98dbd9a62cece09216693892e131f23c1651e26
Explorer:    https://stellar.expert/explorer/testnet/tx/0d361e67b5e40d52a485c809d98dbd9a62cece09216693892e131f23c1651e26

Post-state:
  deployer fUSD balance:   300 000 000  (300.000000 fUSD)
  vault settled_idle:      501 500 000  (1.5 USDC fee retained as protocol income)
  vault total_liabilities: 500 000 000
```

#### Tx 4 — Pause Protocol (Admin)

Demonstrates the emergency pause mechanism — all deposits and redemptions are blocked.

```
Transaction: 0fbcc18d2775e20ad6946e3502c11ed7aaa96653b5f9499065783be36da17068
Explorer:    https://stellar.expert/explorer/testnet/tx/0fbcc18d2775e20ad6946e3502c11ed7aaa96653b5f9499065783be36da17068
```

#### Tx 5 — Deposit BLOCKED (while paused)

Attempt to deposit while paused fails with `UnreachableCodeReached` (Soroban's panic encoding):

```
Error: HostError: Error(WasmVm, InvalidAction) — "token paused"
(transaction intentionally rejected — not submitted on-chain)
```

#### Tx 6 — Unpause Protocol (Admin)

```
Transaction: 95964d6b6e6376f83b36031ed34b7ff839f66163a3c32865e91ff871d2841ff2
Explorer:    https://stellar.expert/explorer/testnet/tx/95964d6b6e6376f83b36031ed34b7ff839f66163a3c32865e91ff871d2841ff2
```

#### Tx 7 — Deposit 500 USDC After Unpause

Confirms protocol resumed normally after unpause.

```
Transaction: 9dd46e3af5185003d2c3d79b02eaeed4cf95f88214596040ed358b2958f749df
Explorer:    https://stellar.expert/explorer/testnet/tx/9dd46e3af5185003d2c3d79b02eaeed4cf95f88214596040ed358b2958f749df

Final state:
  deployer fUSD balance:   800 000 000  (300 + 500 = 800.000000 fUSD)
  demo_user fUSD balance:  200 000 000  (200.000000 fUSD)
  total_supply:          1 000 000 000
  vault settled_idle:    1 001 500 000  (501.5 pre-unpause + 500 new deposit)
  vault total_liabilities: 1 000 000 000
```

---

## EVM Deployment (Base Sepolia)

The EVM contracts compile and all 27 tests pass locally. On-chain deployment
requires an EOA with Base Sepolia ETH.

### Deploy script

```bash
cd contracts/evm

# Configure wallet
export PRIVATE_KEY=<your-key>
export RPC_URL=https://sepolia.base.org

# Base Sepolia contract addresses — see "Real testnet wiring" below for the full,
# verified reference table (CCTP v2 addresses are the same across all EVM testnets;
# only the Axelar Gateway/GasService and USDC addresses are per-chain).
USDC=0x036CbD53842c5426634e7929541eC2318f3dCF7e
CCTP_MESSENGER=0x8FE6B999Dc680CcFDD5Bf7EB0974218be2542DAA
CCTP_TRANSMITTER=0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275
AXELAR_GATEWAY=0xe432150cce91c13a887f7D836923d5597adD8E31
AXELAR_GAS_SERVICE=0xbE406F0189A0B4cf3A05C286473D23791Dd44Cc6

# 1. Deploy RemoteFusd with a predicted router address
#    (use forge script or two-step deploy)

# 2. Deploy RemoteRouter
forge create src/RemoteRouter.sol:RemoteRouter \
  --private-key $PRIVATE_KEY \
  --rpc-url $RPC_URL \
  --constructor-args \
    $USDC \
    <fusd_address> \
    $CCTP_MESSENGER \
    $CCTP_TRANSMITTER \
    $AXELAR_GATEWAY \
    $AXELAR_GAS_SERVICE \
    27 \
    "stellar" \
    "GSTELLARHUBADDRESS000000000000000000000000000000000000"
```

> **Note**: The `hubAxelarAddress` should be the actual Axelar-registered address for the
> Stellar hub in production. The mock value above works with the local test suite.

---

## Real testnet wiring: CCTP v2 + Axelar GMP

Beyond the mock-based PoC flows above, `mint-redeem-controller` and `RemoteRouter.sol`
can now be pointed at the **real, deployed** Circle CCTP v2 and Axelar GMP contracts on
testnet. This section is the single reference for every address/ID involved, what's
genuinely real vs. still simulated, and the off-chain relayer piece that isn't (and was
never meant to be) contract code.

### Real upstream Solidity packages (EVM side)

```bash
cd contracts/evm
forge install axelarnetwork/axelar-gmp-sdk-solidity   # pinned at tag v6.2.0
forge install circlefin/evm-cctp-contracts             # reference/verification only, see below
```

`RemoteRouter.sol` imports `AxelarExecutable`/`IAxelarGateway`/`IAxelarGasService`
directly from the first package (`^0.8.0` pragma, compatible with this project's
`^0.8.24`). The second package is installed for byte-for-byte verification of
`ICCTP.sol`'s hand-written interfaces but is **not** imported into any contract — every
file in it is hard-pinned to exactly `pragma solidity 0.7.6`, which cannot be compiled
together with `^0.8.24` files under any single solc version (see "What's still
simulated/simplified, and why" below for the full explanation). `remappings.txt` pins
`@openzeppelin/` and `forge-std/` to this project's own `lib/` copies explicitly, since
`evm-cctp-contracts` vendors its own (partially uninitialized) nested copies of both
that would otherwise collide with forge's auto-derived remapping table.

### Contract address / ID reference table

| Protocol | Chain | Contract | Address / ID |
|----------|-------|----------|---------------|
| CCTP v2 | Stellar testnet | `TokenMessengerMinter` | `CDNG7HXAPBWICI2E3AUBP3YZWZELJLYSB6F5CC7WLDTLTHVM74SLRTHP` |
| CCTP v2 | Stellar testnet | `MessageTransmitter` | `CBJ6MTCKKZG73PMDZCJMSFRD7DQEMI4FKDH7CGDSV4W6FHCRBCQAVVJY` |
| CCTP v2 | Stellar testnet | `CctpForwarder` (not used by this hub — see note below) | `CA66Q2WFBND6V4UEB7RD4SAXSVIWMD6RA4X3U32ELVFGXV5PJK4T4VSZ` |
| CCTP v2 | Ethereum Sepolia / Base Sepolia / Arbitrum Sepolia (same address, CREATE2) | `TokenMessengerV2` | `0x8FE6B999Dc680CcFDD5Bf7EB0974218be2542DAA` |
| CCTP v2 | Ethereum Sepolia / Base Sepolia / Arbitrum Sepolia (same address, CREATE2) | `MessageTransmitterV2` | `0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275` |
| Axelar GMP | Stellar testnet | Gateway | `CB2JYOOZPHO43R57TC5PXV22QICKIDC5NKRF62BZG2J6JYFUIQPIAYY3` |
| Axelar GMP | Stellar testnet | GasService | `CCLZOCGHHC6F6JCZHEUP53LDQHRBPPCNRYXOVFZFS3O63OGRC47CKCGV` |
| Axelar GMP | Base Sepolia (84532) | Gateway | `0xe432150cce91c13a887f7D836923d5597adD8E31` |
| Axelar GMP | Base Sepolia (84532) | GasService | `0xbE406F0189A0B4cf3A05C286473D23791Dd44Cc6` |
| Axelar GMP | Arbitrum Sepolia (421614) | Gateway | `0xe1cE95479C84e9809269227C7F8524aE051Ae77a` |
| Axelar GMP | Arbitrum Sepolia (421614) | GasService | `0xbE406F0189A0B4cf3A05C286473D23791Dd44Cc6` (same as Base Sepolia) |

### CCTP domain IDs (same on testnet and mainnet)

| Chain | Domain |
|-------|--------|
| Ethereum (Sepolia) | 0 |
| Arbitrum (Sepolia) | 3 |
| Base (Sepolia) | 6 |
| Stellar | 27 |

### Circle Iris attestation API (off-chain relayer concern — not contract code)

Neither side of the bridge can attest its own burn — a relayer/indexer bot must poll
Circle's Iris API and submit the attestation to the destination chain:

- Sandbox base URL: `https://iris-api-sandbox.circle.com`
- Poll: `GET /v2/messages/{sourceDomain}?transactionHash={txHash}` every ≥5s, for up to
  ~20 minutes (typical attestation latency).
- Rate limit: 35 req/s; a `429` triggers a 5-minute block — back off accordingly, don't
  retry in a tight loop.
- Once the API returns an attestation, the bot submits `(message, attestation)` to:
  - **Stellar-bound burns**: `MessageTransmitter.receive_message` (called internally by
    `mint-redeem-controller::receive_cctp_settlement_v2`).
  - **EVM-bound burns**: `MessageTransmitterV2.receiveMessage` (the EVM mirror of the
    same call — not yet wired into `RemoteRouter.sol` in this PoC, since the hub-side
    receive path was this task's focus; see "What's still simulated" below).

This bot is **not built by this task** — it is explicitly an off-chain piece any real
deployment needs. Nothing in the Soroban/Solidity contracts assumes it exists; they only
assume *something* eventually calls their receive entry points with a valid attestation.

### What's now genuinely real-testnet-capable

- **Soroban `mint-redeem-controller::receive_cctp_settlement_v2`** — calls the real
  `MessageTransmitter.receive_message` by address, then computes `net_received_6` from
  the hub's own USDC SAC balance delta (not any relayer-supplied amount). Configure via
  `set_cctp_message_transmitter(admin, address)` and `set_relayer`. **Known gap**: it
  does not yet cross-check the CCTP message's `source_sender` against the registered
  spoke's `ChainState.remote_router` for that chain — see `docs/ARCHITECTURE.md` §9 for
  the full discussion.
- **Soroban `mint-redeem-controller::accept_spoke_burn`** — now performs a real
  `TokenMessengerMinter.deposit_for_burn` burn-and-send instead of just emitting an
  intent event. Configure via `set_cctp_token_messenger(admin, address)`. Now gated to
  the Relayer role (`auth_relayer`), not a bare `require_auth()`, since it moves real
  USDC.
- **Soroban `mint-redeem-controller::execute_gmp`** — new entry point that calls the
  real Axelar Gateway's `validate_message` BEFORE decoding/trusting an inbound
  `RemoteMintExecuted` ack payload (same CEI-before-trust discipline as
  `RemoteRouter.sol::execute()`), then confirms the mint auth. Configure via
  `set_axelar_gateway(admin, address)` and `set_spoke_axelar_config(admin, chain_id,
  chain_name, router_address)`.
- **Soroban remote-mint-auth send** (inside `receive_cctp_settlement` /
  `receive_cctp_settlement_v2`'s remote branch) — calls the real Axelar Gateway's
  `call_contract` with an ABI-encoding-compatible payload RemoteRouter.sol's `execute()`
  can decode directly (`bytes4 msgType, bytes32 mintAuthId, address recipient,
  uint256 amount, uint256 expiry`).
- **EVM `ICCTP.sol` / `RemoteRouter.sol`** — `ITokenMessengerV2.depositForBurnWithHook`'s
  interface previously declared a `returns (uint64 nonce)` that the real, deployed
  `TokenMessengerV2` does not actually provide (confirmed against
  `circlefin/evm-cctp-contracts`); every real on-chain call through that interface would
  have reverted. Fixed — see `ICCTP.sol`'s doc comment on `ITokenMessengerV2` and
  `RemoteRouter.sol`'s `nextLocalCctpNonce`.
- **`RemoteRouter.sol` now inherits Axelar's own real `AxelarExecutable` base contract**
  and imports its real `IAxelarGateway`/`IAxelarGasService` interfaces, from the official
  `axelarnetwork/axelar-gmp-sdk-solidity` package (installed via
  `forge install axelarnetwork/axelar-gmp-sdk-solidity`, pinned at tag `v6.2.0`), instead
  of a hand-written copy of those three interfaces. `AxelarExecutable.execute()` now owns
  the Gateway-validation step (`gateway().validateContractCall(...)`, reverting with its
  own `NotApprovedByGateway` on failure); `RemoteRouter` only overrides the internal
  `_execute(...)` hook for its own `MSG_REMOTE_MINT_AUTH`/`MSG_REMOTE_MINT_EXECUTED`
  payload dispatch. The old hand-written `src/interfaces/IAxelarGateway.sol` was deleted.
  `ICCTP.sol` stays hand-written (see "What's still simulated" below for exactly why —
  it is a confirmed, unavoidable Solidity version lock, not a shortcut).
- **Axelar `pay_gas` is now actually called from the Soroban side.** See
  `mint-redeem-controller::pay_axelar_gas`, invoked from `send_remote_mint_auth_gmp`
  before the matching `call_contract`, using the hub's own USDC SAC balance (`spender`/
  `token.address` = this contract / its `usdc_sac`). Configure via
  `set_axelar_gas_service(admin, address)` (mandatory — `pay_axelar_gas` panics with
  "axelar gas service not set" otherwise) and optionally `set_gas_amount(admin,
  amount_7)` (defaults to `DEFAULT_GAS_AMOUNT_7` = 0.1 USDC in the SAC's native
  7-decimal units; set to 0 to explicitly opt out of gas prepayment).
- **EVM-side CCTP receive is now wired into `RemoteRouter.sol`** via
  `receiveCctpRebalance(bytes message, bytes attestation)`, which calls the real
  `cctpTransmitter.receiveMessage(message, attestation)` and measures the router's own
  USDC balance delta (never trusting a value decoded out of `message`) to replenish the
  router's redeem-reserve — the real mechanism for what used to be only
  test-pre-funded. Permissionless by design (mirrors CCTP's own
  `destinationCaller = bytes32(0)` permissionless-relay model); see the function's doc
  comment in `RemoteRouter.sol` for the full reasoning.

### What's still simulated/simplified, and why

- **No relayer bot is built.** Both sides' receive entry points are real, but nothing
  calls them automatically — see the Iris polling section above.
- **`RemoteRouter.sol`'s `depositAndBridge`/`burnRemoteFusdAndRedeem`** still call the
  real `depositForBurnWithHook` for the actual burn, but their returned `cctpNonce` is
  now a local PoC-only counter (`nextLocalCctpNonce`), not Circle's protocol nonce —
  CCTP v2 doesn't return one. Kept this way (rather than removing the return value
  entirely) specifically so `CrossChainFlow.t.sol`'s existing 27 mock-based tests keep
  passing unchanged.
- **`mint-redeem-controller::accept_spoke_burn`'s `RedeemStatus::BurnAcceptedSendFailed`
  retry path is now unreachable from that call** — the real CCTP send is synchronous and
  atomic with the rest of the function, so there is no partially-applied state to
  recover from (the whole transaction reverts together). Kept as forward-compatible
  plumbing, not removed.
- **7th-decimal CCTP dust is retained, not swept.** `receive_cctp_settlement_v2` floors
  the real USDC SAC balance delta to 6 decimals exactly like `deposit_usdc` does, but
  (unlike `deposit_usdc`) there is no single depositor address to return the dust to, so
  it simply stays in the contract's real SAC balance, untracked by `settled_idle_usdc_6`
  — bounded at under 0.000001 USDC per settlement and strictly in the protocol's favor.
- **`CctpForwarder` is not used.** The hub (`mint-redeem-controller`) is itself the
  `mint_recipient` encoded in every inbound CCTP burn and already does its own internal
  local-mint-vs-remote-mint-auth routing after receiving funds, so calling
  `MessageTransmitter.receive_message` directly is simpler and sufficient —
  `CctpForwarder` exists for the case where the literal CCTP recipient differs from the
  final recipient, which doesn't apply here.
- **`circlefin/evm-cctp-contracts` (the real CCTP v2 Solidity package) is installed
  (`forge install circlefin/evm-cctp-contracts`) for reference/verification only — it is
  NOT imported into `RemoteRouter.sol`.** Every file in that package, all the way down
  (`TokenMessengerV2.sol`, `MessageTransmitterV2.sol`, `IMessageTransmitterV2.sol`, even
  its interfaces) is hard-pinned to exactly `pragma solidity 0.7.6` — not a caret range,
  the literal version. This project's own contracts are `pragma solidity ^0.8.24`, which
  has zero version overlap with `0.7.6`; a Solidity file can only be compiled together
  with files it imports if some single compiler version satisfies every pragma in that
  import graph, and here none does (confirmed empirically: `forge build` with a direct
  `import` of `evm-cctp-contracts/src/interfaces/v2/IMessageTransmitterV2.sol` fails with
  "No solc version exists that matches the version requirement: =0.7.6" while the rest of
  the project demands `^0.8.24`). This is a hard, structural incompatibility, not a
  style choice — it is exactly why `ICCTP.sol` stays a hand-written interface, verified
  signature-by-signature against that same real package's source rather than imported
  from it. (By contrast, `axelarnetwork/axelar-gmp-sdk-solidity`'s interfaces are
  `pragma solidity ^0.8.0`, which *is* compatible with `^0.8.24` — which is exactly why
  `RemoteRouter.sol` now imports those for real; see "What's now genuinely
  real-testnet-capable" above.)

---

## Flow walkthroughs

### Flow 1 — Deposit and bridge (EVM → Stellar → fUSD)

```
Alice (EVM)                   RemoteRouter              Stellar Hub
    │                              │                         │
    │── depositAndBridge(100 USDC)►│                         │
    │                              │── CCTP burn ───────────►│
    │                              │   (domain=27, hub vault)│
    │                              │                         │ record_inbound_settlement
    │                              │                         │ (balance-delta, not param)
    │                              │                         │ authorize_remote_mint
    │                              │◄── Axelar GMP ──────────│
    │                              │    RemoteMintAuth        │
    │                              │    {mintAuthId, alice,   │
    │                              │     100e6, expiry}       │
    │                              │ validateContractCall ✓   │
    │                              │ usedMintAuths[id]=true   │
    │                              │ fusd.mint(alice, 100e6)  │
    │◄── 100 fUSD ─────────────────│                         │
    │                              │── Axelar GMP ──────────►│
    │                              │   RemoteMintExecuted     │
    │                              │                         │ confirm_remote_mint_executed
```

**Key invariant**: `record_inbound_settlement` computes `net_received_6` as
`usdc_balance_after - usdc_balance_before` — the relayer cannot inflate the amount.

### Flow 2 — Redeem (EVM fUSD → Stellar USDC)

```
Alice (EVM)                   RemoteRouter              Stellar Hub
    │                              │                         │
    │── burnRemoteFusdAndRedeem ──►│                         │
    │   (150 fUSD, stellarAddr)    │                         │
    │                              │ fusd.burn(alice, 150)   │
    │                              │── CCTP burn ───────────►│
    │                              │   (USDC from reserve,   │
    │                              │    recipient=stellarAddr)│
    │                              │                         │ accept_spoke_burn
    │                              │                         │ burn_liability
    │                              │                         │ → USDC released to user
```

**Note**: The router must hold a USDC reserve matching circulating fUSD on the spoke.
In production, the hub funds this via rebalance. The PoC pre-funds the router in `setUp`.

### Flow 3 — Remote mint (Stellar-native deposit → EVM fUSD)

When a user deposits USDC directly on Stellar and wants fUSD on an EVM chain:

```
User (Stellar)           Stellar Hub               RemoteRouter (EVM)
    │                        │                           │
    │── deposit_usdc ────────►│                           │
    │                        │ record_local_deposit       │
    │                        │ authorize_remote_mint      │
    │                        │── Axelar GMP RemoteMintAuth►│
    │                        │                           │ execute()
    │                        │                           │ validates + mints fUSD
    │                        │◄── Axelar GMP MintExecuted─│
    │                        │ confirm_remote_mint_executed│
```

---

## Security properties demonstrated in the PoC

### CC-CRIT-1 — Balance-delta CCTP amount
`receive_cctp_settlement` / `record_inbound_settlement` does not accept `amount_6` from
the relayer. The credited amount is `usdc_balance_after - usdc_balance_before` computed
inside the same transaction as the `receiveMessage` call.

### CC-HIGH-1 — Route version binding
`execute_bridge_route`, `rebalance_to_strategy`, `rebalance_from_strategy` all require
a caller-supplied `route_version: u32`. The hub rejects calls where
`AllocationRoute.version != route_version`, preventing stale-route replays.

### CC-HIGH-2 — Fee version guard
`deposit_usdc` and `redeem_local` take `min_fee_version: u32`. If `active_fee_config.version
!= min_fee_version` the call reverts, so governance can safely raise fees knowing
in-flight transactions won't silently use stale rates.

### CC-HIGH-3 — Collateral release guard
`record_spoke_collateral_released` panics if `chain.pending_mint_auth_6 > 0`. A spoke
cannot release collateral while a mint authorization is still in flight (would break
the spoke-escrow accounting on the hub).

### CC-MED-1 — Fast-credit finalization without double-mint
When a final CCTP attestation arrives for a previously fast-credited transfer:
`pending_fast_credit_6` is decremented and `mint_allowance_6` is **not** incremented
(fUSD was already issued at fast-credit time; incrementing would allow a double-mint).

### CC-MED-2 — Stuck-ack governance recovery
`force_reconcile_mint_auth` lets governance mark a `MintAuth` as `Executed` without
the Axelar ack, provided `current_ledger > issued_ledger + mint_auth_ack_timeout_ledgers`.
Prevents permanent `pending_mint_auth_6` drift when Axelar permanently fails.

### CRIT-1 — Manager fee authority separation
`manager_set_fees` accepts only `mint_fee_bps` and `redeem_fee_bps`. The `fee_recipient`
field is set exclusively by the admin via a separate `set_fee_recipient` call. A
compromised manager key cannot redirect protocol fees.

### Solvency invariant
After every state mutation, `vault-accounting` calls `check_invariant_gs`:

```rust
// Basic solvency: total assets must cover all fUSD liabilities.
// Note: settled_idle has already been reduced by pending_outbound in
// burn_liability_for_redemption — no double-subtraction here.
let total_assets = settled_idle_usdc_6
    + settled_spoke_escrow_usdc_6
    + total_strategy_value_6;
let basic_solvency = total_assets >= total_liabilities_6;

// Liquidity floor: enough idle USDC to serve immediate redemptions.
let required_idle = total_liabilities_6 * required_reserve_bps / 10_000;
let liquidity_ok  = settled_idle_usdc_6 >= required_idle;

basic_solvency && liquidity_ok
```

If the invariant fails, the transaction panics — no state is committed.

---

## What the PoC intentionally omits

| Feature | Where to find the full spec |
|---------|----------------------------|
| GovernanceController (timelock, delay classes) | §7, CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md |
| Strategy allocation (bridge routes, yield) | §8–9 |
| Daily redeem limits and rollover | §6.4 |
| Yield epoch and performance fees | §6.5 |
| Fast-credit insurance reserve | §10.4 |
| Solana spoke | §11 |
| Emergency pause / circuit breaker | §7.3 |
| An off-chain CCTP relayer bot (polls Circle Iris, submits attestations) | "Real testnet wiring" above |
| `RemoteRouter.sol`'s own `depositAndBridge`/`burnRemoteFusdAndRedeem` CCTP *nonce* return value is a local PoC counter, not Circle's protocol nonce | "What's still simulated" above |

> Real CCTP v2 `receive_message`/`deposit_for_burn`/`receiveMessage` calls and real
> Axelar GMP `call_contract`/`validate_message`/`validateContractCall`/`pay_gas`/
> `payNativeGasForContractCall` calls are now wired against the actual deployed
> contracts (or, on the EVM side, the actual real upstream Solidity interfaces — see
> "Real testnet wiring: CCTP v2 + Axelar GMP" above) on **both the Stellar hub and the
> EVM spoke**. This describes the *code paths and interfaces* being real and
> testnet-addressable, not an actual executed transaction — see the note at the top of
> "Stellar Testnet Deployment" above: no cross-chain CCTP/Axelar round trip has been
> relayed on live testnet infrastructure yet. Only the off-chain relayer bot remains out
> of scope as a missing *component* — nothing in either contract assumes it exists;
> they only assume *something* eventually calls their receive entry points with a valid
> attestation/approval.

---

## Decimal reference

| Asset | Decimals | Notes |
|-------|----------|-------|
| Stellar USDC | 7 | Soroban native; floor to 6 at controller boundary |
| EVM USDC | 6 | Circle standard |
| Solana USDC | 6 | Circle standard |
| fUSD (all chains) | 6 | Hub accounting unit |

Conversion happens **only** at the `mint-redeem-controller` boundary when accepting
Stellar-native USDC deposits. All internal hub accounting and all cross-chain messages
use 6-decimal values.

---

## Build reproducibility

Every crate compiles standalone — none of the hub contracts depend on another crate's
pre-built WASM (each declares a hand-written `contractclient` interface for the other
contracts it calls, rather than importing a compiled ABI), so there is no required
build order.

```bash
# From repo root — builds and optimizes every Soroban crate with a cdylib target
stellar contract build --optimize
```

Since the `soroban-sdk 29.0.1` upgrade (2026-11-28), a bare
`cargo build --workspace --target wasm32v1-none --release` **hard-fails**
(`error: soroban-sdk requires stellar-cli v25.2.0+ to build a contract` — the SDK's
build script now requires the `stellar` CLI wrapper's build-metadata env vars, not raw
`cargo`). `stellar contract build --optimize` replaces the old two-step
`cargo build ... && stellar contract optimize --wasm ...` per-contract flow with one
command that builds and optimizes every crate in the workspace — `stellar contract
optimize` on its own still works but is itself now deprecated in favor of this.

> **`wasm32v1-none`, not `wasm32-unknown-unknown`.** On current Rust (1.94 as of
> writing), `wasm32-unknown-unknown` — with or without the older
> `-C target-feature=-reference-types` workaround — produces a module the Soroban host
> rejects at deploy time with `"reference-types not enabled: zero byte expected"`.
> `cargo test` never surfaces this (it runs natively, not through the wasm host) — only
> an actual deploy does. `wasm32v1-none` is Rust's dedicated target for exactly this
> case and is what `.cargo/config.toml` and every command above targets. Verified by
> deploying `defindex-adapter` and `xycloans-adapter` to Stellar testnet 2026-09-02 (see
> `docs/CROSS_CHAIN_FUSD_TECHNICAL_SPEC.md` §8.6).
