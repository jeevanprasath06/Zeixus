# ZEIXUS RWA — Backend, Gasless Relayer, Attestor & Bootstrap Plan

> **Owner:** Teammate 2 (`T2`, with `T1` on bootstrap) · **Runtime:** Next.js App Router API Routes (Node.js) · **Zero External SaaS**
> **Parent Plan:** [ZEIXUS_MASTER_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/ZEIXUS_MASTER_PLAN.md) · **Contracts Counterpart:** [CONTRACTS_AND_ZK_PLAN.md](file:///home/sparkout/Desktop/chainshift/docs/CONTRACTS_AND_ZK_PLAN.md)

---

## Part A — Server Infrastructure & Resilience (`apps/web/src/lib/server/`)

### 1. Multi-RPC Arbitrum Sepolia Client (`src/lib/server/chains.ts`)
Never depend on a single public RPC URL. Use `viem`'s `fallback()` transport across multiple verified Arbitrum Sepolia (`421614`) endpoints with short timeouts and retry logic:

```ts
import { createPublicClient, createWalletClient, fallback, http } from "viem";
import { arbitrumSepolia } from "viem/chains";
import { privateKeyToAccount } from "viem/accounts";

export function getPublicClient() {
  const urls = [
    process.env.NEXT_PUBLIC_ARB_SEPOLIA_RPC,
    "https://sepolia-rollup.arbitrum.io/rpc",
    "https://arbitrum-sepolia-rpc.publicnode.com",
    "https://arbitrum-sepolia.drpc.org",
  ].filter((u): u is string => Boolean(u));

  return createPublicClient({
    chain: arbitrumSepolia,
    transport: fallback(urls.map((url) => http(url, { timeout: 8_000, retryCount: 2 }))),
  });
}

export function getSponsorWallet(envVar: "RELAYER_PRIVATE_KEY" | "ORACLE_ADMIN_PRIVATE_KEY") {
  const pk = process.env[envVar];
  if (!pk?.startsWith("0x")) throw new Error(`Missing ${envVar}`);
  const account = privateKeyToAccount(pk as `0x${string}`);
  return createWalletClient({
    account,
    chain: arbitrumSepolia,
    transport: getPublicClient().transport,
  });
}
```

### 2. Pending Nonce Manager (`src/lib/server/nonceManager.ts`)
Works cleanly on both persistent Node (`localhost`/VPS) **and** cold-start serverless platforms without requiring Redis:
- Serializes concurrent writes per signer using an in-memory promise mutex.
- Always queries `publicClient.getTransactionCount({ address, blockTag: "pending" })` before signing.
- If a transaction fails with `"nonce too low"` or `"replacement transaction underpriced"` across distributed serverless workers, automatically re-fetches `"pending"` nonce and retries **once**.

### 3. Sliding-Window Rate Limiter (`src/lib/server/rateLimit.ts`)
Protects sponsor Arbitrum Sepolia ETH from spam:
- In-memory sliding window keyed by `${route}:${ip}:${signerAddress}`.
- Limits:
  - `/api/relay`: `25` relays / `60s` per IP; `15` relays / `60s` per `from` address.
  - `/api/demo/shock`: `6` shocks / `60s` global/IP so live demo judges cannot thrash oracle prices simultaneously.
  - `/api/attestor/issue`: `30` requests / `60s`.

### 4. Chunked Event Log Reader & Cache (`src/lib/server/logCache.ts`)
Many public RPCs reject `eth_getLogs` spanning >10,000 blocks.
- Scans `[DEPLOYMENT_BLOCK .. latestBlock]` in **`9_500`-block chunks** sequentially/batched (max 3 parallel).
- Caches `(logs, lastScannedBlock)` in memory with a **5-second TTL**, incrementing only from `lastScannedBlock + 1` on subsequent requests — instant responses and zero external The Graph/Ponder dependencies.

### 5. BabyJubJub EdDSA Attestor Singleton (`src/lib/server/eddsaAttestor.ts`)
- Loads `circomlibjs` (`buildEddsa`, `buildPoseidon`) inside Next.js server routes (`serverExternalPackages: ["circomlibjs", "ffjavascript"]` in `next.config.ts`).
- Derives deterministic 32-byte private key from `process.env.ATTESTOR_EDDSA_SEED` via `sha256` so `pubKey` stays **identical across restarts** and matches `CredentialRegistry.trustedIssuerKeys`.
- **Critical Serialization Fix:** `circomlibjs` `prv2pub()` and `signPoseidon()` return `Uint8Array` Montgomery field bytes! Always convert via `eddsa.F.toObject(pubKey[0]).toString(10)`, `eddsa.F.toObject(pubKey[1]).toString(10)`, `eddsa.F.toObject(sig.R8[0]).toString(10)`, `eddsa.F.toObject(sig.R8[1]).toString(10)`, and `sig.S.toString(10)` — and convert `subjectAddress` via `BigInt(getAddress(subjectAddress)).toString(10)` so `snarkjs` never throws `Cannot convert Uint8Array to BigInt`.

---

## Part B — Complete API Route Specifications (`apps/web/src/app/api/`)

### Endpoint 1: `POST /api/relay` (`src/app/api/relay/route.ts`)

Executes single (`execute`) or batched (`executeBatch`) EIP-712 gasless transactions through `ZeixusForwarder.sol`.

#### Request JSON Schema (OpenZeppelin v5 `ERC2771Forwarder.ForwardRequestData`)
> **Critical OZ v5 Schema Rule:** `deadline` is **`uint48`** (not `uint256`), and `nonce` is signed inside EIP-712 `ForwardRequest` **but omitted from the calldata struct** passed to `execute`/`executeBatch` (`ZeixusForwarder` consumes `_useNonce(from)` internally).

```ts
type ForwardRequestPayload = {
  from: `0x${string}`;
  to: `0x${string}`;
  value: string;     // MUST equal "0"
  gas: string;       // MUST be <= "1200000"
  deadline: number;  // uint48 unix seconds, MUST be > now && <= now + 3600
  data: `0x${string}`;
  signature: `0x${string}`;
};

type RelayRequestBody =
  | { mode: "single"; request: ForwardRequestPayload }
  | { mode: "batch"; requests: ForwardRequestPayload[] }; // max 5 requests per batch
```

#### Strict Contract & 4-Byte Selector Allowlist (Security Boundary)
Every `req` in `single` or `batch` must match one of these exact `(to, 4-byte selector)` pairs — all other calls return `403 Forbidden`:

| Allowed Target Address | Allowed Function Signatures |
| :--- | :--- |
| `MOCK_USDC_ADDRESS` | `faucet()`, `approve(address,uint256)` |
| `CREDENTIAL_REGISTRY_ADDRESS` | `verifyAndRecordProof(uint256[2],uint256[2][2],uint256[2],uint256[10])` |
| `RWA_VAULT_ADDRESS` | `buyFractionalAsset(uint256,uint256)`, `redeemAsset(uint256,uint256)`, `setApprovalForAll(address,bool)`, `claimBondYield()` |
| `CREDIT_POOL_ADDRESS` | `supply(uint256)`, `withdraw(uint256)`, `depositCollateral(uint256,uint256)`, `withdrawCollateral(uint256,uint256)`, `borrow(uint256)`, `repay(uint256)`, `harvestYieldToDebt()`, `borrowAndPay(address,uint256,bytes32)`, `payDirect(address,uint256,bytes32)`, `liquidate(address,uint256,uint256)` |

#### Validation & Execution Pipeline
1. Parse & validate JSON (`400` on malformed hex, `value !== "0"`, `gas > 1_200_000`, `requests.length > 5`, `deadline` outside `(now, now + 3600]`).
2. Enforce rate limits (`429` if exceeded).
3. Check every `(req.to, req.data.slice(0, 10))` against the selector allowlist (`403` on violation).
4. Build a per-address `nonceCursor` map initialized from `forwarder.read.nonces([from])`, incrementing monotonically per sub-request for each `from` address.
5. Verify EIP-712 signature offchain via `verifyTypedData` with domain `{ name: "ZeixusForwarder", version: "1", chainId: 421614, verifyingContract: FORWARDER_ADDRESS }` and exact OZ v5 type:
   `ForwardRequest: [{ name: "from", type: "address" }, { name: "to", type: "address" }, { name: "value", type: "uint256" }, { name: "gas", type: "uint256" }, { name: "nonce", type: "uint256" }, { name: "deadline", type: "uint48" }, { name: "data", type: "bytes" }]` (`401` on invalid signature).
6. Run `publicClient.simulateContract(...)` on `ZeixusForwarder.execute(req)` or `ZeixusForwarder.executeBatch(requests, zeroAddress)` (`zeroAddress` makes the entire batch revert atomically if any sub-request fails; returns `400` with decoded Solidity error on revert).
7. Broadcast via `nonceManager.sendTx(...)`, await `waitForTransactionReceipt` with an **8-second timeout** (prevents serverless 10s timeouts), and return `"confirmed"` or `"submitted"`:
```json
{
  "ok": true,
  "status": "confirmed",
  "txHash": "0x...",
  "blockNumber": "12345678",
  "explorerUrl": "https://sepolia.arbiscan.io/tx/0x..."
}
```

---

### Endpoint 2: `POST /api/attestor/issue` (`src/app/api/attestor/issue/route.ts`)

Issues deterministic or randomized BabyJubJub EdDSA-signed sample credentials (kept strictly offchain until browser generates Groth16 proof).

#### Request JSON
```json
{
  "preset": "borrower_tier_a",
  "subjectAddress": "0x1234...abcd",
  "epochId": 1
}
```
Supported presets (reserve presets are also invoked by `scripts/bootstrap_testnet.ts` using the Custodian wallet holding `CUSTODIAN_ROLE`):
- `"reserve_gold"`: `attestationType = 0`, `assetId = 1`, `metricValue = 1_250_000_000000` (`$1.25M` audited reserve), `riskMetric = 0`, `minThreshold = 1_000_000_000000` (`$1.0M` requested cap).
- `"reserve_bond"`: `attestationType = 0`, `assetId = 2`, `metricValue = 1_100_000_000000`, `riskMetric = 0`, `minThreshold = 1_000_000_000000`.
- `"borrower_tier_a"`: `attestationType = 1`, `assetId = 0`, `metricValue = 185000` (`₹1.85L/mo` private income), `riskMetric = 0`, `minThreshold = 150000`, `maxRiskAllowed = 0`.
- `"borrower_risky_demo"`: `attestationType = 1`, `assetId = 0`, `metricValue = 90000`, `riskMetric = 2`, `minThreshold = 150000`, `maxRiskAllowed = 0` *(lets judges watch the ZK prover / contract reject an unqualified claim cleanly!)*.

#### Response JSON
```json
{
  "preset": "borrower_tier_a",
  "privateClaims": {
    "metricValue": "185000",
    "riskMetric": "0",
    "expiry": "1798761600",
    "subjectSecret": "981273918273918273918273918273"
  },
  "publicParams": {
    "attestationType": "1",
    "assetId": "0",
    "issuerPubKeyX": "...",
    "issuerPubKeyY": "...",
    "minThreshold": "150000",
    "maxRiskAllowed": "0",
    "currentTimestamp": "1797500000",
    "subjectAddress": "104591...",
    "epochId": "1"
  },
  "eddsaSignature": {
    "R8x": "...",
    "R8y": "...",
    "S": "..."
  }
}
```

---

### Endpoint 3: `POST /api/demo/shock` (`src/app/api/demo/shock/route.ts`)

Allows judges and testers to trigger bounded demo price crashes on `MockPriceFeed.sol` and reset prices cleanly.

- **Request:** `{ "action": "crash_gold_25" | "crash_gold_40" | "crash_bond_15" | "reset" }`
- **Execution:** Rate-limited (`6/min`); uses `ORACLE_ADMIN_PRIVATE_KEY` to call:
  - `crash_gold_25` -> `simulateMarketShock(1, 2500, true)` (`$85 -> $63.75`)
  - `crash_gold_40` -> `simulateMarketShock(1, 4000, true)` (`$85 -> $51.00`, triggers `HF < 1.0` liquidation!)
  - `crash_bond_15` -> `simulateMarketShock(2, 1500, true)`
  - `reset` -> `resetPrices()`
- **Response:** `{ "ok": true, "txHash": "0x...", "newPrices": { "goldUsd8": "...", "bondUsd8": "..." } }`

---

### Endpoint 4: `GET /api/portfolio/[address]` (`src/app/api/portfolio/[address]/route.ts`)

Aggregates multi-contract read state in one parallel `Promise.all` (`multicall` on Arbitrum Sepolia) so the UI renders in <300ms:
- `MockUSDC` balance & allowance to `RWAAssetVault` / `ZeixusCreditPool`.
- `RWAAssetVault` `zGOLD` & `zBOND` wallet balances, `isApprovedForAll(addr, creditPool)`, `zkVerifiedReserveCap(1|2)`, `totalSupply(1|2)`, `redemptionLiquidityPool`, `yieldAndRedemptionReserve`, and wallet `pendingBondYield`.
- `ZeixusCreditPool` `getAccountData(address)` (collateral USD, max borrow USD, debt USD, `healthFactor`, locked `zGOLD`/`zBOND`, accrued collateral `zBOND` yield ready for `harvestYieldToDebt()`), `lpShares`, `totalPoolAssets`, `getBorrowAPR()`, `hasActiveCreditBoost(address)`.
- `MockPriceFeed` live prices & `updatedAt` timestamps.

---

### Endpoint 5: `GET /api/receipts/[txRef]` (`src/app/api/receipts/[txRef]/route.ts`)

- Accepts either a `txHash` (`0x...66 chars`) or `invoiceRef` (`bytes32`) / `"recent"` query.
- Uses `logCache.ts` (chunked `getLogs`) to parse `PaymentReceiptIssued(address indexed borrower, address indexed merchant, uint256 amount6, bytes32 indexed invoiceRef, bool fromBorrow, uint256 timestamp)` events from `ZeixusCreditPool` (capturing both `borrowAndPay` and `payDirect` transactions uniformly).
- Computes INR display (`1 mUSDC = ₹85.00` configurable via `INR_PER_USD` constant) and Pawnshop/SWIFT Savings comparison (`vs 28% Pawnshop APR / ~4.5% FX fee`), returning structured JSON + Arbiscan verification URL.

---

## Part C — Post-Deploy Testnet Bootstrap (`scripts/bootstrap_testnet.ts`)

Run **once** right after `Deploy.s.sol` finishes on Arbitrum Sepolia (`Dec 20`):

```bash
npx tsx scripts/bootstrap_testnet.ts
```

**Exact Sequential Actions:**
1. Load deployed contract addresses from `contracts/deployments/421614.json` and `ATTESTOR_EDDSA_SEED` + `DEPLOYER_PRIVATE_KEY`.
2. Verify Deployer holds `CUSTODIAN_ROLE` and call `CredentialRegistry.setTrustedIssuer(pubKeyX, pubKeyY, true)` if not already trusted (using `eddsa.F.toObject()` decimal strings).
3. Generate real Groth16 proofs (via `snarkjs` + `rwa_credit_zk.wasm` + `rwa_credit_zk_final.zkey`) for:
   - `reserve_gold` (`$1,000,000` cap, bound to Deployer `CUSTODIAN_ROLE` address) -> call `CredentialRegistry.verifyAndRecordProof(...)`.
   - `reserve_bond` (`$1,000,000` cap, bound to Deployer `CUSTODIAN_ROLE` address) -> call `CredentialRegistry.verifyAndRecordProof(...)`.
4. Call `MockUSDC.mintTestSeed(deployer, 250_000 * 1e6)` (`250,000 mUSDC` test liquidity).
5. Approve & call `RWAAssetVault.fundYieldReserve(50_000 * 1e6)` (`$50k` yield reserve) and `RWAAssetVault.fundRedemptionBuffer(50_000 * 1e6)` (`$50k` redemption headroom).
6. Approve & call `ZeixusCreditPool.supply(150_000 * 1e6)` (`$150k` initial LP lending liquidity; `$50k + $50k + $150k = $250k` exact!).
7. Assert all post-conditions via `viem` reads (`zkVerifiedReserveCap(1) == 1_000_000e6`, `totalPoolAssets >= 150_000e6`, `yieldAndRedemptionReserve >= 50_000e6`, `redemptionLiquidityPool >= 50_000e6`) and print a summary table + `NEXT_PUBLIC_*` `.env.local` block ready to paste!
