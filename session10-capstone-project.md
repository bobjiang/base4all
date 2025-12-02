# Session 10 – Capstone: Ship a Real Base dApp

## Goals
- Apply everything learned to build a complete, production-ready dApp
- Deploy contracts to Base Sepolia (and optionally Base mainnet)
- Create a polished frontend with excellent UX
- Practice end-to-end blockchain development workflow

## Capstone Project Ideas

Choose one project to implement:

**Option 1: Onchain Voting / Poll dApp**
- Smart contract: Store poll questions, options, and votes
- Features: Create polls, cast votes, view results in real-time
- Advanced: Weighted voting (token-based), time-limited polls
- Similar to: [Base Docs Tally Example](https://docs.base.org/tutorials/build-with-base)

**Option 2: Crowdfunding Platform**
- Smart contract: Create campaigns, accept donations, withdrawal logic
- Features: Campaign creation, ETH donations, goal tracking, refunds if goal not met
- Advanced: Milestone-based funding, ERC-20 token rewards for backers

**Option 3: ERC-20 Token Dashboard**
- Smart contract: Custom ERC-20 with mint/burn capabilities
- Features: Display total supply, user balance, mint/transfer UI, holder list
- Advanced: Staking mechanism, governance voting

**Option 4: NFT Minting Platform**
- Smart contract: ERC-721 with metadata URI
- Features: Mint NFTs, gallery view, transfer functionality
- Advanced: On-chain metadata, traits/attributes, royalties

**Option 5: Your Own Idea!**
- Build something that interests you or solves a real problem
- Combine concepts: tokens + voting, NFTs + crowdfunding, etc.

## Required Features

Your capstone must include:

**Smart Contract (Foundry)**
- [ ] At least one Solidity contract deployed to Base Sepolia
- [ ] Comprehensive test coverage (`forge test` with multiple test cases)
- [ ] Events emitted for all state changes
- [ ] Custom errors for gas efficiency
- [ ] Proper access control (if needed)
- [ ] Verified on [Basescan](https://sepolia.basescan.org/)

**Frontend (Next.js + OnchainKit)**
- [ ] Wallet connection with clear status indicator
- [ ] At least one `useReadContract` call (display contract state)
- [ ] At least one `useWriteContract` call (modify contract state)
- [ ] Transaction state handling (loading, success, error)
- [ ] Links to Basescan for transactions and contract
- [ ] Responsive design (works on mobile)

**User Experience**
- [ ] Clear instructions for users (how to connect wallet, use the app)
- [ ] Loading states during async operations
- [ ] Error messages that are user-friendly (not raw contract errors)
- [ ] Success confirmations with transaction links
- [ ] Professional UI/UX (doesn't have to be fancy, but should be clean)

**Documentation**
- [ ] README.md with:
  - Project description and features
  - Deployed contract address(es)
  - Link to live frontend (Vercel/Netlify)
  - Screenshots or demo video
  - How to run locally
  - Technologies used

## Implementation Steps

**Phase 1: Plan & Design (30 minutes)**
1. Choose your project idea
2. Sketch the user flow (what can users do?)
3. Define smart contract functions (what data/logic onchain?)
4. Plan frontend components (what UI do you need?)

**Phase 2: Smart Contract Development (2-3 hours)**
1. Write contract in Foundry (`src/YourContract.sol`)
2. Write comprehensive tests (`test/YourContract.t.sol`)
3. Run tests: `forge test -vv`
4. Deploy to Base Sepolia: `forge script`
5. Verify on Basescan: `forge verify-contract`

**Phase 3: Frontend Development (2-3 hours)**
1. Create OnchainKit app (or use existing one)
2. Add contract ABI and address to config
3. Build React components for your UI
4. Implement read/write contract interactions
5. Add transaction state handling
6. Style and polish the UI

**Phase 4: Testing & Polish (1 hour)**
1. Test full user flow: connect wallet → read data → write transaction
2. Test error cases: wallet not connected, insufficient gas, contract errors
3. Get feedback from a friend or classmate
4. Add finishing touches

**Phase 5: Deploy & Document (30 minutes)**
1. Deploy frontend to [Vercel](https://vercel.com) (free, easy Next.js deployment)
2. Write README.md with all required information
3. Take screenshots or record a demo video
4. Share on social media (tag @base)!

## Stretch Goals (Optional)

Want to go further? Try these:

- [ ] Deploy to Base mainnet (with real but small amounts of ETH)
- [ ] Integrate Paymaster for sponsored transactions
- [ ] Add Basenames identity display
- [ ] Implement an interesting feature specific to your project
- [ ] Add analytics (track usage with CDP APIs)
- [ ] Submit to [Base Ecosystem directory](https://base.org/ecosystem)
- [ ] Open source your code on GitHub
- [ ] Write a blog post or tutorial about your project
- [ ] Present your project to the class

## Evaluation Criteria

Your capstone will be evaluated on:

1. **Functionality** (40%): Does it work? Are all required features implemented?
2. **Code Quality** (25%): Clean code, good tests, proper patterns
3. **User Experience** (20%): Intuitive, responsive, handles errors well
4. **Documentation** (15%): Clear README, good comments, easy to understand

## Resources

- [Base Tutorials](https://docs.base.org/tutorials)
- [OnchainKit Documentation](https://onchainkit.xyz)
- [Foundry Book](https://book.getfoundry.sh/)
- [Wagmi Hooks Reference](https://wagmi.sh/react/hooks)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)

## Submission

Share your completed project:
- GitHub repository URL (make it public)
- Live demo URL (Vercel deployment)
- Contract address on Base Sepolia (link to Basescan)
- Brief description (1-2 paragraphs)

**Congratulations on completing the Base blockchain development course!** 🎉

You've gone from blockchain basics to shipping a full-stack dApp on Base. You now have the skills to:
- Write and deploy secure smart contracts with Solidity and Foundry
- Build modern onchain frontends with OnchainKit and Next.js
- Create tokens (ERC-20 and ERC-721)
- Implement advanced features like identity and gas sponsorship

Keep building, keep learning, and welcome to the Base ecosystem!

---

[← Previous: Session 9](session9-identity-paymaster-growth.md) | [Back to Course Overview](README.md)
