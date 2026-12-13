# ZEIXUS RWA — Frontend, Zero-Key Passkey Wallet & UI/UX Plan

> **Owner:** Teammate 2 (`T2`) · **Framework:** Next.js (App Router, TypeScript, Tailwind CSS) · **Web3:** `viem` + `snarkjs` WASM · **Zero External Auth SaaS**
> **Parent Plan:** [ZEIXUS_MASTER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/ZEIXUS_MASTER_PLAN.md) · **Backend Counterpart:** [BACKEND_AND_RELAYER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/BACKEND_AND_RELAYER_PLAN.md)

---

## Part A — Next.js Configuration & WASM Isolation (`apps/web/`)

### 1. `apps/web/next.config.ts` & `package.json` Scripts
Prevents Next.js bundling crashes caused by `snarkjs` / `circomlibjs` referencing Node built-ins (`fs`, `path`, `os`, `readline`):

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  serverExternalPackages: ["circomlibjs", "ffjavascript", "snarkjs"],
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.resolve.fallback = {
        ...config.resolve.fallback,
        fs: false,
        path: false,
        os: false,
        crypto: false,
        readline: false,
        worker_threads: false,
      };
    }
    return config;
  },
};

export default nextConfig;
```
**`package.json` scripts:** Use `"build": "next build --webpack"` (and `"dev": "next dev --webpack"`) so Webpack's `resolve.fallback` always applies cleanly.

### 2. Design System & Visual Tokens
- **Palette:** Clean high-contrast Fintech Light (`#F8FAFC` canvas, `#FFFFFF` cards, `#0F172A` primary ink, `#1D4ED8` Royal Blue primary CTA, `#0F766E` Emerald for ZK-verified/safe health factor, `#D97706` Amber for LTV caution, `#BE123C` Crimson for liquidation/risk).
- **Navigation Shell:** Top header with `Zeixus` wordmark, route tabs (`Vault`, `Borrow`, `Pay QR`, `Verify`), **Testnet Badge** (`Arbitrum Sepolia · 421614`), **Demo Persona Switcher**, and **Passkey Wallet Pill** (`mUSDC` balance + `0 ETH needed` chip).

---

## Part B — Module 1: Self-Contained Email + Passkey Wallet (`src/lib/passkeyWallet.ts`)

### 1. IndexedDB Store Schema (`db: "zeixus_wallets"`, `store: "keys"`)
```ts
export interface ZeixusKeyRecord {
  id: string;                 // "slot:borrower" | "slot:lp" | "slot:merchant" | sha256(email)
  email: string;              // Display label & WebAuthn user.name
  address: `0x${string}`;     // Checksummed secp256k1 EVM address
  credentialIdB64: string;    // Base64URL WebAuthn credential ID
  wrapMode: "prf-hkdf" | "webcrypto-indexeddb" | "demo-session";
  ivB64: string;              // 12-byte AES-GCM IV
  ciphertextB64: string;      // Encrypted 32-byte secp256k1 private key
  extractableCryptoKey?: CryptoKey; // Non-extractable WebCrypto handle for non-PRF fallback
  createdAt: number;
}
```

### 2. Step-by-Step Wallet Lifecycle
1. **`createPasskeyWallet(email: string, slotId?: string)`:**
   - Origin check: requires `window.isSecureContext` (`http://localhost` or `https://`).
   - Generates random 32-byte private key via `crypto.getRandomValues(new Uint8Array(32))` and derives `privateKeyToAccount`.
   - Registers WebAuthn credential (`navigator.credentials.create`) requesting `extensions: { prf: { eval: { first: fixedSaltBytes } } }`, `residentKey: "preferred"`, `userVerification: "preferred"`.
   - **Dual-Path AES-GCM-256 Wrapping:**
     - *If `clientExtensionResults.prf?.results?.first` exists:* Derives AES-256 key via `crypto.subtle.importKey("raw", ...) -> deriveKey(HKDF-SHA256)` and encrypts the private key.
     - *Fallback (non-PRF desktop/Linux browsers):* Creates a non-extractable `CryptoKey` (`generateKey({ name: "AES-GCM", length: 256 }, false, ["encrypt", "decrypt"])`), persists the opaque handle in `IndexedDB`, and gates decryption strictly behind `navigator.credentials.get()` verifying the matching `credentialId`.
   - Keeps the unlocked `PrivateKeyAccount` strictly inside an in-memory closure/React context (never `localStorage`, never `window`).
