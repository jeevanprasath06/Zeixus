# ZEIXUS RWA — Master Architecture & Execution Plan

> **ChainShift 2026: Web3 Hackathon (Hack4Hack)**
> - **Primary Track:** `PS-03 · DeFi and real-world assets`
> - **Fused Tracks:** `PS-04 (ZK Proof-of-Reserve & Private LTV Boost)` · `PS-01 (Borrow-to-Pay Gasless QR & Receipts)` · `PS-05 (Zero-Key Email + Passkey Onboarding)`
> - **Target Network:** Arbitrum Sepolia (`Chain ID: 421614`)
> - **Team:** 2 Builders (`T1`: Smart Contracts & ZK · `T2`: Backend/Relayer & Frontend/Pitch)
> - **Domain Sub-Plans:**
>   1. [CONTRACTS_AND_ZK_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/CONTRACTS_AND_ZK_PLAN.md)
>   2. [BACKEND_AND_RELAYER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/BACKEND_AND_RELAYER_PLAN.md)
>   3. [FRONTEND_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/FRONTEND_PLAN.md)

---

## 1. Executive Thesis & Hack4Hack Rubric Mapping

### 1.1 Wide Real-World Problem
Over **$13T in physical gold** and **$100T+ in sovereign/corporate bonds** sit fragmented and economically unproductive for everyday people:
1. **Access & Minimum Barrier:** Sovereign Treasury yield (~4%–7% APY) is locked behind brokerages and high minimums, while middle-class households hold physical gold earning **0%**.
2. **Predatory Credit & Forced Asset Sales:** When families or small businesses need emergency liquidity, they either liquidate appreciating assets or pay **20%–36% APR** to pawnshops and micro-lenders.
3. **Opaque RWA Reserves & Web3 Friction:** Existing RWA platforms require seed phrases, gas tokens, and blind trust in PDF reserve audits, while public blockchains expose borrowers' financial details.

### 1.2 The Zeixus Solution
**Zeixus RWA** turns fractional real-world assets (**`zGOLD`** vaulted gold and **`zBOND`** fractional Treasury yield notes, starting at **$5**) into **productive, self-repaying collateral**:
- Minting is strictly gated onchain by **Groth16 ZK Proof-of-Reserve (`attestationType = 0`)**.
- Borrowers pledge `zGOLD` / `zBOND` to borrow `MockUSDC` at deterministic risk-weighted LTVs (`65%` / `80%`), unlock a **+5% LTV Boost** (`70%` / `85%`) via in-browser **ZK Private Credit Proofs (`attestationType = 1`)** without revealing income or PII, and sweep `zBOND`'s **5.20% APY** straight toward paying down their debt (**Self-Repaying Credit Line**).
- Users onboard in **< 45 seconds** with a **100% self-contained Email + WebAuthn Passkey Embedded Wallet** (zero 3rd-party auth keys, zero seed phrases) and can **Borrow-and-Pay** any merchant QR code in a single atomic gasless transaction.

### 1.3 Hack4Hack 100-Point Scoring Alignment

| Criterion | Weight | Zeixus Execution Lever |
| :--- | :--- | :--- |
| **Problem fit & real-world impact** | **25** | Replaces 24–36% pawnshop debt & 0%-yield idle savings with $5+ T-bill yield + Borrow-to-Pay QR in local INR/USD framing. |
| **Onchain design & security** | **25** | ZK Proof-of-Reserve mint cap, `EdDSAPoseidonVerifier` in Circom, `borrowIndex` ray math, `1e6` virtual-share offset, `yieldPerTokenStored`, `latestRoundData()` staleness guard, underwater liquidation clamping, strict `ERC2771Context` `_msgSender()`. |
| **Working demo & UX** | **20** | Sub-45s Passkey signup -> gasless `mUSDC` drip -> 1-click `executeBatch` collateral/pay -> live Market Shock liquidation simulator on Arbitrum Sepolia (~250ms finality). |
| **Innovation** | **15** | Single parameterized Circom circuit for Reserve + Credit Boost + Self-Repaying `zBOND` Yield-to-Debt + Atomic `borrowAndPay()` QR. |
| **Presentation** | **15** | Private-vs-Onchain ZK Inspector, Pawnshop-Savings INR/USD Gauge, and crisp <3m video + 5m live pitch. |

