# Session 3 – Setting Up Professional Dev Environment (Foundry + Base RPC)

## Goals
- Install and configure Foundry, the industry-standard toolkit for smart contract development
- Connect to Base RPC endpoints for deployment and testing
- Understand the Foundry workflow: compile, test, deploy, verify
- Set up environment variables and best practices for secure development

## Content
**Why Foundry?**
- Fast compilation and testing (written in Rust)
- Write tests in Solidity (not JavaScript) – same language as your contracts
- Built-in deployment scripts, gas profiling, and contract verification
- Recommended by Base for professional development

**Foundry vs Hardhat**
- Both are supported on Base and covered in [Base Learn](https://docs.base.org/base-learn/docs/hardhat/hardhat-setup-overview)
- Foundry: Faster, Solidity-native testing, preferred for advanced development
- Hardhat: JavaScript ecosystem, more plugins, easier for frontend developers
- This course uses Foundry (aligned with [Base's "Build an App" guide](https://docs.base.org/tutorials/build-with-base))

**RPC Endpoints**
- What is an RPC: Remote Procedure Call – how your local tools communicate with Base
- Public RPC endpoints (rate-limited but free)
- Premium RPC providers: [Alchemy](https://www.alchemy.com/), [QuickNode](https://www.quicknode.com/), [Chainstack](https://chainstack.com/) for production apps

**Environment Security**
- Never commit private keys or mnemonics to Git
- Using `.env` files and `.gitignore`
- Separate deployer accounts for testnet vs mainnet

## Hands-on
**Install Foundry**
1. Open your terminal and run:
   ```bash
   curl -L https://foundry.paradigm.xyz | bash
   ```
2. Restart your terminal or run:
   ```bash
   source ~/.bashrc  # or source ~/.zshrc for zsh users
   ```
3. Install the latest version:
   ```bash
   foundryup
   ```
4. Verify installation:
   ```bash
   forge --version
   cast --version
   ```

**Create Your First Foundry Project**
1. Create a project directory:
   ```bash
   mkdir base-contracts
   cd base-contracts
   forge init
   ```
2. Explore the generated structure:
   - `src/` – your smart contracts
   - `test/` – Solidity test files
   - `script/` – deployment scripts
   - `foundry.toml` – Foundry configuration

**Configure Base RPC Endpoints**
1. Create a `.env` file in your project root:
   ```bash
   # Base RPC URLs (public endpoints)
   BASE_MAINNET_RPC=https://mainnet.base.org
   BASE_SEPOLIA_RPC=https://sepolia.base.org

   # Your deployer private key (for testnet ONLY - never use mainnet keys here)
   PRIVATE_KEY=your_wallet_private_key_here

   # Basescan API key for contract verification (get from https://basescan.org/myapikey)
   BASESCAN_API_KEY=your_basescan_api_key
   ```

2. Add `.env` to `.gitignore`:
   ```bash
   echo ".env" >> .gitignore
   ```

3. Export your private key:
   - In MetaMask/Coinbase Wallet: Account Details → Export Private Key
   - **WARNING**: Only use a testnet-only wallet for development. Never use wallets with real funds.

**Test Your Setup**
1. Run the default tests:
   ```bash
   forge test
   ```
2. You should see output showing tests passing

**Optional: Set up a Premium RPC Provider**
- Sign up for [Alchemy](https://www.alchemy.com/) (free tier available)
- Create a new app for "Base" and "Base Sepolia"
- Replace public RPC URLs in `.env` with Alchemy endpoints
- Benefits: higher rate limits, better reliability, access to APIs

**Verification**: You should be able to run `forge test` successfully and have your `.env` configured.

---

[← Previous: Session 2](session2-ethereum-evm-fundamentals.md) | [Back to Course Overview](README.md) | [Next: Session 4 →](session4-solidity-basics-1.md)
