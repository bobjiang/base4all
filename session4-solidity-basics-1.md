# Session 4 – Solidity Basics I (Contracts, Storage, Control Flow)

## Goals
- Master fundamental Solidity syntax and contract structure
- Understand state management: storage, memory, and calldata
- Implement and test a complete smart contract using Foundry
- Learn to write effective unit tests in Solidity

## Content
**Contract Structure**
- SPDX license identifier and pragma version
- Contract declaration and naming conventions
- State variables: persistent data stored on the blockchain
- Functions: view, pure, and state-changing functions
- Constructor: initializing contract state on deployment

**Function Visibility**
- `public`: callable from anywhere (internally, externally, other contracts)
- `external`: only callable from outside the contract (saves gas)
- `internal`: only within the contract and derived contracts
- `private`: only within the current contract

**Function Mutability**
- `view`: reads state but doesn't modify it
- `pure`: doesn't read or modify state (pure computation)
- State-changing functions: modify blockchain state (cost gas)

**Control Structures**
- Conditional logic: `if/else`, ternary operators
- Loops: `for`, `while` (use carefully – unbounded loops can run out of gas)
- Early returns and `require` for validation

**Memory Model**
- **Storage**: persistent, expensive, state variables live here
- **Memory**: temporary, cheaper, function arguments and local variables
- **Calldata**: read-only, cheapest, for external function parameters
- When to use each: gas optimization strategies

**Data Structures**
- Arrays: fixed-size vs dynamic, reading and writing
- Mappings: key-value storage (like hash tables), no iteration possible
- Nested structures: mapping of structs, arrays of mappings

## Hands-on
**Build a Counter Contract with Tests**

1. Create `src/Counter.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   contract Counter {
       uint256 private count;
       address public owner;

       constructor(uint256 initialCount) {
           count = initialCount;
           owner = msg.sender;
       }

       function increment() external {
           count++;
       }

       function decrement() external {
           require(count > 0, "Counter: cannot decrement below zero");
           count--;
       }

       function getCount() external view returns (uint256) {
           return count;
       }

       function reset() external {
           require(msg.sender == owner, "Counter: only owner can reset");
           count = 0;
       }
   }
   ```

2. Create `test/Counter.t.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   import "forge-std/Test.sol";
   import "../src/Counter.sol";

   contract CounterTest is Test {
       Counter public counter;
       address public user = address(0x1);

       function setUp() public {
           counter = new Counter(10);
       }

       function testInitialCount() public {
           assertEq(counter.getCount(), 10);
       }

       function testIncrement() public {
           counter.increment();
           assertEq(counter.getCount(), 11);
       }

       function testDecrement() public {
           counter.decrement();
           assertEq(counter.getCount(), 9);
       }

       function testCannotDecrementBelowZero() public {
           Counter newCounter = new Counter(0);
           vm.expectRevert("Counter: cannot decrement below zero");
           newCounter.decrement();
       }

       function testOnlyOwnerCanReset() public {
           vm.prank(user);
           vm.expectRevert("Counter: only owner can reset");
           counter.reset();
       }
   }
   ```

3. Run tests:
   ```bash
   forge test -vv
   ```

4. Check gas usage:
   ```bash
   forge test --gas-report
   ```

**Verification**: All tests should pass, and you should understand the gas cost of each operation.

---

[← Previous: Session 3](session3-dev-environment-foundry.md) | [Back to Course Overview](README.md) | [Next: Session 5 →](session5-solidity-basics-2.md)