---

## 2. Master System Architecture & Cross-Module Source of Truth

> **Strict Rule:** Every constant, struct field, function selector, `pubSignals` index, and API schema below is canonical across `CONTRACTS_AND_ZK_PLAN.md`, `BACKEND_AND_RELAYER_PLAN.md`, and `FRONTEND_PLAN.md`. Never alter one side without updating all matching layers.

### 2.1 End-to-End Topology

```mermaid
flowchart TB
    subgraph M1["Module 1: Passkey Embedded Wallet (PS-05)"]
        UI["Next.js App (localhost / HTTPS)"] -->|"WebAuthn PRF / CryptoKey Fallback"| IDB["IndexedDB AES-GCM-256 Signer"]
        IDB -->|"Signs EIP-712 ForwardRequest / executeBatch"| HOOK["useRelayedWrite()"]
    end

    subgraph M2["Module 2: Self-Hosted Gasless Relayer (ERC-2771)"]
        HOOK -->|"POST /api/relay"| RELAY["Relayer API (Allowlist + Pending Nonce + Multi-RPC)"]
        RELAY -->|"Sponsored Arb Sepolia Gas"| FWD["ZeixusForwarder.sol (ERC2771Forwarder)"]
    end

    subgraph M3["Module 3: Unified Parameterized ZK Engine (PS-04)"]
        ATT["POST /api/attestor/issue (EdDSA)"] -->|"Type 0: Reserve | Type 1: Credit"| WASM["Browser snarkjs WASM (rwa_credit_zk.circom)"]
        WASM -->|"Groth16 Proof + pubSignals[0..9]"| REG["CredentialRegistry.sol + Groth16Verifier.sol"]
    end

    subgraph M4["Module 4: RWA Vault & Self-Repaying Credit Pool (PS-03)"]
        FWD -->|"_msgSender() = User"| VAULT["RWAAssetVault.sol (ERC-1155: zGOLD & zBOND)"]
        FWD -->|"_msgSender() = User"| POOL["ZeixusCreditPool.sol (ERC1155Holder)"]
        REG -->|"zkVerifiedReserveCap[assetId]"| VAULT
        REG -->|"hasActiveCreditBoost[user] (+5% LTV)"| POOL
        VAULT -->|"Collateral Lock + yieldPerTokenStored"| POOL
        ORACLE["MockPriceFeed.sol (latestRoundData + Shock)"] -->|"USD Prices & HF"| POOL
    end

    subgraph M5["Module 5: Borrow-to-Pay QR & Public Verifier (PS-01)"]
        POOL -->|"borrowAndPay() + PaymentReceiptIssued"| PAY["/pay QR & /verify Explorer (chunked getLogs)"]
    end
```

### 2.2 Canonical Protocol Constants & Risk Parameters

