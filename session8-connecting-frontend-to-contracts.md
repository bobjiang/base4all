# Session 8 – Connecting Frontend to Contracts (Hooks & Wallets)

## Goals
- Read and write to your deployed smart contracts from the frontend
- Master Wagmi hooks: `useAccount`, `useReadContract`, `useWriteContract`
- Handle transaction states: pending, success, error
- Build a complete UI for the Counter contract

## Content
**Wallet Integration with Wagmi**
- `useAccount()`: Get connected wallet address and connection status
- `useConnect()`: Programmatically connect wallets
- `useDisconnect()`: Disconnect wallet
- `useSwitchChain()`: Switch between networks (Base mainnet ↔ Sepolia)

**Reading from Contracts**
- `useReadContract()`: Read view/pure functions from smart contracts
  - Automatically updates when dependencies change
  - No gas cost (reading is free!)
  - Example: `balanceOf()`, `totalSupply()`, `getCount()`
- Contract ABIs: TypeScript types for type-safe contract calls
- Real-time data: automatic refetching on block changes

**Writing to Contracts**
- `useWriteContract()`: Send transactions to modify contract state
  - Returns transaction hash
  - Requires user wallet signature
  - Costs gas (user pays unless using Paymaster)
- `useWaitForTransactionReceipt()`: Wait for transaction confirmation
- `useSimulateContract()`: Pre-simulate transactions to catch errors before sending

**Transaction UX Best Practices**
- Loading states: "Waiting for signature...", "Transaction pending..."
- Success feedback: Show transaction hash, link to Basescan
- Error handling: Display user-friendly error messages
- Optimistic updates: Update UI before transaction confirms (with rollback)

**Contract ABIs and Type Safety**
- Export ABI from Foundry: `forge build` generates JSON
- Use `viem` for type-safe contract interactions
- Generate TypeScript types with wagmi CLI

## Hands-on
**Connect Your Frontend to the Counter Contract**

1. **Export your Counter ABI**:
   ```bash
   cd base-contracts
   forge build
   # ABI is in out/Counter.sol/Counter.json
   ```

2. **Create a contract configuration file** in your Next.js app:

   Create `app/contracts/counter.ts`:
   ```typescript
   import { baseSepolia } from 'viem/chains';

   // Paste the ABI from out/Counter.sol/Counter.json
   export const counterAbi = [
     {
       "inputs": [{"internalType": "uint256", "name": "initialCount", "type": "uint256"}],
       "stateMutability": "nonpayable",
       "type": "constructor"
     },
     {
       "inputs": [],
       "name": "decrement",
       "outputs": [],
       "stateMutability": "nonpayable",
       "type": "function"
     },
     {
       "inputs": [],
       "name": "getCount",
       "outputs": [{"internalType": "uint256", "name": "", "type": "uint256"}],
       "stateMutability": "view",
       "type": "function"
     },
     {
       "inputs": [],
       "name": "increment",
       "outputs": [],
       "stateMutability": "nonpayable",
       "type": "function"
     }
   ] as const;

   export const counterAddress = '0xYourDeployedCounterAddress' as `0x${string}`;
   ```

3. **Create a Counter component**:

   Create `app/components/Counter.tsx`:
   ```typescript
   'use client';

   import { useAccount, useReadContract, useWriteContract, useWaitForTransactionReceipt } from 'wagmi';
   import { counterAbi, counterAddress } from '../contracts/counter';
   import { baseSepolia } from 'viem/chains';

   export function Counter() {
     const { address, isConnected } = useAccount();

     // Read current count
     const { data: count, refetch } = useReadContract({
       address: counterAddress,
       abi: counterAbi,
       functionName: 'getCount',
       chainId: baseSepolia.id,
     });

     // Write: increment
     const { writeContract: increment, data: incrementHash, isPending: isIncrementing } = useWriteContract();

     // Write: decrement
     const { writeContract: decrement, data: decrementHash, isPending: isDecrementing } = useWriteContract();

     // Wait for transaction confirmation
     const { isLoading: isConfirming, isSuccess } = useWaitForTransactionReceipt({
       hash: incrementHash || decrementHash,
     });

     // Refetch count when transaction succeeds
     if (isSuccess) {
       refetch();
     }

     if (!isConnected) {
       return <p>Please connect your wallet to use the Counter</p>;
     }

     return (
       <div className="p-6 border rounded-lg">
         <h2 className="text-2xl font-bold mb-4">Counter</h2>
         <p className="text-4xl font-mono mb-6">{count?.toString() ?? '...'}</p>

         <div className="flex gap-4">
           <button
             onClick={() => increment({ address: counterAddress, abi: counterAbi, functionName: 'increment' })}
             disabled={isIncrementing || isConfirming}
             className="px-6 py-2 bg-blue-500 text-white rounded disabled:opacity-50"
           >
             {isIncrementing || isConfirming ? 'Incrementing...' : 'Increment'}
           </button>

           <button
             onClick={() => decrement({ address: counterAddress, abi: counterAbi, functionName: 'decrement' })}
             disabled={isDecrementing || isConfirming}
             className="px-6 py-2 bg-red-500 text-white rounded disabled:opacity-50"
           >
             {isDecrementing || isConfirming ? 'Decrementing...' : 'Decrement'}
           </button>
         </div>

         {(incrementHash || decrementHash) && (
           <p className="mt-4 text-sm">
             Transaction:
             <a
               href={`https://sepolia.basescan.org/tx/${incrementHash || decrementHash}`}
               target="_blank"
               className="text-blue-500 underline ml-2"
             >
               View on Basescan
             </a>
           </p>
         )}
       </div>
     );
   }
   ```

4. **Add the Counter to your main page**:

   Update `app/page.tsx`:
   ```typescript
   import { Counter } from './components/Counter';

   export default function Home() {
     return (
       <main className="container mx-auto p-8">
         <h1 className="text-4xl font-bold mb-8">My Base App</h1>
         <Counter />
       </main>
     );
   }
   ```

5. **Test the integration**:
   - Connect your wallet
   - Read the current count
   - Click "Increment" and approve the transaction
   - Watch the transaction on Basescan
   - See the count update automatically!

**Verification**: You should be able to read from and write to your Counter contract, with full transaction state handling.

---

[← Previous: Session 7](session7-frontend-onchainkit.md) | [Back to Course Overview](README.md) | [Next: Session 9 →](session9-identity-paymaster-growth.md)
