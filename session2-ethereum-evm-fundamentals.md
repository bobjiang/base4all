# Session 2 – Ethereum & EVM Fundamentals (Base Learn)

## Goals
- Master the core concepts required to write and deploy smart contracts on Base
- Understand how the Ethereum Virtual Machine (EVM) executes code
- Write and deploy your first smart contract to Base Sepolia
- Navigate and use the [Base Learn](https://docs.base.org/base-learn/docs/welcome) curriculum

## Content
**Ethereum Application Architecture**
- Traditional web apps (client → server → database) vs dApps (client → wallet → blockchain)
- Common dApp patterns: DeFi protocols, NFT marketplaces, DAOs, social apps
- How Base fits into the Ethereum ecosystem

**Gas and Transaction Economics**
- What is gas: computational pricing for EVM operations
- Gas price vs gas limit vs total fee
- Why Base has lower gas costs than Ethereum mainnet (batch processing & L1 data compression)
- Estimating transaction costs on Base

**The Ethereum Virtual Machine (EVM)**
- High-level flow: Solidity → bytecode → EVM execution
- State changes: how transactions modify blockchain state
- Why Base is EVM-compatible: same smart contract code works on Ethereum and Base

**Development Networks**
- Mainnet vs testnet: when to use each
- Base Sepolia specifics: free testnet ETH, identical to mainnet behavior
- Using block explorers: [Basescan](https://sepolia.basescan.org/) for Base Sepolia

**Your First Smart Contract**
- Hello World contract structure
- Solidity basic types: `uint256`, `string`, `address`, `bool`
- State variables vs local variables
- Public vs private visibility

## Hands-on
**Complete Base Learn Modules**
1. Work through [Introduction to Solidity](https://docs.base.org/base-learn/docs/introduction-to-solidity/introduction-to-solidity-sbs):
   - Read about contract structure and basic syntax
   - Complete the "Hello World" contract exercise
   - Understand basic types: integers, strings, booleans, addresses

2. Deploy your first contract to Base Sepolia:
   - Use [Remix IDE](https://remix.ethereum.org/) for this session (we'll use Foundry next)
   - Write a simple `HelloBase` contract:
     ```solidity
     // SPDX-License-Identifier: MIT
     pragma solidity ^0.8.20;

     contract HelloBase {
         string public greeting = "Hello, Base!";
         uint256 public counter = 0;

         function increment() public {
             counter++;
         }
     }
     ```
   - Connect Remix to your wallet (Injected Provider)
   - Deploy to Base Sepolia and verify your transaction on Basescan
   - Call the `increment()` function and observe the state change

**Verification**: Save your contract address – you'll need it to verify on Basescan.

---

[← Previous: Session 1](session1-what-is-base-onchain-development.md) | [Back to Course Overview](README.md) | [Next: Session 3 →](session3-dev-environment-foundry.md)
