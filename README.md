# Zeixus RWA

**Fractional Gold & Sovereign T-Bills as Self-Repaying, Spendable DeFi Collateral on Arbitrum Sepolia.**

Zeixus RWA turns idle real-world savings (`zGOLD` vaulted gold and `zBOND` fractional sovereign Treasury yield notes, starting at **$5+**) into productive, self-repaying credit lines powered by in-browser Zero-Knowledge proofs, biometric Passkey embedded wallets, and gasless QR checkout.

---

## Core Architecture

1. **Zero-Key Passkey Wallet:** Device biometric (`WebAuthn`) + encrypted local signing (`<45s` onboarding, zero seed phrases, `$0` ETH gas).
2. **Gasless Meta-Transaction Relayer (`ERC-2771`):** Sponsors Arbitrum Sepolia fees cleanly via `ZeixusForwarder` for allowlisted user calls.
3. **Unified Parameterized ZK Engine (`Circom Groth16`):**
   - **Proof-of-Reserve:** Strictly caps tokenized `zGOLD` & `zBOND` minting `<=` custodian-verified vault custody.
   - **Private Credit Boost:** Proves income & clean repayment locally in `~1s` to unlock `+5%` borrowing LTV without exposing raw financial documents onchain.
4. **RWA Vault & Self-Repaying Credit Pool:** Deterministic collateralization (`65%–70%` Gold / `80%–85%` T-Bills), dynamic utilization APR (`3% + 12% × U`), automatic `5.20% APY` bond yield debt sweep, and health-factor liquidation stress defenses.
5. **Borrow-to-Pay QR Checkout & Verifier:** One-tap atomic borrow + merchant settlement (`~250ms` L2 finality) with immutable onchain audit receipts.

---

## Documentation & Pitch Suite (`docs/`)

- **Presentation Deck:**
  - [Zeixus_Round1_Idea_Deck.pdf](docs/Zeixus_Round1_Idea_Deck.pdf) *(6-slide 16:9 submission deck)*
  - [Zeixus_Round1_Idea_Deck.pptx](docs/Zeixus_Round1_Idea_Deck.pptx) *(Editable PowerPoint w/ native charts & speaker notes)*
  - [Zeixus_Round1_Idea_Deck.html](docs/Zeixus_Round1_Idea_Deck.html) *(Interactive browser presentation)*
  - [ROUND1_IDEA_DECK.md](docs/ROUND1_IDEA_DECK.md) *(Canonical deck script & speaker notes)*
- **Engineering & Protocol Specifications:**
  - [Zeixus_RWA_Technical_Specification.pdf](docs/Zeixus_RWA_Technical_Specification.pdf) *(9-page deep-dive architectural specification)*
  - [ZEIXUS_MASTER_PLAN.md](docs/ZEIXUS_MASTER_PLAN.md) *(End-to-end architecture, constants & cross-module source of truth)*
  - [CONTRACTS_AND_ZK_PLAN.md](docs/CONTRACTS_AND_ZK_PLAN.md) *(7 Solidity contracts, Circom circuit spec & interaction matrix)*
  - [BACKEND_AND_RELAYER_PLAN.md](docs/BACKEND_AND_RELAYER_PLAN.md) *(ERC-2771 relayer, EdDSA attestor, shock & log indexer APIs)*
  - [FRONTEND_PLAN.md](docs/FRONTEND_PLAN.md) *(Passkey wallet, in-browser ZK prover & Next.js UI flows)*

---

## Repository Status

- **Current Phase:** Architecture Specification & Pitch Deck *(Smart contracts, Circom circuits, and frontend implementation open in the Dec 18–26 Round 2 build window).*
- **Target Public Testnet:** Arbitrum Sepolia (`Chain ID: 421614`)
