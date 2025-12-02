# Base Blockchain Development Tutorial

This repository contains a comprehensive 10-session curriculum for developers who want to learn Base blockchain development.

## Prerequisites

- **Required**: Solid foundation in JavaScript/TypeScript and React
- **Required**: Experience with Node.js and npm/package managers
- **Required**: Familiarity with Git and version control
- **No blockchain experience needed** – we'll start from the fundamentals

## What You'll Build

By the end of this course, you'll be able to:
- Understand Base as an Ethereum Layer 2 and its advantages
- Write, test, and deploy smart contracts using Solidity and Foundry
- Create ERC-20 tokens and ERC-721 NFTs
- Build full-stack onchain applications with OnchainKit, Next.js, and Wagmi
- Implement wallet connections, gas sponsorship, and onchain identity features
- Ship a complete dApp on Base testnet (and optionally mainnet)

## Course Sessions

### Part 1: Blockchain Fundamentals & Smart Contracts (Sessions 1-6)

1. **[Session 1 – What is Base & Onchain Development](session1-what-is-base-onchain-development.md)**
   - Understanding Base as an Ethereum Layer 2
   - L1 vs L2 architecture and benefits
   - Setting up your development environment and wallet
   - Getting testnet funds

2. **[Session 2 – Ethereum & EVM Fundamentals](session2-ethereum-evm-fundamentals.md)**
   - How the Ethereum Virtual Machine works
   - Gas and transaction economics
   - Writing and deploying your first smart contract
   - Introduction to Remix IDE

3. **[Session 3 – Setting Up Professional Dev Environment](session3-dev-environment-foundry.md)**
   - Installing and configuring Foundry
   - Setting up Base RPC endpoints
   - Environment security best practices
   - Project structure and workflow

4. **[Session 4 – Solidity Basics I](session4-solidity-basics-1.md)**
   - Contract structure and syntax
   - Storage, memory, and calldata
   - Data structures: arrays and mappings
   - Building and testing a Counter contract

5. **[Session 5 – Solidity Basics II](session5-solidity-basics-2.md)**
   - Events and custom errors
   - Function modifiers and inheritance
   - Access control patterns
   - Deploying and verifying contracts on Base Sepolia

6. **[Session 6 – Token Development](session6-token-development.md)**
   - ERC-20 fungible tokens
   - ERC-721 NFTs
   - Using OpenZeppelin contracts
   - Token economics on Base

### Part 2: Frontend Development & Advanced Features (Sessions 7-9)

7. **[Session 7 – Frontend: Bootstrapping with OnchainKit](session7-frontend-onchainkit.md)**
   - Understanding OnchainKit and the Base frontend stack
   - Creating a Next.js onchain app
   - Wagmi + Viem configuration
   - Wallet connection setup

8. **[Session 8 – Connecting Frontend to Contracts](session8-connecting-frontend-to-contracts.md)**
   - Reading from contracts with `useReadContract`
   - Writing to contracts with `useWriteContract`
   - Transaction state handling
   - Building a complete Counter UI

9. **[Session 9 – Identity, Paymaster & Growth](session9-identity-paymaster-growth.md)**
   - Implementing Basenames for onchain identity
   - Understanding Smart Wallets and account abstraction
   - Gas sponsorship with Paymaster
   - Growing your app in the Base ecosystem

### Part 3: Capstone Project (Session 10)

10. **[Session 10 – Capstone: Ship a Real Base dApp](session10-capstone-project.md)**
    - Building a complete production-ready dApp
    - Project ideas and requirements
    - Implementation phases
    - Deployment and documentation

## Course Structure

Each session includes:
- **Goals**: Clear learning objectives
- **Content**: Conceptual explanations and technical details
- **Hands-on**: Step-by-step exercises and code examples
- **Verification**: Checkpoints to ensure understanding

## Recommended Timeline

- **Beginner pace**: 2 sessions per week (5 weeks total)
- **Intermediate pace**: 3-4 sessions per week (2.5-3 weeks total)
- **Intensive pace**: 2 sessions per day (1 week total)

## Additional Resources

- [Base Official Documentation](https://docs.base.org/)
- [Base Learn](https://docs.base.org/base-learn/docs/welcome)
- [OnchainKit Documentation](https://onchainkit.xyz/)
- [Foundry Book](https://book.getfoundry.sh/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)
- [Wagmi Documentation](https://wagmi.sh/)

## Community & Support

- [Base Discord](https://discord.gg/buildonbase)
- [Base GitHub](https://github.com/base-org)
- [Base Ecosystem](https://base.org/ecosystem)
- [Base Twitter/X](https://twitter.com/base)

## Getting Help

If you get stuck:
1. Review the session materials and code examples
2. Check the official documentation links
3. Search for similar issues on GitHub or Stack Overflow
4. Ask questions in the Base Discord community
5. Consult with classmates or peers

## Contributing

Found an issue or have suggestions for improving this curriculum? Please open an issue or submit a pull request!

## License

This curriculum is open source and available for educational purposes.

---

**Ready to start?** Begin with [Session 1: What is Base & Onchain Development →](session1-what-is-base-onchain-development.md)
