# NFT Pre-Mint Property Discovery

## Pattern

Some NFT contracts expose read functions that return token properties for ANY token ID — even unminted ones. This makes it possible to enumerate the entire collection's traits before anyone has minted.

## How It Works

If the contract stores properties in a mapping keyed by token ID (not gated by ownership), any external caller can read them:

```solidity
// This is queryable for any token ID, minted or not
mapping(uint256 => uint8) public tokenTrait;

// Anyone can call: tokenTrait(5000) → returns the trait even if 5000 isn't minted
```

### Example: Color Modes

```solidity
// craftToColorMode(uint256 tokenId) → uint8
// Returns: 0=none, 1=Red, 2=Green, 3=Blue
// Works on ANY token ID (0-9999), minted or not
```

Proof that properties are admin-pre-assigned (not set at mint time): historical `eth_call` showed a token's color was already set one block BEFORE it was claimed. The `claim()` calldata had no color parameter.

## Scanning All Properties

```bash
# Check every token ID in the collection
for i in $(seq 0 9999); do
  cast call $CONTRACT "craftToColorMode(uint256)(uint8)" $i --rpc-url $RPC
done
```

With parallel execution (30 threads), scanning 10,000 tokens takes ~3 minutes on a free RPC.

## Design Considerations

### If you WANT properties queryable pre-mint:
- Use a plain `mapping(uint256 => uint8)` or `mapping(uint256 => bytes)`
- Store properties at deploy time or via an admin setter
- Expose a `traitOf(uint256)` view function without ownership checks
- Alternative: deterministic formula `keccak256(tokenId, seed) % numTraits` — no storage needed

### If you DON'T want properties visible pre-mint:
- **Commit-reveal**: store `keccak256(trait || salt)` during deploy, reveal salt post-mint
- **VRF**: use Chainlink VRF for randomness at mint time (cannot be predicted)
- **Block-dependent**: `block.prevrandao` at mint (pseudo-random, miner-influenceable)
- **Gate the read function**: `require(ownerOf(tokenId) != address(0))` before returning

## Implications

An agent or bot can:
1. Call the read function for all token IDs in one pass
2. Identify the rarest traits before any minting occurs
3. Front-run mints to claim specific rare tokens

If this is undesirable, gate the property read behind ownership checks.
