# Contract Investigation Playbook

How to understand an unknown contract from its address alone.

## Step 1: Basic Identity

```bash
cast call --rpc-url $RPC $ADDR "name()(string)"
cast call --rpc-url $RPC $ADDR "symbol()(string)"
cast call --rpc-url $RPC $ADDR "owner()(address)"
cast codesize --rpc-url $RPC $ADDR
```

## Step 2: Get Verified Source

```bash
# Etherscan API (needs key)
curl "https://api.etherscan.io/api?module=contract&action=getsourcecode&address=$ADDR&apikey=$KEY"

# Sourcify (no key needed)
curl -s "https://sourcify.dev/server/files/any/1/$ADDR"
```

## Step 3: Identify Token Type

```bash
# ERC-721?
cast call --rpc-url $RPC $ADDR "ownerOf(uint256)(address)" 1
cast call --rpc-url $RPC $ADDR "totalSupply()(uint256)"
cast call --rpc-url $RPC $ADDR "tokenURI(uint256)(string)" 1

# ERC-1155?
cast call --rpc-url $RPC $ADDR "uri(uint256)(string)" 1
cast call --rpc-url $RPC $ADDR "balanceOf(address,uint256)(uint256)" $HOLDER 1

# ERC-20?
cast call --rpc-url $RPC $ADDR "decimals()(uint8)"
cast call --rpc-url $RPC $ADDR "totalSupply()(uint256)"
```

## Step 4: Check for Proxy

If code size is tiny (<500 bytes), it's likely a proxy:

```bash
# Check implementation address
cast call --rpc-url $RPC $ADDR "implementation()(address)"

# Or read the EIP-1967 implementation slot
cast storage --rpc-url $RPC $ADDR 0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc
```

## Step 5: Find Extensions / Linked Contracts

```bash
# Manifold pattern
cast call --rpc-url $RPC $ADDR "getExtensions()(address[])"

# Custom patterns — try common names
for fn in "renderer()" "factory()" "parent()" "implementation()" "owner()"; do
  cast call --rpc-url $RPC $ADDR "${fn}(address)" 2>/dev/null && echo "$fn"
done
```

## Step 6: Read Events (Find History)

```bash
# Get function selector
cast sig "Transfer(address,address,uint256)"

# Read logs
cast logs --rpc-url $RPC --address $ADDR --from-block $DEPLOY_BLOCK --to-block latest
```

### Scanning a wallet's history with a contract

To answer "did wallet W ever transact token T", filter `Transfer` logs by the wallet as `topic[1]` (from) and `topic[2]` (to). The wallet address is padded left to 32 bytes:

```
topic[0] = 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef  # Transfer
topic[1] = 0x000000000000000000000000<wallet>                                  # indexed from
topic[2] = 0x000000000000000000000000<wallet>                                  # indexed to
topic[3] = tokenId (ERC-721) or absent (ERC-20)
```

**Always chunk small (≤10k blocks) and cross-verify on a second RPC.** Public RPCs silently return `[]` for queries they can't fully serve — see `reference/rpc_endpoints.md` for the table of which endpoints lied. A "zero hits" answer that wasn't validated against a known-positive case is worthless.

### Indexer alternative: Blockscout (no API key)

Useful as an independent check or when log scanning is flaky. Free, no signup:

```bash
# Token metadata (name, symbol, supply, holders)
curl -s "https://eth.blockscout.com/api/v2/tokens/$ADDR"

# All transfers for a token (paginated, 50 per page)
curl -s "https://eth.blockscout.com/api/v2/tokens/$ADDR/transfers"

# Current NFT holdings for an address, filtered to one collection
curl -s "https://eth.blockscout.com/api/v2/addresses/$WALLET/nft/collections?type=ERC-721"

# Contract creation tx (gives you the deploy block to bound a log scan)
curl -s "https://eth.blockscout.com/api/v2/addresses/$ADDR" | jq .creation_transaction_hash
```

Caveat: Blockscout's `/addresses/{w}/token-transfers?token={t}` filter returned empty in testing even for active tokens — prefer scanning the token's transfer feed and filtering client-side, or query the address feed without the token filter.

### Etherscan API note

V1 endpoints (`api.etherscan.io/api?...`) are deprecated and now return `"NOTOK"` with a migration hint. Use V2 with explicit `chainid`:

```bash
curl "https://api.etherscan.io/v2/api?chainid=1&module=account&action=tokennfttx&contractaddress=$ADDR&address=$WALLET&apikey=$KEY"
```

## Step 7: ENS Reverse Lookup

```bash
cast lookup-address --rpc-url $RPC $ADDR
cast resolve-name --rpc-url $RPC "name.eth"
```

## Step 8: Trace Deployer

Check Etherscan for the creation transaction. The deployer address often connects multiple contracts from the same creator.

## Common Gotchas

- **Free RPCs timeout** on heavy compute (>10s). Use `anvil --fork-url` for local execution.
- **`totalSupply()`** may not exist on all ERC-721s (it's from ERC-721Enumerable).
- **Proxy contracts** delegate all calls — the ABI you need is the implementation's, not the proxy's.
- **Colored/access-controlled data** may revert for non-owners. Try `craftToPayload()` or similar unrestricted read functions.
- **Event logs** require knowing the deployment block. Start from a recent block and work backward if needed.