2. **`unlockPasskeyWallet(slotId)`:** Triggers `navigator.credentials.get()`, decrypts key into memory closure, and enables silent EIP-712 signing for the active session.
3. **`exportEncryptedBackup(password)` / `importEncryptedBackup(json, password)`:** Uses `PBKDF2` (`100_000` iterations, SHA-256) + `AES-GCM` so users can move wallets across devices without ever viewing raw seed words.
4. **Demo Persona Switcher & Incognito / Headless Fallbacks:**
   - Header switcher lets presenters toggle cleanly between **Borrower (`maya@studio.dev`)**, **LP Lender (`raj@capital.dev`)**, **Merchant (`shop@local.dev`)**, and **Liquidator** slots during the 5-minute Dec 27 live pitch without resetting browsers.
   - Wrap all `IndexedDB` calls in `try/catch` with an automatic in-memory `Map<string, ZeixusKeyRecord>` fallback so strict incognito profiles (where `IndexedDB` handles throw `QuotaExceededError`) never crash.
   - If `navigator.credentials` is unavailable (headless Playwright / restricted iframe), transparently falls back to `"demo-session"` mode with a clear `"Demo Session Signer"` badge.

---

## Part C — Browser ZK Prover & Gasless Hooks

### 1. Client-Side ZK Prover (`src/lib/zkProver.ts`)
> **Critical Bug Prevention:** `snarkjs` outputs `proof.pi_b` with inner coordinates `[x0, x1]` that Solidity's BN254 `ecPairing` precompile expects reversed! Always use `snarkjs.groth16.exportSolidityCallData(proof, publicSignals)` to format `pA`, `pB`, `pC`, and `pubSignals[0..9]` identically to `Groth16Verifier.sol`.

```ts
export interface SolidityZkCalldata {
  pA: [bigint, bigint];
  pB: [[bigint, bigint], [bigint, bigint]];
  pC: [bigint, bigint];
  pubSignals: readonly [bigint, bigint, bigint, bigint, bigint, bigint, bigint, bigint, bigint, bigint];
}

export async function generateRwaZkProof(attestorResponse: AttestorResponse): Promise<SolidityZkCalldata> {
  const snarkjs = await import("snarkjs"); // Dynamic import isolates WASM from SSR
  const input = {
    ...attestorResponse.privateClaims,
    ...attestorResponse.publicParams,
    ...attestorResponse.eddsaSignature,
  };
  const { proof, publicSignals } = await snarkjs.groth16.fullProve(
    input,
    "/zk/rwa_credit_zk.wasm",
    "/zk/rwa_credit_zk_final.zkey"
  );
  const rawCalldata = await snarkjs.groth16.exportSolidityCallData(proof, publicSignals);
  const [pA, pB, pC, pubSignals] = JSON.parse(`[${rawCalldata}]`);
  return {
    pA: pA.map(BigInt),
    pB: pB.map((pair: string[]) => pair.map(BigInt)),
    pC: pC.map(BigInt),
    pubSignals: pubSignals.map(BigInt),
  };
}
```

### 2. Gasless Relayed Write Hook (`src/hooks/useRelayedWrite.ts`)
Supports both single calls and batched multi-step calls (`executeBatch`) so users never click 3 separate "Approve -> Deposit -> Borrow" popups:
1. Takes `calls: Array<{ to: Address; data: Hex; gas?: bigint }>`.
2. Reads current `nonce = await publicClient.readContract({ address: FORWARDER, abi: forwarderAbi, functionName: "nonces", args: [wallet.address] })`.
3. For each call `i`, computes `deadline = Math.floor(Date.now() / 1000) + 300` (`uint48`), signs OZ v5 EIP-712 `ForwardRequest` (`types.ForwardRequest` with `{ name: "deadline", type: "uint48" }` and `nonce: nonce + BigInt(i)`), and strips `nonce` when building `ForwardRequestData` (`{ from, to, value: "0", gas, deadline, data, signature }`) sent to `/api/relay`.
4. Sends `POST /api/relay` (`mode: calls.length === 1 ? "single" : "batch"`). If response returns `status === "submitted"`, waits client-side via `publicClient.waitForTransactionReceipt({ hash: txHash })` so serverless 10s timeouts never interrupt UX.
5. Surfaces step progress (`Signing Passkey Tx -> Relaying to Arbitrum Sepolia -> Confirmed`) + clickable Arbiscan tx link + triggers `mutatePortfolio()`.

