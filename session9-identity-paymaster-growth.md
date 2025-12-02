# Session 9 – Identity, Paymaster & Growth Ecosystem

## Goals
- Implement onchain identity with Basenames for better UX
- Understand Smart Wallets and account abstraction
- Learn Paymaster concepts for gas sponsorship
- Explore strategies for growing your Base app

## Content
**Basenames: Onchain Identity**
- What are Basenames: human-readable names for Ethereum addresses (like ENS)
  - Example: `alice.base.eth` instead of `0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb`
- Benefits for your app:
  - Display friendly names instead of addresses
  - Build social features (follow users by name)
  - Professional branding for projects
- OnchainKit components: `<Name />`, `<Avatar />`, `<Identity />`
- How to integrate: automatic resolution with OnchainKit

**Smart Wallets & Account Abstraction**
- Traditional wallets (EOAs): users control private keys directly
- Smart Wallets: programmable wallets with advanced features
  - Gas sponsorship (Paymaster)
  - Batched transactions (multiple actions in one)
  - Social recovery (no seed phrase needed)
  - Session keys (limited permissions for apps)
- Base's Smart Wallet support via Coinbase Developer Platform

**Paymaster: Sponsored Gas**
- Problem: New users need ETH to pay gas before they can use your app
- Solution: Your app sponsors gas fees for users
- Use cases:
  - Onboarding: First transaction is free
  - Gaming: Players don't think about gas
  - Social apps: Seamless UX without crypto friction
- CDP Paymaster implementation (pay-per-use pricing)

**CDP Embedded Wallets**
- Email/social login instead of installing a browser extension
- Target new users who don't have crypto wallets
- Custodial approach: Coinbase manages keys securely
- Integration via CDP SDK and OnchainKit

**Growth on Base**
- Getting featured in the [Base Ecosystem directory](https://base.org/ecosystem)
- Applying for Base grants and builder programs
- Leveraging Base's social reach and Coinbase distribution
- Analytics: track onchain metrics with CDP APIs
- Community: Base Discord, developer events, hackathons

## Hands-on
**Option A: Integrate Basenames (Recommended)**

1. **Display Basename for connected wallet**:

   Update your Counter component to show identity:
   ```typescript
   import { Identity, Name, Avatar } from '@coinbase/onchainkit/identity';

   export function Counter() {
     const { address } = useAccount();

     return (
       <div>
         {address && (
           <Identity address={address} chain={baseSepolia}>
             <Avatar />
             <Name />
           </Identity>
         )}
         {/* ... rest of counter UI */}
       </div>
     );
   }
   ```

2. **Test with a Basename**:
   - Visit [base.org/names](https://base.org/names) to register a Basename
   - Connect your wallet in your app
   - See your Basename displayed instead of your address!

**Option B: Enable Paymaster for Sponsored Transactions**

1. **Configure CDP Paymaster**:

   Update your `app/providers.tsx`:
   ```typescript
   import { createConfig } from 'wagmi';
   import { paymasterClient } from '@coinbase/onchainkit/paymaster';

   const config = createConfig({
     // ... existing config
     client: paymasterClient({
       apiKey: process.env.NEXT_PUBLIC_CDP_API_KEY!,
     }),
   });
   ```

2. **Enable sponsored transactions**:
   - Wrap transaction calls with Paymaster support
   - Configure billing in [Coinbase Developer Portal](https://portal.cdp.coinbase.com/)
   - Test on Base Sepolia (free credits available)

**Option C: Add Embedded Wallet Support**

1. **Install CDP SDK**:
   ```bash
   npm install @coinbase/wallet-sdk
   ```

2. **Configure embedded wallet**:
   - Follow [CDP Embedded Wallet guide](https://docs.cdp.coinbase.com/wallet-sdk/docs/welcome)
   - Enable email/social login alongside MetaMask
   - Test with a new user flow (no crypto wallet needed)

**Resources to Explore**
- [OnchainKit Identity Docs](https://onchainkit.xyz/identity/identity)
- [CDP Paymaster Guide](https://docs.cdp.coinbase.com/paymaster/docs)
- [Base Ecosystem Submission](https://github.com/base-org/ecosystem)

**Verification**: Successfully integrate at least one advanced feature (Basenames, Paymaster, or Embedded Wallet).

---

[← Previous: Session 8](session8-connecting-frontend-to-contracts.md) | [Back to Course Overview](README.md) | [Next: Session 10 →](session10-capstone-project.md)
