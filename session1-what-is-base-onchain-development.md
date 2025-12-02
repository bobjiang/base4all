# Session 1 – What is Base & Onchain Development (High-Level)

## Goals
- Understand what Base is: an Ethereum Layer 2 built on the Optimism OP Stack
- Explain the difference between Layer 1 and Layer 2, and the benefits of building on Base
- Develop a mental model of the full-stack onchain development workflow
- Set up your development environment and wallet

## Content
**Base Overview**
- What is Base: A fast, low-cost, EVM-compatible Layer 2 blockchain built by Coinbase
- Why Base: ~10x lower gas fees than Ethereum L1, sub-second block times, backed by Coinbase ecosystem
- Key differences: L1 (Ethereum mainnet) vs L2 (Base) – security, cost, and speed trade-offs

**Development Flow on Base**
- Two development paths:
  - **Client-side**: Building user interfaces with OnchainKit (React components + TypeScript)
  - **Smart contracts**: Writing onchain logic with Solidity using Foundry or Hardhat
- How they work together: Frontend reads/writes to deployed smart contracts

**Fundamental Concepts**
- Ethereum accounts (EOA vs contract accounts)
- Transactions and gas (who pays, why it matters)
- EVM basics: how smart contracts execute
- Networks: Base Mainnet (production) vs Base Sepolia (testnet for development)

**Course Roadmap Preview**
- Sessions 2-6: Smart contract development (Solidity fundamentals → tokens)
- Sessions 7-9: Frontend integration (OnchainKit → wallet connections → advanced features)
- Session 10: Capstone project

## Hands-on
**Environment Setup**
1. Install development tools:
   - Code editor: [VS Code](https://code.visualstudio.com/) or [Cursor](https://cursor.sh/)
   - [Node.js LTS](https://nodejs.org/) (v18 or higher)
   - Git: `git --version` to verify installation

2. Create and configure an EVM wallet:
   - Install [Coinbase Wallet](https://www.coinbase.com/wallet) or [MetaMask](https://metamask.io/)
   - Secure your seed phrase (write it down safely!)
   - Add Base networks:
     - **Base Mainnet**: [chainid.network/chain/8453](https://chainid.network/chain/8453)
     - **Base Sepolia**: [chainid.network/chain/84532](https://chainid.network/chain/84532)

3. Get testnet funds:
   - Visit [Base Sepolia Faucet](https://www.coinbase.com/faucets/base-ethereum-goerli-faucet) or [Superchain Faucet](https://app.optimism.io/faucet)
   - Request test ETH for Base Sepolia (you'll need this for deploying contracts)
   - Verify balance in your wallet

**Verification**: You should have ~0.5 testnet ETH on Base Sepolia before next session.

---

[← Back to Course Overview](README.md) | [Next: Session 2 →](session2-ethereum-evm-fundamentals.md)