| Parameter | Value | Precision / Units | Enforced In |
| :--- | :--- | :--- | :--- |
| `CHAIN_ID` | `421614` | Arbitrum Sepolia | Relayer, Forwarder, Frontend |
| `ASSET_GOLD` (`zGOLD`) | `1` | `1e18` units = `1.0` gram vaulted gold | `RWAAssetVault`, `ZeixusCreditPool`, `MockPriceFeed` |
| `ASSET_BOND` (`zBOND`) | `2` | `1e18` units = `1.0` T-Bill yield share | `RWAAssetVault`, `ZeixusCreditPool`, `MockPriceFeed` |
| `MockUSDC` Decimals | `6` | `1_000_000` = `$1.00` (`MIN_INVEST = 5_000_000`) | `MockUSDC`, `RWAAssetVault`, `ZeixusCreditPool` |
| `MockPriceFeed` Decimals | `8` | `zGOLD = 85_00000000` (`$85`), `zBOND = 100_00000000` (`$100`) | `MockPriceFeed` |
| `MAX_ORACLE_AGE` | `86400` | `24 hours` staleness limit | `MockPriceFeed` / `ZeixusCreditPool` |
| `zGOLD` Base LTV / Boosted | `6500` / `7000` bps | `65%` / `70%` | `ZeixusCreditPool` |
| `zGOLD` Liq Threshold / Bonus | `7800` / `800` bps | `78%` threshold, `8%` liquidator bonus | `ZeixusCreditPool` |
| `zBOND` Base LTV / Boosted | `8000` / `8500` bps | `80%` / `85%` | `ZeixusCreditPool` |
| `zBOND` Liq Threshold / Bonus | `8800` / `500` bps | `88%` threshold, `5%` liquidator bonus | `ZeixusCreditPool` |
| `zBOND` Target Yield APY | `520` bps | `5.20%` annualized (`yieldPerTokenStored`) | `RWAAssetVault` |
| Borrow Interest Curve | `300 + 1200 * U` bps | `3.0%` base + `12.0% * Utilization` | `ZeixusCreditPool` |
| Protocol Reserve Factor | `1500` bps | `15%` of borrow interest routed via `forceApprove` to `RWAAssetVault` yield reserve | `ZeixusCreditPool` |
| Liquidation Close Factor | `5000` / `10000` bps | `50%` when `0.95 <= HF < 1.0`; `100%` when `HF < 0.95` | `ZeixusCreditPool` |
| Virtual LP Share Offset | `1e6` | Anti-first-depositor inflation protection | `ZeixusCreditPool` |
| ForwardRequest Deadline | `uint48` | Signed w/ `nonce`; `nonce` omitted from OZ v5 `ForwardRequestData` calldata | `ZeixusForwarder` & `/api/relay` |
| Reserve Proof Gate | `CUSTODIAN_ROLE` | Restricts `attestationType == 0` Reserve Cap updates to authorized custodians | `CredentialRegistry` |
| Unified QR Receipts | `payDirect` & `borrowAndPay` | Both direct and borrowed QR payments emit `PaymentReceiptIssued` | `ZeixusCreditPool` |

### 2.3 Canonical `pubSignals[0..9]` Ordering (`rwa_credit_zk.circom` <-> `CredentialRegistry.sol`)
Circom places **outputs first**, followed by **public inputs** in declaration order:

| Index | Signal Name | Type | Description |
| :--- | :--- | :--- | :--- |
| `[0]` | `nullifierHash` | `uint256` *(Output)* | `Poseidon(subjectSecret, attestationType, assetId, epochId, subjectAddress)` |
| `[1]` | `attestationType` | `uint256` *(Input)* | `0 = Reserve Proof-of-Custody`, `1 = Borrower Credit Boost` |
| `[2]` | `assetId` | `uint256` *(Input)* | `1` (`zGOLD`), `2` (`zBOND`), or `0` (for borrower credit boost) |
| `[3]` | `issuerPubKeyX` | `uint256` *(Input)* | BabyJubJub EdDSA public key X coordinate |
| `[4]` | `issuerPubKeyY` | `uint256` *(Input)* | BabyJubJub EdDSA public key Y coordinate |
| `[5]` | `minThreshold` | `uint256` *(Input)* | For Type 0: attested reserve USD (`6` dec). For Type 1: min monthly income (`150_000` INR) |
| `[6]` | `maxRiskAllowed` | `uint256` *(Input)* | For Type 0: max unbacked liabilities (`0`). For Type 1: max defaults (`0`) |
| `[7]` | `currentTimestamp` | `uint256` *(Input)* | Proof generation unix timestamp (`block.timestamp - 1h <= ts <= block.timestamp + 60s`) |
| `[8]` | `subjectAddress` | `uint256` *(Input)* | `uint160(_msgSender())` — prevents mempool front-running |
| `[9]` | `epochId` | `uint256` *(Input)* | Matches `CredentialRegistry.currentEpochId()` |

---

## 3. Master Monorepo Directory Structure