### 3. Portfolio Poller & FX Utilities (`src/hooks/usePortfolio.ts`, `src/lib/fx.ts`)
- **`usePortfolio(address)`:** Polls `GET /api/portfolio/[address]` every 6 seconds (plus immediate manual `mutatePortfolio()` after every relayed write), exposing typed `MockUSDC` balance, `zGOLD`/`zBOND` holdings, `zkVerifiedReserveCap`, `getAccountData()`, `borrowAPR`, `hasActiveCreditBoost`, and `MockPriceFeed` prices.
- **`fx.ts`:** Deterministic `INR_PER_USD = 85` formatting helpers and Pawnshop (`28% APR`) / SWIFT (`4.5% FX + $25`) live savings calculators.

---

## Part D — Shared Components & Screen-by-Screen Blueprint

### 1. Reusable Core Components (`src/components/`)
- **`OnboardingAuth.tsx` (`PS-05`):**
  - Clean modal/card: Enter Email -> Click **"Create Passkey Wallet ($0 Gas)"** -> auto-triggers `POST /api/relay` calling `MockUSDC.faucet()` (`10,000 mUSDC`) -> displays live stopwatch confirming **Sign-up to 1st Confirmed Tx < 45 seconds**.
- **`PrivateVsOnchainInspector.tsx` (`PS-04`):**
  - Two-column live panel rendered whenever a user generates a ZK proof:
    - **Left (Stays Strictly on Device):** `Monthly Income: ₹1,85,000`, `Defaults: 0`, `Attestor EdDSA Signature`, `Secret Salt`.
    - **Right (Posted to Arbitrum Sepolia):** `Groth16 Proof (pA/pB/pC)`, `Nullifier Hash`, `Min Threshold >= ₹1,50,000`, `Subject Binding: 0x1234...`.
- **`CreditLineGauge.tsx` (`PS-03` + `PS-01`):**
  - Translates raw DeFi state into everyday INR & USD numbers:
    - Total Vault Collateral (`₹1,57,250 / $1,850`), Available Instant Credit (`₹1,14,750 / $1,350`), Active Borrow APR (`4.8% vs ~28% Pawnshop Rate`), Health Factor (`1.62` green meter), and Drop Buffer (*"Safe unless Gold drops > -32%"*).
- **`TxReceiptModal.tsx`:** Displays transaction hash, Arbitrum Sepolia confirmation badge, INR/USD amounts, and `sepolia.arbiscan.io/tx/...` button.

---

### 2. Page-by-Page Functional Specifications (`src/app/`)

#### Page 1: `/` — Landing & Portfolio Hub (`src/app/page.tsx`)
- Hero with 3 KPI tiles (`$5+` Fractional Gold & T-Bills, `ZK Proof-of-Reserve`, `$0 Gas` Passkey Wallet).
- Embedded `OnboardingAuth` widget for instant onboarding or Persona Switcher activation.
- Live 4-card Quick Actions routing to `/vault`, `/borrow`, `/pay`, `/verify`.

#### Page 2: `/vault` — Fractional RWA Marketplace & Reserve Proof (`src/app/vault/page.tsx`)
- **Asset Cards (`zGOLD = $85.00/g`, `zBOND = $100.00 + 5.20% APY`):**
  - Live **ZK Proof-of-Reserve Meter:** `Minted: $18,400 / ZK-Verified Reserve Cap: $1,000,000` + **"Verify Reserve Onchain"** link to `/verify`.
  - **Buy Fractional Shares ($5 min):** Amount input (shows both `mUSDC` and `₹ INR` equivalent + exact `zGOLD`/`zBOND` units). Uses `executeBatch([MockUSDC.approve, RWAAssetVault.buyFractionalAsset])` in 1 gasless click.
  - **Holdings & Redemption Table:** Shows owned `zGOLD` & `zBOND` units, USD/INR value, accrued `zBOND` yield, 1-click **Claim Yield**, and **Redeem for `mUSDC`** (showing available `redemptionLiquidityPool` headroom).

#### Page 3: `/borrow` — Lending Pool, Self-Repaying Credit & Liquidation Lab (`src/app/borrow/page.tsx`)
Split cleanly into 4 tabs/panels:
1. **Credit Line & Collateral (`Borrowers`):**
   - `CreditLineGauge` at top.
   - Lock `zGOLD` or `zBOND` (`executeBatch([setApprovalForAll, depositCollateral])` if not yet approved).
   - **Borrow `MockUSDC`** input showing dynamic LTV preview (`65%` Gold / `80%` Bond, jumping to `70%` / `85%` when ZK Boost is active!) + Repay button.
   - **Self-Repaying Credit Banner:** Shows real-time accrued `zBOND` collateral yield (`+$1.42 mUSDC earned`) with 1-click **"Auto-Repay Debt with Bond Yield"** (`harvestYieldToDebt()`).
