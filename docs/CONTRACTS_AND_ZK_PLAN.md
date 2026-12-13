# ZEIXUS RWA — Smart Contracts & Zero-Knowledge Engineering Plan

> **Owner:** Teammate 1 (`T1`) · **Chain:** Arbitrum Sepolia (`421614`) · **Solidity:** `^0.8.24` (Foundry `via_ir = true`) · **ZK:** Circom `2.1.6` + SnarkJS Groth16 (`pot14`)
> **Parent Plan:** [ZEIXUS_MASTER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/ZEIXUS_MASTER_PLAN.md)

---

## Part A — Environment & ZK Toolchain Setup (Phase 0)

### 1. Required Global & Project Dependencies
The machine already has `node v24.10.0`, `npm 11.6.1`, `forge/cast/anvil 1.6.0-v1.7.0`, and `cargo/rustc 1.95.0`. Install Circom and circuit JS dependencies once before Round 2 coding begins:

```bash
# 1. Install Circom 2.1.6 from source via Cargo
cargo install --git https://github.com/iden3/circom.git --tag v2.1.6
circom --version   # Expect: circom compiler 2.1.6

# 2. Initialize circuits workspace packages (at Round 2 start, Dec 18)
mkdir -p circuits/scripts circuits/test circuits/build
cd circuits
npm init -y
npm i snarkjs@0.7.4 circomlib@2.0.5 circomlibjs@0.1.7

# 3. Download Powers of Tau phase-2 ceremony (MUST be >= pot14 = 16,384 constraints!)
# WARNING: Do NOT use pot12 (4,096) — EdDSAPoseidonVerifier consumes ~5,800 constraints.
curl -L -o build/powersOfTau28_hez_final_14.ptau \
  https://storage.googleapis.com/zkevm/ptau/powersOfTau28_hez_final_14.ptau
```

### 2. Circom Fallback Rule (Zero-Stall Guarantee)
If OS compilation fails during setup, open `CredentialRegistry.sol` behind an `ICredentialRegistry` interface (`zkVerifiedReserveCap(uint256)` and `hasActiveCreditBoost(address)`) so a pure-Solidity `MerkleProof + ECDSA` fallback can swap in without modifying `RWAAssetVault.sol` or `ZeixusCreditPool.sol`. With `cargo 1.95.0` installed, Circom compiles cleanly.

---

## Part B — Unified Parameterized ZK Circuit (`circuits/`)

### 1. `circuits/rwa_credit_zk.circom` (Complete Source Spec)

Single circuit supporting **both** `attestationType = 0` (Custodian Proof-of-Reserve) and `attestationType = 1` (Borrower Credit LTV Boost):

```circom
pragma circom 2.1.6;

include "../node_modules/circomlib/circuits/eddsaposeidon.circom";
include "../node_modules/circomlib/circuits/poseidon.circom";
include "../node_modules/circomlib/circuits/comparators.circom";

template RwaCreditZK() {
    // --- Private Signals (NEVER leave prover's browser / custodian host) ---
    signal input metricValue;      // Type 0: vault reserve USD (6 dec); Type 1: monthly income (INR)
    signal input riskMetric;       // Type 0: unbacked liabilities; Type 1: historical defaults
    signal input expiry;           // Unix timestamp credential expires
    signal input subjectSecret;    // Random 248-bit trapdoor salt for nullifier
    signal input sigR8x;
    signal input sigR8y;
    signal input sigS;

    // --- Public Signals (Verified on Arbitrum Sepolia inside CredentialRegistry) ---
    signal input attestationType;  // 0 = Proof-of-Reserve, 1 = Borrower LTV Boost
    signal input assetId;          // 1 = zGOLD, 2 = zBOND, 0 = Borrower Boost
    signal input issuerPubKeyX;    // BabyJubJub X of trusted attestor
    signal input issuerPubKeyY;    // BabyJubJub Y of trusted attestor
    signal input minThreshold;     // Required metricValue floor
    signal input maxRiskAllowed;   // Required riskMetric ceiling
    signal input currentTimestamp; // Proof generation timestamp
    signal input subjectAddress;   // uint160(_msgSender()) anti-front-running binding
    signal input epochId;          // Registry epoch ID

    // --- Public Output (Placed at pubSignals[0] by Circom!) ---
    signal output nullifierHash;

    // 1. Constrain attestationType in {0, 1}
    attestationType * (attestationType - 1) === 0;

    // 2. Recompute Poseidon4 commitment & verify Attestor's BabyJubJub EdDSA signature
    component credHash = Poseidon(4);
    credHash.inputs[0] <== metricValue;
    credHash.inputs[1] <== riskMetric;
    credHash.inputs[2] <== expiry;
    credHash.inputs[3] <== subjectSecret;

    component sigCheck = EdDSAPoseidonVerifier();
    sigCheck.enabled <== 1;
    sigCheck.Ax <== issuerPubKeyX;
    sigCheck.Ay <== issuerPubKeyY;
    sigCheck.R8x <== sigR8x;
    sigCheck.R8y <== sigR8y;
    sigCheck.S <== sigS;
    sigCheck.M <== credHash.out;

    // 3. Selective-disclosure range checks (64-bit / 32-bit bounds prevent field wraparound)
    component metricCheck = GreaterEqThan(64);
    metricCheck.in[0] <== metricValue;
    metricCheck.in[1] <== minThreshold;
    metricCheck.out === 1;

    component riskCheck = LessEqThan(32);
    riskCheck.in[0] <== riskMetric;
    riskCheck.in[1] <== maxRiskAllowed;
    riskCheck.out === 1;

    component expiryCheck = GreaterEqThan(64);
    expiryCheck.in[0] <== expiry;
    expiryCheck.in[1] <== currentTimestamp;
    expiryCheck.out === 1;

    // 4. Bind subjectAddress & assetId into deterministic nullifier (stops mempool theft)
    component nullifier = Poseidon(5);
    nullifier.inputs[0] <== subjectSecret;
    nullifier.inputs[1] <== attestationType;
    nullifier.inputs[2] <== assetId;
    nullifier.inputs[3] <== epochId;
    nullifier.inputs[4] <== subjectAddress;
    nullifierHash <== nullifier.out;
}

component main {public [
    attestationType,
    assetId,
    issuerPubKeyX,
    issuerPubKeyY,
    minThreshold,
    maxRiskAllowed,
    currentTimestamp,
    subjectAddress,
    epochId
]} = RwaCreditZK();
```