```text
chainshift/
├── docs/
│   ├── ZEIXUS_MASTER_PLAN.md          # This document
│   ├── CONTRACTS_AND_ZK_PLAN.md       # Circom + Foundry contracts + tests
│   ├── BACKEND_AND_RELAYER_PLAN.md    # Relayer + Attestor + Shock + Indexer + Bootstrap
│   └── FRONTEND_PLAN.md               # Passkey Wallet + Prover + 4 UI screens
├── circuits/                          # [Phase 1 · T1]
│   ├── rwa_credit_zk.circom
│   ├── scripts/build_circuit.sh
│   └── test/circuit.test.mjs
├── contracts/                         # [Phase 1-2 · T1]
│   ├── foundry.toml
│   ├── script/Deploy.s.sol
│   ├── src/
│   │   ├── ZeixusForwarder.sol
│   │   ├── MockUSDC.sol
│   │   ├── MockPriceFeed.sol
│   │   ├── Groth16Verifier.sol        # Auto-generated by build_circuit.sh
│   │   ├── CredentialRegistry.sol
│   │   ├── RWAAssetVault.sol
│   │   └── ZeixusCreditPool.sol
│   └── test/ZeixusProtocol.t.sol
├── scripts/                           # [Phase 2 · T1 + T2]
│   └── bootstrap_testnet.ts
└── apps/web/                          # [Phase 2-3 · T2]
    ├── next.config.ts
    ├── public/zk/{rwa_credit_zk.wasm,rwa_credit_zk_final.zkey,verification_key.json}
    └── src/
        ├── lib/{passkeyWallet.ts,zkProver.ts,contracts.ts,fx.ts}
        ├── lib/server/{chains.ts,nonceManager.ts,rateLimit.ts,logCache.ts,eddsaAttestor.ts}
        ├── hooks/{usePasskeyWallet.ts,useRelayedWrite.ts,usePortfolio.ts}
        ├── components/{OnboardingAuth.tsx,PersonaSwitcher.tsx,PrivateVsOnchainInspector.tsx,CreditLineGauge.tsx,TxReceiptModal.tsx}
        └── app/{page.tsx,vault/page.tsx,borrow/page.tsx,pay/page.tsx,verify/page.tsx}
            └── api/{relay/route.ts,attestor/issue/route.ts,demo/shock/route.ts,portfolio/[address]/route.ts,receipts/[txRef]/route.ts}
```

---

## 4. Phase-by-Phase Execution Plan (Top to Bottom)

### Phase 0: Pre-Build Readiness & Round 1 Submission (Dec 9 – Dec 16)
> **Hack4Hack Compliance Rule:** Do NOT write or commit production contract/app code before Round 2 opens on **Dec 18**. Only tooling setup, testnet ETH faucet prep, and the Round 1 **6-slide Idea Deck** happen in Phase 0.

1. **Tooling Readiness (Both Teammates):**
   - Install `circom v2.1.6` via `cargo` (`cargo 1.95.0` verified present) and verify `circom --version`.
   - Confirm `forge --version` (`1.6.0-v1.7.0`) and `node --version` (`v24.10.0`).
   - Pre-fund 2 fresh Arbitrum Sepolia wallets (`DEPLOYER_ADDRESS` & `RELAYER_ADDRESS`) with `>= 0.05` Arbitrum Sepolia ETH each from Alchemy / QuickNode / Chainlink faucets.
