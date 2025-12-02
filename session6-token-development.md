# Session 6 – Token Development on Base (ERC-20 / ERC-721)

## Goals
- Understand ERC-20 (fungible tokens) and ERC-721 (NFTs) standards
- Implement both token types using OpenZeppelin contracts
- Deploy tokens to Base Sepolia and interact with them
- Learn token best practices and common use cases on Base

## Content
**Token Standards Overview**
- **ERC-20**: Fungible tokens (each token is identical and interchangeable)
  - Use cases: currencies, governance tokens, reward points, stablecoins
  - Standard functions: `transfer()`, `balanceOf()`, `approve()`, `transferFrom()`
- **ERC-721**: Non-fungible tokens (each token is unique)
  - Use cases: digital art, collectibles, game items, proof of attendance
  - Standard functions: `ownerOf()`, `transferFrom()`, `tokenURI()`, `safeTransferFrom()`

**Why Use OpenZeppelin**
- Battle-tested, audited implementations
- Gas-optimized and secure
- Extensions for common features: mintable, burnable, pausable, access control
- Industry standard for token development

**Token Economics on Base**
- Low deployment costs (~$0.10 vs $50+ on Ethereum L1)
- Cheap transfers enable new use cases (micro-transactions, gaming tokens)
- NFT minting at scale: Base enables affordable NFT drops

**Practical Use Cases on Base**
- DeFi: Yield farming tokens, liquidity pool tokens
- Social tokens: Creator coins, community memberships
- Gaming: In-game currencies and items
- Identity: Soulbound tokens (non-transferable NFTs)

## Hands-on
**Install OpenZeppelin Contracts**
```bash
forge install OpenZeppelin/openzeppelin-contracts
```

**Build an ERC-20 Token**

1. Create `src/BaseToken.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
   import "@openzeppelin/contracts/access/Ownable.sol";

   contract BaseToken is ERC20, Ownable {
       constructor(uint256 initialSupply) ERC20("Base Token", "BASE") Ownable(msg.sender) {
           _mint(msg.sender, initialSupply * 10 ** decimals());
       }

       function mint(address to, uint256 amount) external onlyOwner {
           _mint(to, amount * 10 ** decimals());
       }
   }
   ```

2. Create `test/BaseToken.t.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   import "forge-std/Test.sol";
   import "../src/BaseToken.sol";

   contract BaseTokenTest is Test {
       BaseToken public token;
       address public user = address(0x1);

       function setUp() public {
           token = new BaseToken(1000000); // 1 million tokens
       }

       function testInitialSupply() public {
           assertEq(token.totalSupply(), 1000000 * 10 ** 18);
           assertEq(token.balanceOf(address(this)), 1000000 * 10 ** 18);
       }

       function testTransfer() public {
           token.transfer(user, 100 * 10 ** 18);
           assertEq(token.balanceOf(user), 100 * 10 ** 18);
       }

       function testMint() public {
           token.mint(user, 500);
           assertEq(token.balanceOf(user), 500 * 10 ** 18);
       }
   }
   ```

**Build an ERC-721 NFT**

1. Create `src/BaseNFT.sol`:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.20;

   import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
   import "@openzeppelin/contracts/access/Ownable.sol";

   contract BaseNFT is ERC721, Ownable {
       uint256 private _tokenIdCounter;
       string private _baseTokenURI;

       constructor(string memory baseURI) ERC721("Base NFT", "BNFT") Ownable(msg.sender) {
           _baseTokenURI = baseURI;
       }

       function mint(address to) external onlyOwner returns (uint256) {
           uint256 tokenId = _tokenIdCounter++;
           _safeMint(to, tokenId);
           return tokenId;
       }

       function _baseURI() internal view override returns (string memory) {
           return _baseTokenURI;
       }

       function setBaseURI(string memory baseURI) external onlyOwner {
           _baseTokenURI = baseURI;
       }
   }
   ```

2. Test the NFT:
   ```solidity
   function testMintNFT() public {
       uint256 tokenId = nft.mint(user);
       assertEq(nft.ownerOf(tokenId), user);
       assertEq(nft.balanceOf(user), 1);
   }
   ```

**Deploy Both Tokens to Base Sepolia**

1. Update `foundry.toml` to include OpenZeppelin:
   ```toml
   [profile.default]
   src = "src"
   out = "out"
   libs = ["lib"]
   remappings = ["@openzeppelin/=lib/openzeppelin-contracts/"]
   ```

2. Create deployment scripts for both tokens

3. Deploy:
   ```bash
   forge script script/DeployTokens.s.sol --rpc-url $BASE_SEPOLIA_RPC --broadcast
   ```

4. Verify on Basescan and interact with your tokens!

**Verification**: Both tokens should be deployed, verified, and visible on Base Sepolia Basescan.

---

[← Previous: Session 5](session5-solidity-basics-2.md) | [Back to Course Overview](README.md) | [Next: Session 7 →](session7-frontend-onchainkit.md)