### 2. `circuits/scripts/build_circuit.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p build ../contracts/src ../apps/web/public/zk

circom rwa_credit_zk.circom --r1cs --wasm --sym -o build
npx snarkjs r1cs info build/rwa_credit_zk.r1cs
npx snarkjs groth16 setup build/rwa_credit_zk.r1cs build/powersOfTau28_hez_final_14.ptau build/rwa_0000.zkey
npx snarkjs zkey contribute build/rwa_0000.zkey build/rwa_credit_zk_final.zkey --name="Zeixus Phase2" -v -e="zeixus-chainshift-2026-entropy"
npx snarkjs zkey export verificationkey build/rwa_credit_zk_final.zkey build/verification_key.json
npx snarkjs zkey export solidityverifier build/rwa_credit_zk_final.zkey ../contracts/src/Groth16Verifier.sol

cp build/rwa_credit_zk_js/rwa_credit_zk.wasm ../apps/web/public/zk/rwa_credit_zk.wasm
cp build/rwa_credit_zk_final.zkey ../apps/web/public/zk/rwa_credit_zk_final.zkey
cp build/verification_key.json ../apps/web/public/zk/verification_key.json
```

> **Note on `Groth16Verifier.sol` Pragma:** `snarkjs` emits `pragma solidity >=0.7.0 <0.9.0;`. Leave untouched or update to `pragma solidity ^0.8.24;` so Foundry builds uniformly without compiler version switching.

### 3. Circuit Verification Test (`circuits/test/circuit.test.mjs`)
Test 6 mandatory cases before touching contracts:
1. Valid Reserve Proof (`attestationType = 0`, `metricValue = 1_500_000_000_000`, `minThreshold = 1_000_000_000_000`) -> `groth16.verify === true`.
2. Valid Borrower LTV Boost (`attestationType = 1`, `metricValue = 185_000`, `minThreshold = 150_000`, `riskMetric = 0`) -> `groth16.verify === true`.
3. Tampered `metricValue` without re-signing -> witness fails at `sigCheck`.
4. `metricValue < minThreshold` -> witness fails at `metricCheck.out === 1`.
5. Expired `expiry < currentTimestamp` -> witness fails at `expiryCheck`.
6. Wrong `subjectAddress` in public inputs vs nullifier -> verification / contract check fails.

---

## Part C — Foundry Configuration & Inheritance Rules

### 1. `contracts/foundry.toml`
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc = "0.8.24"
optimizer = true
optimizer_runs = 200
via_ir = true

[rpc_endpoints]
arbitrum_sepolia = "${ARB_SEPOLIA_RPC_URL}"

[etherscan]
arbitrum_sepolia = { key = "${ARBISCAN_API_KEY}", url = "https://api-sepolia.arbiscan.io/api" }
```

### 2. Dependencies & Diamond-Inheritance Override Rules
Install: `forge install OpenZeppelin/openzeppelin-contracts@v5.1.0 --no-commit`