2. **Round 1 Deliverable (Due Dec 16, 11:59 PM IST):**
   - Register 2-person team under **PS-03 · DeFi and real-world assets**.
   - Submit **6-slide Idea Deck**:
     - *Slide 1:* Zeixus RWA — Fractional Gold & T-Bills as Self-Repaying Productive Collateral.
     - *Slide 2:* Problem — $13T idle gold, brokerage-gated T-bills, 24–36% pawnshop APRs, blind PDF audits, seed-phrase friction.
     - *Slide 3:* End-to-End Flow — 45s Passkey signup -> Buy $5+ `zGOLD`/`zBOND` -> ZK Credit Boost (`+5% LTV`) -> `borrowAndPay()` QR -> Bond yield auto-repays loan.
     - *Slide 4:* Onchain Architecture — `ZeixusForwarder`, `CredentialRegistry + Groth16Verifier`, `RWAAssetVault (ERC-1155)`, `ZeixusCreditPool`, `MockPriceFeed`.
     - *Slide 5:* Security & Risk Design — ZK Proof-of-Reserve Mint Cap, `yieldPerTokenStored`, `1e6` virtual offset, underwater liquidation clamping, `executeBatch` gasless UX.
     - *Slide 6:* 2-Person Dec 18–26 Arbitrum Sepolia Build Plan & Team Split.

---

### Phase 1: ZK Circuit & Core Smart Contracts (Dec 18 – Dec 19 · Owner: T1, Assisted by T2)
- **Step 1.1:** Initialize `circuits/` (`circomlib`, `circomlibjs`, `snarkjs`, `pot14`), write `rwa_credit_zk.circom`, execute `build_circuit.sh`, run `circuit.test.mjs`, and copy `Groth16Verifier.sol` to `contracts/src/` and `.wasm`/`.zkey` to `apps/web/public/zk/`.
- **Step 1.2:** Initialize Foundry (`contracts/foundry.toml` with `via_ir = true`), install `openzeppelin-contracts` v5.
- **Step 1.3:** Implement all 6 Solidity contracts (`ZeixusForwarder`, `MockUSDC`, `MockPriceFeed`, `CredentialRegistry`, `RWAAssetVault`, `ZeixusCreditPool`) enforcing strict `_msgSender()`, `supportsInterface()`, CEI before `_mint`, and `borrowIndex` accrual.
- **Step 1.4:** Pass complete Foundry unit, fuzz, and attack suite (`forge test -vvv` & `forge coverage > 90%`).
*(Full line-level spec in [CONTRACTS_AND_ZK_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/CONTRACTS_AND_ZK_PLAN.md).)*

---

### Phase 2: Arbitrum Sepolia Deploy, Relayer, Attestor & Bootstrap (Dec 20 – Dec 21 · T1 + T2)
- **Step 2.1 (`T1`):** Execute `forge script script/Deploy.s.sol --rpc-url $ARB_SEPOLIA_RPC_URL --broadcast --verify` on Arbitrum Sepolia, verify all 7 contracts on `sepolia.arbiscan.io`, and export ABIs + `deployments/421614.json`.
- **Step 2.2 (`T2`):** Scaffold `apps/web/` (`next.config.ts` Webpack WASM config), implement `chains.ts` (multi-RPC `fallback()`), `nonceManager.ts`, `/api/relay` (`execute` + `executeBatch` allowlist), `/api/attestor/issue` (`circomlibjs` EdDSA), and `/api/demo/shock`.
- **Step 2.3 (`T1 + T2`):** Run `scripts/bootstrap_testnet.ts` (as `CUSTODIAN_ROLE` / Owner) to register the Attestor pubkey (`F.toObject()`), submit initial Groth16 **Proof-of-Reserve (`$1,000,000` cap each for `zGOLD` & `zBOND`)**, and seed `$250,000 MockUSDC` (`$50k` `fundYieldReserve` + `$50k` `fundRedemptionBuffer` + `$150k` `ZeixusCreditPool` LP Pool).
- **Step 2.4 (`T2`):** Build `passkeyWallet.ts` (WebAuthn `PRF` + `CryptoKey` fallback + `IndexedDB AES-GCM` + JSON export + Demo Persona Switcher) and `OnboardingAuth.tsx`.
*(Full API & Relayer spec in [BACKEND_AND_RELAYER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/BACKEND_AND_RELAYER_PLAN.md).)*

---

