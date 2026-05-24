# Threat Model: WRLDX6900

This document outlines the security posture and threat vectors for the WRLDX6900 ecosystem. 

Because the project utilizes Pump.fun for the generation and liquidity provision of its tokens, the standard smart contract risks (e.g., malicious mint functions, freeze authorities, upgradeable rug-pulls) are mitigated at the protocol level. 

The primary security focus of WRLDX6900 is the **Off-Chain Aggregator** and the **Public Treasury Management**.

## 1. Asset & Protocol Layer (Pump.fun)

### 1.1 Token Generation Event
*   **Threat:** Malicious token configuration (e.g., honeypot, hidden mint).
*   **Mitigation:** All tokens ($WRLDX and constituents) are launched exclusively via Pump.fun. The Pump.fun protocol hardcodes the tokenomics, ensures liquidity migration to Raydium, and permanently locks the LP tokens. Ownership is renounced upon migration.

## 2. Off-Chain Aggregation Layer

### 2.1 RPC Spoofing / Data Manipulation
*   **Threat:** A malicious actor compromises the RPC endpoints used by the WRLDX Aggregator to feed false price data, artificially inflating or deflating the displayed **WRLDX World Level**.
*   **Mitigation:** 
    *   The aggregator must utilize multiple, independent premium RPC providers (e.g., Helius, Triton) and calculate a median consensus for prices.
    *   Significant price deviations (e.g., >50% jump in 1 block) trigger an alert and halt the World Level update until manually verified or consensus is restored.

### 2.2 Aggregator Downtime (Denial of Service)
*   **Threat:** DDoS attack against `api.wrldx.fun`, preventing users and the SDK from fetching the live World Level.
*   **Mitigation:** The API is deployed behind robust edge caching and DDoS protection (e.g., Cloudflare). The calculation of the World Level is purely informational and does not affect the on-chain liquidity of the tokens.

## 3. Treasury & Buyback Execution

### 3.1 Unauthorized Treasury Access
*   **Threat:** A single point of failure in the Public Treasury wallet allows an attacker to drain accumulated fees before they are used for buybacks.
*   **Mitigation:** The Public Treasury must be configured as a **Multisig Wallet** (e.g., Squads V3) requiring M-of-N signatures from trusted community members and operators.

### 3.2 Buyback Front-Running / MEV Sandwiched
*   **Threat:** When the 50/25/25 automated buybacks occur on Jupiter, MEV bots detect the transaction and sandwich it, extracting value from the treasury.
*   **Mitigation:** All buyback transactions executed by the treasury watcher must utilize Jupiter's MEV-protection features, strict slippage tolerances, and randomized execution timings to prevent predictable extraction patterns.

## 4. Governance Manipulation

### 4.1 Sybil Voting / Flash Loan Attacks
*   **Threat:** An attacker uses a flash loan or borrows $WRLDX temporarily to gain Macro or Whale tier status and forces a malicious constituent (e.g., a honeypot they control outside of Pump.fun) into the registry.
*   **Mitigation:** 
    *   Governance snapshots are taken unpredictably.
    *   Only tokens officially launched via the WRLDX Pump.fun deployer account are eligible to be added to the registry. The aggregator explicitly ignores tokens launched by unverified wallets.