Every `ERC2771Context` contract (`MockUSDC`, `CredentialRegistry`, `RWAAssetVault`, `ZeixusCreditPool`) **must** explicitly override `Context` diamond methods:
```solidity
function _msgSender() internal view override(Context, ERC2771Context) returns (address) {
    return ERC2771Context._msgSender();
}
function _msgData() internal view override(Context, ERC2771Context) returns (bytes calldata) {
    return ERC2771Context._msgData();
}
function _contextSuffixLength() internal view override(Context, ERC2771Context) returns (uint256) {
    return ERC2771Context._contextSuffixLength();
}
```
And every contract combining `ERC1155` or `ERC1155Holder` with `AccessControl` **must** override `supportsInterface`:
```solidity
function supportsInterface(bytes4 interfaceId)
    public view override(ERC1155, AccessControl) // or (ERC1155Holder, AccessControl)
    returns (bool)
{
    return super.supportsInterface(interfaceId);
}
```
> **Invariant:** Zero occurrences of raw `msg.sender` inside access control, approvals, collateral attribution, or event sender fields across `ERC2771Context` contracts.

---

## Part D — Contract-by-Contract Detailed Specification

### Contract Directory & Cross-Contract Interaction Matrix

| Contract | Plain-English Role | Calls Out To (Callee & Exact Function) | Called By |
| :--- | :--- | :--- | :--- |
| **`ZeixusForwarder.sol`** | Gasless EIP-712 entry point (`execute` / `executeBatch`); appends real `_msgSender()`. | `MockUSDC`, `CredentialRegistry`, `RWAAssetVault`, `ZeixusCreditPool` (whitelisted selectors) | `/api/relay` (or any permissionless submitter) |
| **`MockUSDC.sol`** | 6-dec testnet dollar (`faucet()`, `approve()`, `mintTestSeed()`). | None (leaf ERC-20 token) | Users via Forwarder; `RWAAssetVault` & `ZeixusCreditPool` (`safeTransfer*`, `forceApprove`) |
| **`MockPriceFeed.sol`** | Chainlink-compatible USD prices (`zGOLD = $85`, `zBOND = $100`) + shock simulator. | None (leaf oracle) | `RWAAssetVault` (`getAssetPrice`); `ZeixusCreditPool` (`getAssetPrice`); `ORACLE_ADMIN_ROLE` (`simulateMarketShock`, `resetPrices`) |
| **`Groth16Verifier.sol`** | Auto-generated BN254 pairing verifier for 256-byte ZK proofs. | None (pure `view` math) | `CredentialRegistry` (`verifyProof(pA, pB, pC, pubSignals)`) |
| **`CredentialRegistry.sol`** | Validates Groth16 proofs + issuer keys + nullifiers; stores Reserve Caps & LTV Boosts. | `Groth16Verifier.verifyProof(...)` | Users/Custodian via Forwarder (`verifyAndRecordProof`); `RWAAssetVault` (`zkVerifiedReserveCap`); `ZeixusCreditPool` (`hasActiveCreditBoost`) |
| **`RWAAssetVault.sol`** | Fractional `ERC-1155` `zGOLD` & `zBOND` mint/redeem + `5.20%` APY index + reserves. | `CredentialRegistry.zkVerifiedReserveCap()`, `MockPriceFeed.getAssetPrice()`, `MockUSDC.safeTransfer*` | Users via Forwarder (`buyFractionalAsset`, `redeemAsset`, `claimBondYield`); `ZeixusCreditPool` (`safeTransferFrom`, `syncYieldIndex`, `yieldPerTokenStored`, `claimCollateralYieldTo`, `fundYieldReserve`) |
| **`ZeixusCreditPool.sol`** | Lending pool (`supply`/`withdraw`), collateral lock, LTV borrow, `harvestYieldToDebt`, QR `borrowAndPay` & `payDirect`, `liquidate`. | `CredentialRegistry.hasActiveCreditBoost()`, `MockPriceFeed.getAssetPrice()`, `RWAAssetVault` (`safeTransferFrom`, `syncYieldIndex`, `claimCollateralYieldTo`, `fundYieldReserve`), `MockUSDC` (`forceApprove`, `safeTransfer*`) | Borrowers, LPs, Payers, & Liquidators via Forwarder |

