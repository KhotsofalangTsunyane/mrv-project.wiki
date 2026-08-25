# Architecture Overview

## Core Components

### 1. Smart Contract (`EmissionsMRV.sol`)
- **Language:** Solidity 0.8.24
- **Network:** Sepolia Testnet
- **Role:** Manages all on-chain logic

### 2. Off-Chain Data Storage
- **Purpose:** Store full emissions reports
- **Security:** SHA-256 hashes link reports to on-chain records

### 3. Client Applications
- Hardhat for deployment and testing
- MetaMask for transaction signing
- Ethers.js for interaction

## Data Flow

1. **Facility Submission:**
   - Facility creates emissions report (off-chain)
   - Generates SHA-256 hash
   - Submits hash + metadata to smart contract

2. **Verification:**
   - Verifier retrieves report (off-chain)
   - Compares hash with on-chain record
   - Approves or rejects on-chain

3. **Audit:**
   - Anyone can query contract
   - Complete history available

## Security Model

| Role | Permissions |
|------|-------------|
| **Regulator** | Register facilities, manage verifiers |
| **Facility** | Submit records for own facility only |
| **Verifier** | Verify pending records |
| **Public** | Read-only access |

## Technology Stack

| Component | Technology |
|-----------|------------|
| Smart Contract | Solidity 0.8.24 |
| Testing | Hardhat + Chai |
| Wallet | MetaMask |
| Network | Sepolia (Ethereum testnet) |
| Deployment | Hardhat |
| Version Control | Git + GitHub |