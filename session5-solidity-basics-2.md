# Session 5 – Solidity Basics II (Structs, Inheritance, Errors, Events)

## Goals
- Use advanced Solidity features to build production-ready contracts
- Implement proper event logging for frontend integration
- Apply inheritance and modifiers for code reusability
- Deploy and verify contracts on Base Sepolia

## Content
**Structs: Custom Data Types**
- Defining structs to model complex data (like objects in JavaScript)
- Storing structs in arrays and mappings
- Use cases: user profiles, token metadata, voting records

**Events: Logging for Frontend**
- What are events: permanent logs stored in transaction receipts (cheap storage)
- Indexed parameters: searchable/filterable event data
- How frontends listen to events for real-time updates
- Best practices: emit events for all state changes

**Custom Errors**
- Modern error handling: `error` keyword (saves gas vs string messages)
- When to use `require`, `revert`, and `assert`
- Error parameters for debugging

**Function Modifiers**
- Creating reusable validation logic
- Common patterns: `onlyOwner`, `nonReentrant`, `whenNotPaused`
- Modifier composition and execution flow

**Inheritance**
- Contract inheritance: extending base contracts
- `virtual` and `override` keywords
- Abstract contracts vs interfaces
- Multiple inheritance and C3 linearization

**Access Control Patterns**
- Ownable pattern: single administrator
- Role-based access control (RBAC)
- OpenZeppelin's `Ownable` and `AccessControl` contracts

## Hands-on
**Enhance the Counter Contract**

1. Update `src/Counter.sol` with events, modifiers, and custom errors:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   contract Counter {
       uint256 private count;
       address public owner;

       // Custom errors (saves gas)
       error Unauthorized();
       error CannotDecrementBelowZero();

       // Events for frontend integration
       event Incremented(address indexed user, uint256 newCount);
       event Decremented(address indexed user, uint256 newCount);
       event Reset(address indexed owner, uint256 timestamp);

       // Modifier for access control
       modifier onlyOwner() {
           if (msg.sender != owner) revert Unauthorized();
           _;
       }

       constructor(uint256 initialCount) {
           count = initialCount;
           owner = msg.sender;
       }

       function increment() external {
           count++;
           emit Incremented(msg.sender, count);
       }

       function decrement() external {
           if (count == 0) revert CannotDecrementBelowZero();
           count--;
           emit Decremented(msg.sender, count);
       }

       function getCount() external view returns (uint256) {
           return count;
       }

       function reset() external onlyOwner {
           count = 0;
           emit Reset(msg.sender, block.timestamp);
       }

       function transferOwnership(address newOwner) external onlyOwner {
           require(newOwner != address(0), "Counter: new owner is zero address");
           owner = newOwner;
       }
   }
   ```

2. Update tests in `test/Counter.t.sol` to verify events:
   ```solidity
   function testIncrementEmitsEvent() public {
       vm.expectEmit(true, false, false, true);
       emit Counter.Incremented(address(this), 11);
       counter.increment();
   }
   ```

3. Run tests:
   ```bash
   forge test -vvv
   ```

**Deploy to Base Sepolia**

1. Create deployment script `script/Counter.s.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   import "forge-std/Script.sol";
   import "../src/Counter.sol";

   contract CounterScript is Script {
       function run() external {
           uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");

           vm.startBroadcast(deployerPrivateKey);

           Counter counter = new Counter(0);
           console.log("Counter deployed to:", address(counter));

           vm.stopBroadcast();
       }
   }
   ```

2. Deploy to Base Sepolia:
   ```bash
   source .env
   forge script script/Counter.s.sol --rpc-url $BASE_SEPOLIA_RPC --broadcast
   ```

3. Verify on Basescan:
   ```bash
   forge verify-contract <DEPLOYED_ADDRESS> Counter \
     --chain-id 84532 \
     --etherscan-api-key $BASESCAN_API_KEY
   ```

**Verification**: Your contract should be deployed and verified on [Base Sepolia Basescan](https://sepolia.basescan.org/).

---

[← Previous: Session 4](session4-solidity-basics-1.md) | [Back to Course Overview](README.md) | [Next: Session 6 →](session6-token-development.md)