```mermaid
sequenceDiagram
    autonumber
    actor User as Passkey User (0 ETH)
    participant Fwd as ZeixusForwarder
    participant Reg as CredentialRegistry
    participant ZK as Groth16Verifier
    participant Oracle as MockPriceFeed
    participant Vault as RWAAssetVault
    participant Pool as ZeixusCreditPool
    participant USDC as MockUSDC

    Note over User,USDC: 1. Privacy Credit Boost (PS-04) & Fractional RWA Purchase (PS-03)
    User->>Fwd: execute(verifyAndRecordProof)
    Fwd->>Reg: verifyAndRecordProof(pA,pB,pC,pubSignals) [_msgSender()=User]
    Reg->>ZK: verifyProof(...)
    ZK-->>Reg: true -> sets creditBoostExpiry[User] (+5% LTV)

    User->>Fwd: executeBatch([USDC.approve, Vault.buyFractionalAsset])
    Fwd->>USDC: approve(Vault, amount) [_msgSender()=User]
    Fwd->>Vault: buyFractionalAsset(ASSET_BOND, amount)
    Vault->>Reg: zkVerifiedReserveCap(ASSET_BOND)
    Vault->>Oracle: getAssetPrice(ASSET_BOND)
    Vault->>USDC: safeTransferFrom(User, Vault, amount)
    Vault-->>User: _mint ERC-1155 zBOND shares

    Note over User,USDC: 2. Lock Collateral, Borrow-to-Pay QR (PS-01) & Self-Repaying Yield
    User->>Fwd: executeBatch([setApprovalForAll, depositCollateral, borrowAndPay])
    Fwd->>Pool: depositCollateral(ASSET_BOND, units)
    Pool->>Vault: syncYieldIndex() + safeTransferFrom(User, Pool, units)
    Fwd->>Pool: borrowAndPay(Merchant, payAmt, ref)
    Pool->>Reg: hasActiveCreditBoost(User) (+500 bps LTV)
    Pool->>Oracle: getAssetPrice(...) -> verify Debt <= MaxBorrow
    Pool->>USDC: safeTransfer(Merchant, payAmt) + emit PaymentReceiptIssued

    User->>Fwd: execute(harvestYieldToDebt)
    Fwd->>Pool: harvestYieldToDebt()
    Pool->>Vault: claimCollateralYieldTo(Pool, earned)
    Vault->>USDC: safeTransfer(Pool, paid) -> reduces User debt
```

### Contract 1: `contracts/src/ZeixusForwarder.sol`
- **Inheritance:** `ERC2771Forwarder("ZeixusForwarder")` (OpenZeppelin v5).
- **Capabilities:** Supports both single `execute(ForwardRequestData calldata request)` and batched `executeBatch(ForwardRequestData[] calldata requests, address payable refundReceiver)` (enabling 1-click `setApprovalForAll + depositCollateral + borrowAndPay`).

---

### Contract 2: `contracts/src/MockUSDC.sol`
- **Inheritance:** `ERC20("Zeixus Mock USDC", "mUSDC")`, `ERC2771Context(trustedForwarder)`, `Ownable(msg.sender)`.
  *(Note: `ERC20`, `ERC2771Context`, and `Ownable` all inherit `Context`; override `_msgSender()`, `_msgData()`, and `_contextSuffixLength()` with `override(Context, ERC2771Context)`.)*
- **Decimals:** `override public pure returns (uint8) { return 6; }`.
- **State:** `uint256 public constant FAUCET_AMOUNT = 10_000 * 1e6;` (`10,000 mUSDC`), `uint256 public constant FAUCET_COOLDOWN = 1 hours;`, `mapping(address => uint256) public lastFaucetAt;`.
- **Functions:**
  - `faucet()` (external): Checks `block.timestamp >= lastFaucetAt[_msgSender()] + FAUCET_COOLDOWN` (or allows first claim when `0`), updates `lastFaucetAt[_msgSender()] = block.timestamp`, calls `_mint(_msgSender(), FAUCET_AMOUNT)`.
  - `mintTestSeed(address to, uint256 amount) external onlyOwner`: Seeds initial `$250k` test liquidity into LP Pool, Yield Reserve, and Redemption Buffer during `bootstrap_testnet.ts`.

---

### Contract 3: `contracts/src/MockPriceFeed.sol`
- **Inheritance:** `AccessControl`.
- **Roles:** `DEFAULT_ADMIN_ROLE`, `ORACLE_ADMIN_ROLE`.
- **Interface Compatibility:** Implements `AggregatorV3Interface`-style `latestRoundData()` for any asset plus asset-keyed `getAssetPrice(uint256 assetId)`.
- **Storage:**
  ```solidity
  struct FeedData {
      uint80 roundId;
      int256 price8;      // 8 decimals: zGOLD = 85_00000000 ($85/g), zBOND = 100_00000000 ($100)
      uint256 updatedAt;
  }
  mapping(uint256 => FeedData) public feeds;
  uint256 public constant MAX_ORACLE_AGE = 24 hours;
  ```
- **Functions:**
  - `getAssetPrice(uint256 assetId) external view returns (int256 price8)`: Requires `price8 > 0` and `block.timestamp - updatedAt <= MAX_ORACLE_AGE` (`error StaleOraclePrice()`).
  - `latestRoundData(uint256 assetId)` -> `(uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound)`.
  - `simulateMarketShock(uint256 assetId, uint256 bpsChange, bool isDrop)` (`onlyRole(ORACLE_ADMIN_ROLE)`): Requires `bpsChange <= 6000` (bounded max 60% single shock) and new price `>= 1e8` (`$1` floor), updates `roundId++` and `updatedAt = block.timestamp`, emits `PriceUpdated(assetId, oldPrice, newPrice, block.timestamp)`.
  - `resetPrices()` (`onlyRole(ORACLE_ADMIN_ROLE)`): Restores `zGOLD = 85_00000000`, `zBOND = 100_00000000`, refreshes `updatedAt`.