2. **ZK Credit Boost (`PS-04`):**
   - Choose preset (`"borrower_tier_a"` — ₹1.85L/mo, 0 defaults — or `"borrower_risky_demo"` — ₹90k/mo, 2 defaults — to show rejection!) -> calls `POST /api/attestor/issue` -> generates Groth16 proof in browser (~1s via `zkProver.ts`) -> renders `PrivateVsOnchainInspector` -> calls `CredentialRegistry.verifyAndRecordProof(...)` gaslessly -> LTV limit immediately rises **+5%**!
3. **Supply Liquidity (`LPs`):**
   - Shows Pool TVL, Utilization %, live dynamic Borrow/Supply APR, LP share balance, and 1-click gasless `supply()` / `withdraw()`.
4. **Live Market Shock & Liquidation Simulator (`Judge Demo Drawer`):**
   - Buttons: **"Simulate -25% Gold Crash"**, **"Simulate -40% Gold Crash (Liquidation Zone)"**, **"Reset Prices"** (`POST /api/demo/shock`).
   - Lists any positions with `HF < 1.0` and provides a **1-Click Gasless `liquidate()`** button showing seized collateral + `8%` liquidator bonus!

#### Page 4: `/pay` — Borrow-to-Pay UPI-Style QR Checkout (`src/app/pay/page.tsx`)
- **Left Card — Create / Scan Merchant QR:** Generate a QR code for any merchant address + INR/USD amount (e.g., `₹2,550 / $30.00`), or select a preset demo merchant.
- **Right Card — Pay Toggle (`Two Modes`):**
  - *Pay from Wallet `mUSDC`* (`executeBatch([MockUSDC.approve, ZeixusCreditPool.payDirect])` — allowlisted and emits `PaymentReceiptIssued`)
  - ***Borrow & Pay Against Collateral (`borrowAndPay`)*** — pays the merchant in 1 atomic gasless tx *without selling your Gold or T-Bills*, immediately updating your `CreditLineGauge`!
- **Bottom Section — Printable Receipt & Merchant Incoming Feed:** Powered by `GET /api/receipts/recent`, showing live settled payments, INR/USD savings vs SWIFT/Pawnshop, and a **"Print / Verify Receipt"** button linking to `/verify`.

#### Page 5: `/verify` — Public ZK & Receipt Verifier (`src/app/verify/page.tsx`)
- Read-only transparency portal for judges & auditors (`PS-04` requirement):
  - **Tab 1 — Verify RWA Reserves:** Queries `CredentialRegistry.zkVerifiedReserveCap(1|2)` & recent `ReserveProofVerified` events with tx links.
  - **Tab 2 — Inspect Any Address / Nullifier:** Check `hasActiveCreditBoost(address)` and `usedNullifiers(hash)` directly on Arbitrum Sepolia.
  - **Tab 3 — Verify Payment Receipt:** Paste `txHash` -> queries `GET /api/receipts/[txRef]` and matches onchain `PaymentReceiptIssued` log.

---

## Part E — Frontend Verification & Pitch Rehearsal Plan

### Automated Build & Static Checks
```bash
cd apps/web
npm run lint
npx tsc --noEmit
npm run build   # Executes `next build --webpack`; must exit 0 with zero fs/os WASM errors
```

### Timed Manual & E2E Verification Checklist
1. **Fresh Incognito Onboarding Benchmark (`PS-05`):** Measure from email entry -> Passkey creation -> gasless `MockUSDC.faucet()` confirmation on `http://localhost:3000`. Target: **`< 45 seconds`**, `0 ETH` balance, zero seed-phrase screens.
2. **Full Arbitrum Sepolia Pitch Dry-Run (`< 3 minutes`):**
   - `/vault`: Buy `$100 zGOLD` + `$100 zBOND` via `executeBatch`, verify ZK Reserve Cap bar updates.
   - `/borrow`: Lock collateral -> generate browser Groth16 Credit Boost -> watch Max LTV jump `+5%` -> click `harvestYieldToDebt()`.
   - `/pay`: Scan/select merchant QR -> execute atomic `borrowAndPay($30)` -> open receipt & verify on `/verify` + `sepolia.arbiscan.io`.
   - `/borrow` Shock Drawer: Trigger `crash_gold_40` -> switch Persona to **Liquidator** -> execute partial `liquidate()` -> click `Reset Prices`.