### Phase 3: Full Frontend Dashboards, ZK Prover & QR Flows (Dec 22 – Dec 24 · T2 + T1)
- **Step 3.1:** Implement `zkProver.ts`, `useRelayedWrite.ts`, `usePortfolio.ts`, `/api/portfolio/[address]`, and `/api/receipts/[txRef]` (`chunked getLogs`).
- **Step 3.2:** Build `/vault` (`zGOLD`/`zBOND` fractional mint/redeem, live ZK Reserve Cap progress bar, `zBOND` APY harvest).
- **Step 3.3:** Build `/borrow` (LP supply/withdraw, `executeBatch` 1-click approve+collateralize, INR/USD Credit-Line & Pawnshop-Savings Gauge, in-browser ZK Credit Boost w/ **Private-vs-Onchain Inspector**, 1-click **Self-Repay Debt w/ Bond Yield**, and **Live Market Shock -> Liquidate** drawer).
- **Step 3.4:** Build `/pay` (Merchant QR generator/scanner, direct `payDirect` vs atomic `borrowAndPay()` toggle, printable receipt + Merchant Incoming Feed) and `/verify` (onchain proof & receipt inspector).
*(Full UI & state spec in [FRONTEND_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/FRONTEND_PLAN.md).)*

---

### Phase 4: End-to-End QA, Submission & Dec 27 Live Pitch (Dec 25 – Dec 27 · T1 + T2)
- **Step 4.1 (Dec 25):** Run `npm run lint && npm run typecheck && npm run build`, time incognito `< 45s` Passkey signup -> drip -> borrow -> QR pay -> yield-to-debt -> shock -> liquidate on live Arbitrum Sepolia, verify Sponsor Relayer has `>= 0.05` Arb Sepolia ETH.
- **Step 4.2 (Dec 26):** Write reproducible `README.md` with verified Arbitrum Sepolia contract addresses + test commands, record `<= 3-minute` end-to-end demo video, finalize 6-slide deck, and submit before **11:59 PM IST**.
- **Step 4.3 (Dec 27):** Execute **5-minute live pitch + 3-minute Q&A** (`0:00–0:45` problem + hook; `0:45–3:45` live Arbitrum Sepolia demo including Market Shock liquidation; `3:45–5:00` security & architecture wrap-up).

---

## 5. Master Environment Variables Contract

### `contracts/.env` (Gitignored)
```bash
ARB_SEPOLIA_RPC_URL="https://sepolia-rollup.arbitrum.io/rpc"
DEPLOYER_PRIVATE_KEY="0x..."          # Funded with >= 0.05 Arb Sepolia ETH
ARBISCAN_API_KEY="..."                # For forge verify-contract
TRUSTED_ATTESTOR_PUBKEY_X="1234..."   # Output by bootstrap / eddsa keygen
TRUSTED_ATTESTOR_PUBKEY_Y="5678..."
```

### `apps/web/.env.local` (Gitignored)
```bash
NEXT_PUBLIC_CHAIN_ID="421614"
NEXT_PUBLIC_ARB_SEPOLIA_RPC="https://sepolia-rollup.arbitrum.io/rpc"
NEXT_PUBLIC_DEPLOYMENT_BLOCK="0"      # Exact block number of Deploy.s.sol
NEXT_PUBLIC_FORWARDER_ADDRESS="0x..."
NEXT_PUBLIC_MOCK_USDC_ADDRESS="0x..."
NEXT_PUBLIC_PRICE_FEED_ADDRESS="0x..."
NEXT_PUBLIC_CREDENTIAL_REGISTRY_ADDRESS="0x..."
NEXT_PUBLIC_RWA_VAULT_ADDRESS="0x..."
NEXT_PUBLIC_CREDIT_POOL_ADDRESS="0x..."

# Server-Only Secrets (NEVER prefix with NEXT_PUBLIC_)
RELAYER_PRIVATE_KEY="0x..."           # Funded sponsor relayer (>= 0.05 Arb Sepolia ETH)
ATTESTOR_EDDSA_SEED="zeixus-demo-attestor-seed-v1-hex..."  # 32-byte hex for BabyJubJub EdDSA
ORACLE_ADMIN_PRIVATE_KEY="0x..."      # Signs bounded /api/demo/shock market crash & reset
```