---

### Contract 4: `contracts/src/CredentialRegistry.sol`
- **Inheritance:** `ERC2771Context`, `AccessControl`.
- **Roles:** `DEFAULT_ADMIN_ROLE`, `ISSUER_ADMIN_ROLE`, `CUSTODIAN_ROLE` (all 3 granted to deployer in constructor).
- **Storage:**
  ```solidity
  bytes32 public constant ISSUER_ADMIN_ROLE = keccak256("ISSUER_ADMIN_ROLE");
  bytes32 public constant CUSTODIAN_ROLE = keccak256("CUSTODIAN_ROLE");
  IGroth16Verifier public immutable verifier;
  uint256 public currentEpochId = 1;
  mapping(bytes32 => bool) public trustedIssuerKeys;       // keccak256(abi.encode(pubKeyX, pubKeyY))
  mapping(uint256 => bool) public usedNullifiers;
  mapping(uint256 => uint256) public zkVerifiedReserveCap; // assetId => 6-dec USD reserve cap
  mapping(address => uint256) public creditBoostExpiry;    // user => expiry unix ts
  uint256 public constant PROOF_FRESHNESS_WINDOW = 1 hours;
  uint256 public constant BOOST_DURATION = 30 days;
  ```
- **Function `verifyAndRecordProof(uint256[2] calldata pA, uint256[2][2] calldata pB, uint256[2] calldata pC, uint256[10] calldata pubSignals)`:**
  1. Extract sender: `address sender = _msgSender();`
  2. Check `pubSignals[8] == uint256(uint160(sender))` (`error SenderMismatch()`).
  3. Check `trustedIssuerKeys[keccak256(abi.encode(pubSignals[3], pubSignals[4]))]` (`error UntrustedIssuer()`).
  4. Check `pubSignals[9] == currentEpochId` (`error InvalidEpoch()`).
  5. Check `pubSignals[7] <= block.timestamp + 60 && pubSignals[7] + PROOF_FRESHNESS_WINDOW >= block.timestamp` (`error ProofTimestampStale()`).
  6. Check `!usedNullifiers[pubSignals[0]]` (`error NullifierAlreadyUsed()`).
  7. Verify Groth16: `require(verifier.verifyProof(pA, pB, pC, pubSignals), "Invalid Groth16 proof");`
  8. Mark `usedNullifiers[pubSignals[0]] = true;`
  9. Route by `attestationType = pubSignals[1]`:
     - **If `0` (ZK Proof-of-Reserve):** Require `hasRole(CUSTODIAN_ROLE, sender)` (`error NotCustodian()`), `pubSignals[2] == 1 || pubSignals[2] == 2`, and `pubSignals[6] == 0` (`maxRiskAllowed == 0`); set `zkVerifiedReserveCap[pubSignals[2]] = pubSignals[5];` emit `ReserveProofVerified(pubSignals[2], pubSignals[5], pubSignals[0], sender)`.
     - **If `1` (ZK Borrower Credit Boost):** Open to any borrower; require `pubSignals[5] >= 150_000` (`minThreshold >= ₹1.5L/mo`) and `pubSignals[6] == 0`; set `creditBoostExpiry[sender] = block.timestamp + BOOST_DURATION;` emit `CreditBoostVerified(sender, creditBoostExpiry[sender], pubSignals[0])`.
- **View:** `hasActiveCreditBoost(address user) external view returns (bool)` returns `creditBoostExpiry[user] >= block.timestamp`.

---

### Contract 5: `contracts/src/RWAAssetVault.sol`
- **Inheritance:** `ERC1155`, `ERC2771Context`, `ReentrancyGuard`, `AccessControl`.
- **Constants & State:**
  - `uint256 public constant ASSET_GOLD = 1;`, `uint256 public constant ASSET_BOND = 2;`
  - `uint256 public constant MIN_INVEST_USDC = 5 * 1e6;`, `uint256 public constant BOND_APY_BPS = 520;`
  - `uint256 public constant BOND_FACE_USD6 = 100 * 1e6;`
  - `IERC20 public immutable stablecoin;` (`MockUSDC`)
  - `CredentialRegistry public immutable registry;`
  - `MockPriceFeed public immutable priceFeed;`
  - `address public creditPool;` (`onlyRole(DEFAULT_ADMIN_ROLE)` sets once)
  - `mapping(uint256 => uint256) public totalSupply;` (explicit supply tracker for ERC-1155 IDs `1` and `2`)
  - `uint256 public redemptionLiquidityPool;` (6-dec `mUSDC` backing redemptions)
  - `uint256 public yieldAndRedemptionReserve;` (6-dec `mUSDC` paying `zBOND` yield)
  - **Yield Accumulator:**
    - `uint256 public yieldPerTokenStored;` (scaled `1e36`: `100_000000 * 1e18` per year * `520 / 10000`)
    - `uint256 public lastYieldUpdate;`
    - `mapping(address => uint256) public userYieldCheckpoint;`
    - `mapping(address => uint256) public pendingBondYield;`
