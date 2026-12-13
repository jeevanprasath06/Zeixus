# ZEIXUS RWA — Presentation Deck (6 Slides)

> **Exported Deliverables:**
> - [Zeixus_Round1_Idea_Deck.pdf](file:///home/sparkout/Desktop/chainshift/docs/Zeixus_Round1_Idea_Deck.pdf) *(Strict 6-page 16:9 presentation PDF)*
> - [Zeixus_Round1_Idea_Deck.pptx](file:///home/sparkout/Desktop/chainshift/docs/Zeixus_Round1_Idea_Deck.pptx) *(Editable PowerPoint w/ native chart, tables & speaker notes)*
> - [Zeixus_Round1_Idea_Deck.html](file:///home/sparkout/Desktop/chainshift/docs/Zeixus_Round1_Idea_Deck.html) *(Interactive zero-dependency HTML5 live pitch deck)*

---

## Slide 1 — Title & Value Proposition
- **Eyebrow:** `ZEIXUS PROTOCOL · DEFI & REAL-WORLD ASSETS`
- **Headline:** **ZEIXUS RWA**
- **Subheadline:** Turn **Idle Gold & Sovereign T-Bills** into **Self-Repaying, Spendable Credit** — without selling your assets, managing seed phrases, or paying gas fees.
- **Left Protocol Snapshot Strip (Concrete Proof Points):**
  - **`$113T+` Addressable Assets:** `$13T+` idle physical gold + `$100T+` fixed-income bonds brought onchain from **`$5+`**.
  - **Cryptographic Solvency:** Vault mints strictly capped by onchain Zero-Knowledge Proof-of-Reserve (`<=` vaulted backing).
  - **Self-Custodial & Gasless:** Biometric Passkey wallet on Arbitrum L2 with sponsored `$0`-gas QR payments.
- **Hero 2x2 KPI Grid:**
  - **`$5+` Entry:** Own slices of vaulted Gold (`zGOLD`, `$85/g`) & T-Bills (`zBOND`, `$100/sh`) backed 1:1 onchain.
  - **`65%–85%` Borrow Power:** Borrow USDC against holdings (`+5%` boost via a private 1s income proof).
  - **`5.20% APY` Self-Repaying:** Sovereign T-Bill yield automatically sweeps to shrink your active loan debt.
  - **`<45s` · `$0` Gas:** Sign up with email + fingerprint and pay via QR — zero seed phrases or gas tokens.
- **Speaker Notes:** Welcome to Zeixus RWA. Over $113 trillion in gold and fixed-income bonds sits largely unreachable for everyday liquidity. Zeixus lets anyone start with $5, pledge fractional vaulted gold and T-bills without selling them, unlock up to 85% borrowing power privately using zero-knowledge proofs, and spend credit instantly via QR with zero gas while Treasury bond yield automatically helps pay off the loan.

---

## Slide 2 — The Problem: Idle Assets, Predatory APR & Blind Audits
- **Section Label:** `02 · THE PROBLEM`
- **Pain Points (Quantified Real-World Gaps):**
  1. **Idle Gold & Gated Treasury Yield (`$13T+` Gold · `$100T+` Bonds):** Over `90%` of retail household gold earns **0% yield**, while safe Treasury yields (`4%–7% APY`) require `$1,000–$10,000+` minimums and brokerage accounts. *Gap: Savers cannot split or earn yield on `$5–$100` slices.*
  2. **Predatory Credit & Forced Sales (`20%–36% APR`):** Pawnshops cap haircuts at `50%–65%` LTV and charge `20%–36% APR`, forcing families and merchants to sell appreciating gold when short on cash. *Gap: No low-cost credit spendable via QR while keeping collateral.*
  3. **Why Legacy Crypto RWAs Miss Users (`Zero Privacy`):** Current RWA platforms ask users to trust static monthly PDF audits, manage risky 12-word seed phrases, buy ETH gas, and leak financial records onchain. *Gap: Trust needs ZK Reserve Proofs; adoption needs zero-key gasless UX.*
- **Comparison Chart (`Short-Term Borrowing Cost · Effective APR %`):**
  - `Pawnshop Cap`: **36.0%**
  - `Informal Credit`: **24.0%**
  - `Zeixus Base Rate`: **4.8%**
  - `Net w/ T-Bill*`: **0.0%**
- **Annual Equity Impact Box (`$300 Borrow Scenario`):**
  - **Pawnshop (`36% APR`):** `$108.00 / yr` interest cost & `$0` asset yield.
  - **Zeixus (`4.8% APR + $1k zBOND`):** `$14.40 / yr` interest vs. `+$52.00 / yr` T-Bill yield = **`+$37.60 / yr` net equity gain** (`$93.60` saved in annual interest alone).
- **Speaker Notes:** Globally, over $13 trillion in physical gold sits idle earning zero percent, while safe government T-bills stay gated behind high minimums. Pawnshops lend only 50–65% of value at 20% to 36% APR—meaning $108/year in interest on a $300 loan while generating zero return. Legacy RWA tokens don't fix this for ordinary users either, relying on blind PDF audits and complex crypto wallets. As shown on the right, Zeixus drops borrow cost to $14.40/year while a $1,000 T-bill allocation earns $52/year—a net positive $37.60 annual outcome.

---

## Slide 3 — How It Works: Signup to Checkout in Under 60 Seconds
- **Section Label:** `03 · HOW IT WORKS`
- **Four Detailed Steps (Step-by-Step Mechanics):**
  1. **Sign Up w/ Fingerprint (`1 · Passkey Wallet · <45s`):**
     - *Biometric Self-Custody:* Enter your email and tap fingerprint/FaceID/PIN (`WebAuthn`). Your device saves an encrypted local signing key — **zero 12-word seed phrases** to lose or back up.
     - *Sponsored Gas Relay:* Approvals execute through a gasless meta-transaction relayer on Arbitrum, letting first-time users fund and transact immediately with **`$0` gas fees**.
     - *Result:* Safe self-custody wallet ready for USDC & RWA use in under 45 seconds.
  2. **Buy `$5+` Gold & T-Bills (`2 · Fractional RWA`):**
     - *Fractional Asset Vault:* Deposit `$5+` USDC to mint fractional vaulted Gold (**`zGOLD`**, `$85/g`) and Sovereign T-Bills (**`zBOND`**, `$100/sh` earning **`5.20% APY`**) in one simple vault.
     - *Onchain Proof-of-Reserve:* Smart contracts verify the custodian's Zero-Knowledge reserve proof before every mint, strictly blocking supply above backed vault reserves.
     - *Result:* Own verified Gold & T-Bills without `$10k+` brokerage minimums.
  3. **ZK Boost & Auto-Repay (`3 · Private Boost`):**
     - *Private Credit Check (`~1s`):* Browser builds a local `Groth16` proof unlocking **+5% borrowing power** (`65%->70%` Gold, `80%->85%` Bond) without leaking salary files onchain.
     - *Automated Debt Sweep:* Sovereign `zBOND` interest (`5.20% APY`) accrues continuously and sweeps straight into your active debt principal to shrink balances automatically.
     - *Result:* Higher credit limit unlocked privately while bond yield actively repays debt.
  4. **Borrow & Pay via QR (`4 · QR Checkout`):**
     - *Atomic QR Checkout (`~250ms`):* Scan any merchant QR to lock collateral, borrow fresh USDC (`3.0% Base + 12.0% × Pool Utilization`), and settle payment in **one `$0`-gas tap**.
     - *Keep Appreciating Assets:* Access instant spending power without selling your gold or bonds, backed by an immutable onchain payment receipt & FX savings gauge.
     - *Result:* Spend real-world asset credit at checkout while keeping long-term upside.
- **Worked Real-World Example Strip:**
  - Pledged: **`$1,000 Gold + $1,000 T-Bills`** -> Credit Limit: **`$1,550 Max (+5% ZK)`** -> QR Spend: **`$300 (~$14.40/yr Cost)`** -> Bond Yield: **`~$52/yr Pays Off Debt`**
- **Speaker Notes:** Every step eliminates traditional DeFi friction. Users sign up with email and fingerprint in under 45 seconds without seed phrases or gas fees. Starting from $5, they buy zGOLD at $85/gram and zBOND at $100/share, strictly capped by onchain Proof-of-Reserve. A 1-second local ZK proof adds +5% borrowing power without leaking salary slips, and accrued 5.20% APY bond yield sweeps directly to pay off principal. At checkout, scanning a QR settles USDC to the merchant in ~250ms while keeping gold untouched.

---

## Slide 4 — Under the Hood: Architecture & Privacy Boundary
- **Section Label:** `04 · ARCHITECTURE`
- **5-Layer End-to-End Architecture:**
  1. **Passkey Signer (`WebAuthn`):** Biometric device wallet (`IndexedDB` encrypted key, zero third-party login keys).
  2. **Meta-Tx Relayer (`ERC-2771 Relay`):** Validates selector allowlist & EIP-712 deadline; sponsors Arbitrum gas (`$0` user ETH).
  3. **ZK Proof Verifier (`EdDSA + Poseidon`):** Verifies custody caps (Reserve) & income proofs (Credit Boost) onchain.
  4. **Vault & Credit Pool (`ERC-1155 Vault`):** Enforces reserve ceiling, accrues `5.20% APY`, prices collateral & liquidations.
  5. **QR Pay & Verify (`Receipt Logs`):** Settles merchant USDC transfers and publishes verifiable onchain receipts.
- **Zero-Knowledge Privacy Boundary & Onchain Necessity:**
  - **Zero-Knowledge Privacy Boundary (`rwa_credit_zk` Circuit):**
    - *Stays Private on Device (5 Inputs):* Monthly income figure, Loan default history, KYC / Identity records, Custodian audit PDFs, User Passkey secret.
    - *Verified Onchain (5 Outputs):* Reserves `>=` minted supply, Eligible `+5%` LTV status, Wallet-bound nullifier hash, Proof freshness (`<= 1h`), Payment receipt log.
    - *Bottom Guarantee:* Personal income numbers never enter calldata or public storage — only math proofs verify onchain.
  - **Why Blockchain + ZK Is Essential Here (4 Pillars):**
    - *Enforceable Reserve Caps:* Minting automatically reverts if supply exceeds latest custodian ZK Proof-of-Reserve.
    - *Deterministic Yield & Rates:* Borrow curve (`3% + 12%·U`) & `5.20%` T-bill accrual settle cleanly (`15%` protocol spread backs yield reserve).
    - *Anti-Front-Running Proof Lock:* Borrower address is constrained inside the ZK circuit so third parties cannot steal or replay proofs.
    - *Resilient Arbitrum L2 Execution:* Multi-RPC failover routing paired with `8-decimal` price feeds & in-browser WASM proving.
- **Speaker Notes:** Technically, five clean layers deliver self-custody without Web3 complexity. Device Passkeys sign EIP-712 payloads locally and an ERC-2771 relayer sponsors Arbitrum gas only for allowlisted functions. An onchain Circom Groth16 verifier checks custodian EdDSA signatures for vault reserve caps as well as borrower income eligibility—without ever receiving raw income amounts, audit files, or KYC data onchain. Proofs are cryptographically bound to the borrower's address to stop front-running, while smart contracts settle T-bill interest and liquidations trustlessly.

---

## Slide 5 — Risk Rules, Solvency & Stress Simulation
- **Section Label:** `05 · RISK & SECURITY`
- **Complete Protocol Risk Matrix (`8-Decimal Price Oracles`):**
  1. **`zGOLD` (Vaulted Gold):** `$85.00 / gram` · `65% -> 70%` LTV (`+5% ZK`) · `78% Liq · 8% Bonus` · Supply capped strictly by ZK Proof-of-Reserve.
  2. **`zBOND` (Sovereign T-Bills):** `$100.00 / share` · `80% -> 85%` LTV (`+5% ZK`) · `88% Liq · 5% Bonus` · Earns `5.20% APY` auto-swept to pay debt.
  3. **`Credit Pool Rules` (`USDC`):** `3.0% + 12.0% × U` Borrow APR · `15%` Protocol Spread -> Yield Reserve · `50%` Partial Close (`0.95 <= HF < 1.0`) · `100%` Full Close (`HF < 0.95`).
- **Bottom Two-Column Quantitative Security & Stress Analysis:**
  - **Protocol Security & Solvency Guardrails:**
    - *Reserve Integrity:* Minting rejects any transaction above custodian's ZK Proof-of-Reserve limit.
    - *Anti-Inflation & Full-Utilization Yield:* `1e6` virtual LP share offset prevents inflation exploits; checkpointed rewards accrue smoothly even at `100%` pool utilization.
    - *Oracle Freshness & Debt Clamp:* `24-hour` oracle timeout guards pricing; deep underwater loans trigger clean debt-clamped full liquidation.
    - *Strict Meta-Tx Allowlist:* Relayer executes only approved protocol methods w/ EIP-712 signature & replay nonces.
  - **Live Stress Scenario (`-40% Gold Market Shock`):**
    - *Conservative User (`$1k Gold + $1k Bond`, `$300` Debt):* Liquidation Threshold `$1,660` -> **Health Factor `5.53` (Safe)**; `$52/yr` T-bill yield covers `3.6×` annual borrow interest (`$14.40`).
    - *Max-LTV Crash (`-40%` Gold Drop: `$85/g -> $51/g` on `$1,400` Debt):* Pre-crash `HF 1.19` drops to weighted threshold `$1,348` -> **`HF 0.96 < 1.00`** -> triggers `50%` partial liquidation (`8%` liquidator bonus), keeping lenders `100%` solvent.
    - *Multi-Currency Spend Transparency:* Real-time `USD / INR` gauge displays exact savings vs. `24%–36%` informal lenders on every QR receipt.
- **Speaker Notes:** Both collateral tiers and lending pool mechanics follow deterministic risk math. zGOLD caps at 70% boosted LTV with a 78% threshold, while zBOND allows 85% boosted LTV with an 88% threshold and 5.20% APY debt auto-repayment. Lenders are shielded by a 1e6 virtual share offset, 24-hour oracle staleness checks, and two-tier liquidations. Under a simulated -40% gold price crash against a near-max $1,400 loan, Health Factor drops from 1.19 to 0.96—triggering a clean 50% partial liquidation that protects pool solvency.

---

## Slide 6 — Why Zeixus Wins: Market Edge & Adoption
- **Section Label:** `06 · MARKET EDGE`
- **5-Row Competitive Comparison Matrix:**

| Capability | Zeixus RWA | Pawnshops / Informal | Institutional RWA Apps | Traditional Crypto Loans |
| :--- | :--- | :--- | :--- | :--- |
| **Minimum Entry** | **`$5+` Fractional** | High / Physical Gold | `$1,000–$100k+` & KYC | Crypto Tokens Only |
| **Cost & Asset Yield** | **`~4.8%` APR + `5.2%` Auto-Repay** | `20%–36%` APR (`0%` Yield) | Yield Only (No QR Credit) | `5%–12%` APR (No RWA) |
| **Reserve Proof & Privacy** | **In-Browser ZK + Reserve Cap** | Invasive Manual Appraisal | Blind Periodic PDF Audits | Public Wallet Tracking |
| **Liquidation & Risk Model** | **Tiered `78%–88%` Soft Liq** | Full Asset Seizure / Default | Locked / T+2 Redemptions | Volatile Coin Liquidations |
| **Checkout & Onboarding** | **`<45s` Passkey + `$0` Gas QR** | In-Person Paperwork | Brokerage Bank Wires | Seed Phrases & Gas Fees |

- **Bottom Split:**
  - **Target User Segments & Measurable Impact:**
    - *Everyday Savers:* Earn `5.20% APY` on `$5+` T-Bills & keep long-term gold while unlocking `65%–70%` liquidity without taxable selling.
    - *Freelancers & Merchants:* Pay bills directly via QR at `~4.8%` gross APR (`$14.40/yr` per `$300`) instead of `24%–36%` (`$72–$108/yr`), saving `~$80–$94/yr`.
    - *DeFi Liquidity Providers:* Earn real borrowing APR (`3%–15%`) backed by audited bullion & sovereign bonds with automated shock liquidations.
  - **Architecture Readiness & Team Zeixus:**
    - *Modular Stack (`Arbitrum L2`):* `7` Solidity Smart Contracts (`Vault`, `CreditPool`, `Registry`, `Forwarder`, `Oracles`, `Verifier`, `USDC`) + `1` unified Circom ZK Circuit.
    - *Protocol & ZK Engineering (`Lead 1`):* Reserve-capped RWA minting, Synthetix yield checkpoints, shock liquidation logic, & Groth16 privacy circuit.
    - *Wallet, Relayer & UX (`Lead 2`):* Biometric Passkey embedded wallet, EIP-712 gasless relayer, multi-currency QR checkout & public proof explorer.
- **Speaker Notes:** Across all five buyer and risk dimensions, Zeixus closes every gap left by legacy options. Pawnshops seize physical gold and charge up to 36% APR; institutional RWA platforms lock out savers with $10k+ minimums and no instant checkout; traditional crypto protocols demand volatile collateral and seed phrases. Zeixus unites $5 fractional access, self-repaying T-bill yield, private ZK credit boosts, tiered liquidations, and <45s Passkey QR checkout—built cleanly by our 2-engineer team on Arbitrum.
