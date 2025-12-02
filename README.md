This is a repo for [basechain](https://www.base.org/) tutorial for new developers.

Assumption:
- Basic JavaScript/TypeScript + React.
- New to blockchain, not to coding.

## Session 1 – What is Base & Onchain Development (High-Level)

### Goals
- Understand what Base is (Ethereum L2 using Optimism OP Stack). ￼
- Understand the difference between L1 vs L2, and why building on Base.
- Get a mental model of the onchain development flow on Base (client-side vs smart contracts). ￼

### Content
- Base overview: fast, low-cost, EVM-compatible L2 built by Coinbase. ￼
- The “development flow” page: client-side development with OnchainKit vs smart contract development with Hardhat/Foundry. ￼
- Conceptual topics:
- Ethereum accounts, transactions, gas, EVM basics.
- Testnets vs mainnet, Base mainnet vs Base Sepolia.
- Walkthrough of Base Learn curriculum structure so they know the path: onchain concepts, Solidity, tokens, and onchain app hooks. ￼

### Hands-on
- Install VS Code (or cursor, preferred IDE), Node.js (LTS), Git.
- Create a Coinbase or other EVM wallet; add Base and Base Sepolia networks.
- Apply the test tokens from Sepolia networks.

## Session 2 – Ethereum & EVM Fundamentals (Base Learn)

### Goals
- Learn the fundamental concepts needed to write smart contracts on Base.
- Get comfortable with the Base Learn structure. ￼

### Content
From the Base Learn topics list: ￼
- Ethereum applications & typical dApps.
- Gas usage in Ethereum transactions.
- EVM diagram and how bytecode executes.
- Test networks, deployment to Base Sepolia.
- Hello World contract & basic types.

### Hands-on
- Work through Base Learn intro modules:
- Hello World + Basic Types.
- Test networks + deployment to Base Sepolia.

## Session 3 – Setting Up Dev Environment (Foundry / Hardhat + Base RPC)

### Goals
- Set up a professional dev environment for contract development on Base.
- Connect to Base RPC endpoints.

### Content
- Development with Foundry or Hardhat on Base (both are covered in Base Learn). ￼
- How to configure Base RPC URLs and fund a deployer account.

### Hands-on (Foundry-focused, as per Base’s “Build an App” guide) ￼
- Install Foundry:
- curl -L https://foundry.paradigm.xyz | bash
- foundryup
- Create contracts folder and init Foundry project.
- Create .env with:
- BASE_RPC_URL=https://mainnet.base.org
- BASE_SEPOLIA_RPC_URL=https://sepolia.base.org
- Load env and test forge test.
- Optional: set up a node provider (Alchemy, Chainstack, etc.) for Base. ￼

## Session 4 – Solidity Basics I (Contracts, Storage, Control Flow)

### Goals
- Understand basic Solidity syntax and contract structure.
- Learn how state and storage work.

### Content (aligned with Base Learn’s Solidity topics): ￼
- Introduction to Solidity & contract structure.
- State variables, functions, visibility, and mutability.
- Control structures (if/else, loops).
- Storage vs memory vs calldata.
- Arrays & mappings as core data structures.

### Hands-on
- Implement a simple Counter contract in contracts/src/Counter.sol.
- Write Foundry tests:
- Test increment / decrement.
- Test initial state.
- Run forge test and reason about gas.

## Session 5 – Solidity Basics II (Structs, Inheritance, Errors, Events)

### Goals
- Learn more advanced Solidity constructs used in real dApps.

### Content (again mirroring Base Learn structure): ￼
- Structs and how to model more complex data.
- Inheritance and abstract contracts.
- Function modifiers and access control patterns.
- Events and logging.
- Errors and revert patterns (custom errors, require/assert).

### Hands-on
- Extend the Counter to:
- Emit events on increment/decrement.
- Use modifiers for access control.
- Use custom errors for invalid operations.
- Deploy to Base Sepolia with Foundry:
- forge script + forge create using your Base Sepolia RPC.
- Verify on Basescan using the relevant guide. ￼

## Session 6 – Token Development on Base (ERC-20 / ERC-721)

### Goals
- Understand token standards and how to deploy them on Base.
- Build one fungible token and one NFT.

### Content (from Token Development in Base Learn): ￼
- Token basics: ERC-20 vs ERC-721.
- Minimal tokens vs fully featured implementations.
- Practical use cases on Base (DeFi, NFTs, social tokens).

### Hands-on
- Implement an ERC-20 token:
- Name, symbol, initial supply.
- Mint to deployer.
- Implement an ERC-721 NFT:
- Simple metadata (tokenURI).
- Deploy both to Base Sepolia.
- Verify via Basescan guides.

## Session 7 – Frontend: Bootstrapping with OnchainKit

### Goals
- Create a fully working onchain web app front end on Base using OnchainKit.
- Get comfortable with Next.js + Wagmi + Viem stack as preconfigured in the quickstart. ￼

### Content
- What OnchainKit is and why Base recommends it for client-side dev: React components + TypeScript utilities for onchain UIs. ￼
- Overview of the quickstart:
- npx create-onchain
- Mini app vs traditional web app.
- CDP API key integration for wallets & Paymaster. ￼

### Hands-on
- Run:
- npx create-onchain
- choose project name, answer CLI questions.
- Install deps and run dev server:
- npm install
- npm run dev
- Explore generated project:
- Next.js app router.
- OnchainKit provider setup.
- Wagmi + Viem Base configuration. ￼

## Session 8 – Connecting Frontend to Contracts (Hooks & Wallets)

### Goals
- Interact with Base contracts from OnchainKit front end.
- Learn the key hooks from Base Learn / OnchainKit docs. ￼

### Content
- Wallet connectors and useAccount hook to get connected address. ￼
- useReadContract for reading onchain state (e.g., balanceOf, totalSupply). ￼
- useWriteContract and useSimulateContract for sending transactions, with pre-simulation. ￼
- Handling loading/error/tx status UX.

### Hands-on
- Add a page in the OnchainKit app that:
- Connects wallet.
- Reads Counter value from Base Sepolia.
- Allows increment/decrement via buttons.
- Shows tx pending/success/error states.

## Session 9 – Identity, Paymaster & Growth Ecosystem (Optional but Powerful)

### Goals
- Learn how to go beyond raw wallets: identity and gas sponsorship.
- Understand how Base + CDP fit together. ￼

### Content
- Basenames and onchain identity for friendlier UX. ￼
- Base Account & CDP Embedded Wallets:
- Serving existing Base users + new users with email/social login. ￼
- Paymaster concepts: sponsoring gas so users don’t need ETH upfront (explained in Base docs & CDP docs). ￼
- Data-driven growth & getting featured in Base app ecosystems. ￼

### Hands-on (pick 1–2 depending on time)
- Integrate Basenames or profile display in your app.
- Configure CDP Embedded Wallet in dev environment (test keys).
- Add a simple Paymaster-style flow (even if mock/partial) to show how gas could be sponsored.

## Session 10 – Capstone: Ship a Real Base dApp

### Goals
- Put everything together into a small but real onchain app.
- Deploy to Base Sepolia and optionally Base mainnet.

### Capstone Ideas
- “Onchain Tally / Poll” dApp (similar to the Base docs example): users vote, results stored onchain. ￼
- Simple crowdfunding vault.
- An ERC-20 + front end dashboard (mint + transfer).
- Simple NFT minter with gallery UI.

### Requirements
- At least one smart contract deployed on Base Sepolia.
- Frontend built with OnchainKit using:
- Wallet connect.
- useReadContract & useWriteContract.
- Clear UX for:
- Connecting wallet.
- Performing at least one contract write.
- Seeing transaction status on Base.

### Stretch Goals
- Deploy to Base mainnet with small amounts.
- Verify contracts on Basescan.
- Add Paymaster integration so users don’t need to pay gas in ETH.
- Document the project in a short README with links to:
- Deployed contract addresses.
- Frontend URL.
- Screenshots.
