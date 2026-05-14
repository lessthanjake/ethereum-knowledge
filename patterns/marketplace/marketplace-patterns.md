# NFT Marketplace — On-Chain Indexing Patterns

## Three approaches for keeping a website in sync with on-chain state

### 1. Custom Indexer + REST API (Artificial After All pattern)

**How artificial.han.io does it:**

A backend server periodically reads contract state and serves it via REST.

```
Ethereum → Indexer server (cron: poll currentOffer() on 256 contracts)
                ↓
         REST API (/pieces, /sales, /status)
                ↓
         Browser fetches on page load
```

- **Endpoint**: `https://indexer.artificial.han.io`
- `/pieces` — all 256 tokens with owner, forSale, salePrice
- `/sales` — all historical sales (from, to, price, block, tx)
- `/status` — totalMinted, mintPrice, maxSupply
- `/pixels/{address}` — cached pixel art (computed on-chain, cached off-chain)
- **NOT real-time** — browser must refresh to see changes
- **Simple**: just a server with a cron job calling `currentOffer()` on each contract
- **Good for**: small collections (256 tokens) with infrequent state changes

### 2. Convex Real-Time Backend (Real-Time Backend pattern)

**How a real-time NFT activity feed does it:**

Convex backend indexes blockchain events and pushes updates via WebSocket.

```
Ethereum → Convex Action (cron: eth_getLogs every 15s)
                ↓
         Convex Database (tables: events, tokens)
                ↓ WebSocket push (instant)
         ALL connected browsers update simultaneously
```

- **Real-time**: WebSocket push means no polling from the browser
- **Reactive queries**: React components re-render automatically when data changes
- **Tech**: Next.js + Convex + wagmi + RainbowKit
- **Good for**: live activity feeds, collections with frequent state changes
- **Cost**: Convex free tier = 1M calls/month; Pro = $25/month

See `convex-marketplace-plan.md` in parent directory for full implementation guide.

### 3. Direct RPC from Browser (simple, no backend)

Read contract state directly from the browser using ethers.js/viem.

```
Browser → eth_call to each contract → display result
```

- **No backend needed**
- For real-time: use WebSocket RPC (`wss://`) with `eth_subscribe` for events
- For periodic: `setInterval` + `eth_call` every N seconds
- **Limitation**: free RPCs rate-limit and timeout on heavy compute
- **Good for**: prototypes, small collections, when you control the RPC

### Comparison

| | Custom Indexer | Convex | Direct RPC |
|---|---|---|---|
| Real-time | No (poll) | Yes (WebSocket) | Yes (if wss) |
| Backend needed | Yes (server) | Yes (Convex) | No |
| Cost | Server hosting | $0-25/mo | RPC costs |
| Complexity | Medium | Medium | Low |
| Scales to | 10K+ tokens | 10K+ tokens | ~500 tokens |
| Best for | Small, infrequent | Live feeds | Prototypes |

## Artificial After All — Contract Sale Mechanism

Each of the 256 Artificial child contracts has a built-in marketplace:

```solidity
// Read sale status
currentOffer() → (bool active, uint256 value)

// Owner actions
listForSale(uint256 salePriceInWei)
cancelFromSale()

// Buyer action
buyNow() payable  // must send exact salePrice

// On sale: ownership transfers, ETH to seller via pendingWithdrawals
withdraw()  // seller pulls ETH (pull vs push pattern)
```

The indexer calls `currentOffer()` on all 256 contracts periodically and caches the result. The frontend fetches the cached state on page load.

**Factory contract**: (the factory address for whichever collection you are indexing)
- `isArtificial(address)` — verify a child contract
- `Created(address indexed artpiece, address indexed minter, uint256 seed)` — event emitted on deployment
- 256 total children, each a standalone contract