- **Core Functions:**
  - `syncYieldIndex() public`:
    ```solidity
    uint256 dt = block.timestamp - lastYieldUpdate;
    if (dt > 0) {
        if (totalSupply[ASSET_BOND] > 0) {
            uint256 delta = Math.mulDiv(BOND_FACE_USD6 * 1e18 * BOND_APY_BPS, dt, 10_000 * 365 days);
            yieldPerTokenStored += delta;
        }
        lastYieldUpdate = block.timestamp;
    }
    ```
  - `buyFractionalAsset(uint256 assetId, uint256 usdcAmount) external nonReentrant`:
    1. Validate `assetId == ASSET_GOLD || assetId == ASSET_BOND` and `usdcAmount >= MIN_INVEST_USDC`.
    2. Compute `price8 = uint256(priceFeed.getAssetPrice(assetId))` and `units = Math.mulDiv(usdcAmount, 1e20, price8)`.
    3. Compute `newMintedUsd6 = getAssetValueUSD6(assetId, totalSupply[assetId] + units)`.
    4. Require `newMintedUsd6 <= registry.zkVerifiedReserveCap(assetId)` (`error ReserveCapExceeded()`).
    5. Effects: `totalSupply[assetId] += units; redemptionLiquidityPool += usdcAmount;`
    6. Interactions: `stablecoin.safeTransferFrom(_msgSender(), address(this), usdcAmount); _mint(_msgSender(), assetId, units, "");`
    7. Emit `AssetMinted(_msgSender(), assetId, units, usdcAmount)`.
  - `redeemAsset(uint256 assetId, uint256 units) external nonReentrant`:
    1. Validate `units > 0` and compute `payout6 = getAssetValueUSD6(assetId, units)`.
    2. Require `payout6 <= redemptionLiquidityPool` (`error InsufficientRedemptionLiquidity()`).
    3. Effects: `totalSupply[assetId] -= units; redemptionLiquidityPool -= payout6; _burn(_msgSender(), assetId, units);`
    4. Interaction: `stablecoin.safeTransfer(_msgSender(), payout6);`
    5. Emit `AssetRedeemed(_msgSender(), assetId, units, payout6)`.
  - `_update(from, to, ids, values) internal override`:
    - Before `super._update(...)`, calls `syncYieldIndex()`. Loops `i = 0 .. ids.length - 1`: when `ids[i] == ASSET_BOND`:
      - **CRITICAL OZ v5 GUARD:** `balanceOf(address(0), id)` reverts with `ERC1155InvalidOwner`! Always check `from != address(0) && from != creditPool` BEFORE reading `balanceOf(from, ASSET_BOND)` and updating `pendingBondYield[from]` + `userYieldCheckpoint[from] = yieldPerTokenStored;`.
      - Same guard for `to`: `if (to != address(0) && to != creditPool)` update `pendingBondYield[to]` and `userYieldCheckpoint[to] = yieldPerTokenStored`.
    - *(Why skip `creditPool`? `ZeixusCreditPool` tracks per-borrower locked `zBOND` yield independently so Alice & Bob's yield never mixes!)*
  - `claimBondYield() external nonReentrant`: Transfers `min(pending, yieldAndRedemptionReserve)` to `_msgSender()`.
  - `claimCollateralYieldTo(address to, uint256 requestedAmount6) external nonReentrant returns (uint256 paid)`: Restricted to `creditPool`; caps to `yieldAndRedemptionReserve`, decrements reserve, transfers `paid` `mUSDC` to `to` (`ZeixusCreditPool`) to pay down the borrower's debt!
  - `fundYieldReserve(uint256 amount) external nonReentrant`: Calls `stablecoin.safeTransferFrom(_msgSender(), address(this), amount)` and increments `yieldAndRedemptionReserve += amount`.
  - `fundRedemptionBuffer(uint256 amount) external nonReentrant`: Calls `stablecoin.safeTransferFrom(_msgSender(), address(this), amount)` and increments `redemptionLiquidityPool += amount` (adds buffer headroom when RWA prices appreciate).

---

### Contract 6: `contracts/src/ZeixusCreditPool.sol`
- **Inheritance:** `ERC1155Holder`, `ERC2771Context`, `ReentrancyGuard`, `AccessControl`.
- **Storage:**
  ```solidity
  uint256 public constant RAY = 1e27;
  uint256 public constant BPS = 10_000;
  uint256 public constant VIRTUAL_SHARES = 1e6;
  uint256 public constant VIRTUAL_ASSETS = 1e6;

  uint256 public borrowIndex = RAY;
  uint256 public lastAccrualTime;
  uint256 public totalScaledDebt;
  uint256 public totalPoolAssets;        // Cash + Accrued LP Interest + Active Debt
  uint256 public totalCash;              // Actual liquid MockUSDC in pool
  uint256 public totalPoolShares;
  uint256 public pendingReserveSpread;   // Flushed safely to RWAAssetVault whenever totalCash >= cut

  mapping(address => uint256) public lpShares;
  mapping(address => uint256) public userScaledDebt;
  mapping(address => mapping(uint256 => uint256)) public collateral; // user => assetId => units
  mapping(address => uint256) public collateralYieldCheckpoint;      // user => rwaVault.yieldPerTokenStored
  mapping(address => uint256) public pendingCollateralYield;         // user => 6-dec accrued mUSDC
  ```
- **Risk Config Struct (`mapping(uint256 => RiskConfig) public riskConfigs`):**
  - `zGOLD (1)`: `baseLtvBps = 6500`, `boostBps = 500`, `liqThresholdBps = 7800`, `liqBonusBps = 800`
  - `zBOND (2)`: `baseLtvBps = 8000`, `boostBps = 500`, `liqThresholdBps = 8800`, `liqBonusBps = 500`
- **Critical Internal Hooks:**
  1. `_accrueInterest()`: Updates `borrowIndex` using `getBorrowAPR()`, credits `85%` of interest to `totalPoolAssets` and `15%` to `pendingReserveSpread`. Flushes `cut = min(pendingReserveSpread, totalCash)` by updating `pendingReserveSpread -= cut; totalCash -= cut;`, calling `stablecoin.forceApprove(address(rwaVault), cut)`, and calling `rwaVault.fundYieldReserve(cut)` (never fails at 100% utilization or zero allowance!).
  2. `_syncUserCollateralYield(address user)`: Calls `rwaVault.syncYieldIndex()`, computes `delta = rwaVault.yieldPerTokenStored() - collateralYieldCheckpoint[user]`, adds `Math.mulDiv(collateral[user][ASSET_BOND], delta, 1e36)` to `pendingCollateralYield[user]`, sets `collateralYieldCheckpoint[user] = rwaVault.yieldPerTokenStored()`.
  3. `_userDebtUSD18(address user)`: `actualDebt6 = Math.mulDiv(userScaledDebt[user], borrowIndex, RAY); return actualDebt6 * 1e12;`
  4. `_accountMetrics(address user)`: Returns `(totalCollUSD18, maxBorrowUSD18, weightedLiqUSD18, debtUSD18, healthFactor18)` incorporating `registry.hasActiveCreditBoost(user)` (`+500 bps` LTV!).
- **Key External Functions (`_msgSender()` everywhere + `nonReentrant`):**
  - `supply(uint256 amount)`: `_accrueInterest()`, mint `shares = Math.mulDiv(amount, totalPoolShares + VIRTUAL_SHARES, totalPoolAssets + VIRTUAL_ASSETS)`, update balances, `safeTransferFrom`.
  - `withdraw(uint256 shares)`: `_accrueInterest()`, compute `assets = Math.mulDiv(shares, totalPoolAssets + VIRTUAL_ASSETS, totalPoolShares + VIRTUAL_SHARES)`, require `assets <= totalCash`, burn shares, `safeTransfer`.
  - `depositCollateral(uint256 assetId, uint256 units)`: `_syncUserCollateralYield(_msgSender())`, update `collateral[_msgSender()][assetId] += units`, `rwaVault.safeTransferFrom(_msgSender(), address(this), assetId, units, "")`.
  - `withdrawCollateral(uint256 assetId, uint256 units)`: `_accrueInterest()`, `_syncUserCollateralYield(_msgSender())`, subtract `collateral`, require post-withdraw `debtUSD18 <= maxBorrowUSD18` (strict LTV guard!).
  - `borrow(uint256 amount6)` & `borrowAndPay(address merchant, uint256 amount6, bytes32 invoiceRef)` & `payDirect(address merchant, uint256 amount6, bytes32 invoiceRef)`:
    - Shared internal `_executeBorrow(address borrower, address recipient, uint256 amount6)`: `_accrueInterest()`, require `amount6 <= totalCash`, mint `scaledDebt = Math.mulDiv(amount6, RAY, borrowIndex)`, require `newDebtUSD18 <= maxBorrowUSD18`, decrement `totalCash`, transfer `amount6` to `recipient`.
    - `borrowAndPay` calls `_executeBorrow(_msgSender(), merchant, amount6)` and emits `PaymentReceiptIssued(_msgSender(), merchant, amount6, invoiceRef, true, block.timestamp)`.
    - `payDirect` (`nonReentrant`) validates `merchant != address(0) && amount6 > 0`, transfers `stablecoin.safeTransferFrom(_msgSender(), merchant, amount6)`, and emits `PaymentReceiptIssued(_msgSender(), merchant, amount6, invoiceRef, false, block.timestamp)` so direct wallet payments also appear in `/pay` & `/verify` receipts!
  - `repay(uint256 amount6)` & `harvestYieldToDebt()`:
    - `harvestYieldToDebt()`: `_accrueInterest()`, `_syncUserCollateralYield(user)`, pulls `paid = rwaVault.claimCollateralYieldTo(address(this), min(pendingCollateralYield[user], actualDebt6))`, reduces `pendingCollateralYield[user] -= paid`, increases `totalCash += paid`, reduces `userScaledDebt[user]` by exact repaid amount, emits `YieldAppliedToDebt(user, paid)`.
  - `liquidate(address borrower, uint256 assetId, uint256 repayAmount6)`:
    - `_accrueInterest()`, `_syncUserCollateralYield(borrower)`, require `healthFactor18 < 1e18`.
    - Determine `closeFactor = healthFactor18 < 0.95e18 ? 10_000 : 5_000`; clamp `actualRepay = min(repayAmount6, Math.mulDiv(debt6, closeFactor, BPS))`.
    - Compute collateral to seize with `liqBonusBps`: `rawSeizeUnits = Math.mulDiv(actualRepay * (BPS + bonusBps) / BPS, 1e20, price8)`.
    - **Underwater Bad-Debt Clamp:** If `rawSeizeUnits > collateral[borrower][assetId]`, clamp `seized = collateral[borrower][assetId]` and scale `actualRepay` proportionally (or clear remaining debt if all collateral across both assets is 0 so bad debt never traps the pool).
    - Pull `actualRepay` from liquidator (`totalCash += actualRepay`), transfer `seized` ERC-1155 collateral to liquidator (`_msgSender()`).

---

## Part E — Deployment & Foundry Test Suite

### 1. Deployment Sequence (`contracts/script/Deploy.s.sol`)
1. Deploy `ZeixusForwarder`.
2. Deploy `MockUSDC(address(forwarder))`.
3. Deploy `MockPriceFeed()`.
4. Deploy `Groth16Verifier`.
5. Deploy `CredentialRegistry(address(verifier), address(forwarder))` and register `(TRUSTED_ATTESTOR_PUBKEY_X, Y)`.
6. Deploy `RWAAssetVault(address(usdc), address(registry), address(priceFeed), address(forwarder))`.
7. Deploy `ZeixusCreditPool(address(usdc), address(rwaVault), address(registry), address(priceFeed), address(forwarder))`.
8. Call `rwaVault.setCreditPool(address(creditPool))`.
9. Write all deployed addresses + `block.number` to `contracts/deployments/421614.json`.

### 2. Exhaustive Test Matrix (`contracts/test/ZeixusProtocol.t.sol`)
- `test_GaslessOnboardingAndBatch()`: Simulate `ZeixusForwarder.execute` (`MockUSDC.faucet()`) + `executeBatch` (`approve + buyFractionalAsset + setApprovalForAll + depositCollateral + borrowAndPay`) with `0 ETH` on user EOA.
- `test_ReserveCapEnforcement()`: Attempt `buyFractionalAsset` above `zkVerifiedReserveCap` -> must revert `ReserveCapExceeded()`; verify non-custodian calling Reserve Proof reverts `NotCustodian()`, while custodian Groth16 Reserve Proof raises cap and allows mint.
- `test_LtvBoostAndFrontRunRejection()`: Verify `hasActiveCreditBoost` upgrades `zGOLD` max LTV from `65% -> 70%`; verify another address submitting same proof reverts `SenderMismatch()`, and replay reverts `NullifierAlreadyUsed()`.
- `test_YieldAttributionFairness_AliceVsBob()`: Alice locks `100 zBOND` at `t = 0`, warps `30 days`, Bob locks `100 zBOND` at `t = 30d`, warps `30 days`; verify Alice earns 2x Bob's yield (`harvestYieldToDebt()`) with zero cross-user theft.
- `test_RedemptionReserveInsolvencyGuard()`: Confirm `redeemAsset()` reverts cleanly with `InsufficientRedemptionLiquidity()` rather than breaking protocol solvency, and succeeds when funded.
- `test_MarketShockAndUnderwaterLiquidation()`: Simulate `-30%` and `-50%` gold crashes via `MockPriceFeed.simulateMarketShock()`, verify `HF < 1.0` allows partial (`50%`) and full (`100%` when `HF < 0.95`) liquidation without revert.
- `testFuzz_PoolShareInflationProtection(uint256 attackerDonation, uint256 victimDeposit)`: Verify `1e6` virtual offset prevents 1-wei LP share inflation attacks.
- `test_UtilizationReserveAt100Percent()`: Verify `_accrueInterest()` does NOT revert when `totalCash == 0` (`100%` utilization) and flushes `pendingReserveSpread` once `repay()` restores cash.

**Commands:**
```bash
cd contracts
forge build
forge test -vvv
forge coverage --report summary
```
