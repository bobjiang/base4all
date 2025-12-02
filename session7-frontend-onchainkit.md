# Session 7 – Frontend: Bootstrapping with OnchainKit

## Goals
- Understand OnchainKit and its role in Base development
- Bootstrap a production-ready onchain app with Next.js
- Configure the frontend stack: OnchainKit, Wagmi, and Viem
- Get your first wallet connection working

## Content
**What is OnchainKit?**
- Official React component library and TypeScript utilities from Base/Coinbase
- Pre-built UI components for common onchain interactions:
  - Wallet connection (`<ConnectWallet />`)
  - Identity display (`<Name />`, `<Avatar />`)
  - Transaction handling (`<Transaction />`)
  - Token displays, swaps, and more
- Why use OnchainKit: production-ready, accessible, Base-optimized

**The Frontend Stack**
- **Next.js 14+**: React framework with App Router (server components + client components)
- **Wagmi**: React Hooks for Ethereum (wallet connections, contract reads/writes)
- **Viem**: TypeScript interface for Ethereum (low-level, type-safe alternative to ethers.js)
- **OnchainKit**: High-level components built on top of Wagmi + Viem

**Project Templates**
- **Traditional web app**: Full Next.js application with routing and pages
- **Mini app**: Single-page onchain app (great for focused tools/utilities)
- Both come preconfigured with Base mainnet and Sepolia

**Coinbase Developer Platform (CDP) Integration**
- CDP API keys enable advanced features:
  - Smart Wallet support (account abstraction)
  - Paymaster integration (sponsor user gas fees)
  - Onchain data APIs
- Free tier available for development

## Hands-on
**Create Your OnchainKit App**

1. Run the create wizard:
   ```bash
   npx create-onchain@latest
   ```

2. Answer the prompts:
   - Project name: `my-base-app`
   - Template: Choose "Traditional web app" (or "Mini app" for simpler start)
   - Enable CDP features: Yes (you'll get a CDP API key automatically)

3. Navigate to your project:
   ```bash
   cd my-base-app
   ```

4. Install dependencies:
   ```bash
   npm install
   # or yarn install / pnpm install
   ```

5. Set up environment variables:
   - Create `.env.local` (the wizard may have done this)
   - Add your CDP API key from the output:
     ```env
     NEXT_PUBLIC_CDP_API_KEY=your_cdp_api_key
     NEXT_PUBLIC_ONCHAINKIT_PROJECT_NAME=my-base-app
     ```

**Run the Development Server**
```bash
npm run dev
```

Visit `http://localhost:3000` and see your app running!

**Explore the Project Structure**

1. **`app/page.tsx`**: Main page component
2. **`app/layout.tsx`**: Root layout with OnchainKit providers
3. **`app/providers.tsx`**: Wagmi + OnchainKit configuration
4. **`onchainkit.config.ts`**: OnchainKit settings (chains, appearance)

Key files to understand:
```typescript
// app/providers.tsx - configures Base networks
const config = getDefaultConfig({
  appName: 'My Base App',
  chains: [base, baseSepolia],
  ssr: true,
});
```

**Test Wallet Connection**

1. Click the "Connect Wallet" button in your app
2. Connect with your MetaMask or Coinbase Wallet
3. Switch to Base Sepolia network
4. Verify you see your wallet address displayed

**Verification**: You should have a running Next.js app with successful wallet connection to Base Sepolia.

---

[← Previous: Session 6](session6-token-development.md) | [Back to Course Overview](README.md) | [Next: Session 8 →](session8-connecting-frontend-to-contracts.md)
