# Convex Real-Time Marketplace — Integration Plan

## What This Is

A plan for building a self-contained NFT marketplace frontend with real-time on-chain activity tracking using Convex as the backend. Convex handles the real-time layer — it indexes blockchain events and pushes updates to all connected browsers via WebSocket. No polling, no custom backend infrastructure.

## Architecture

```
Ethereum (contract events)
    ↓
Convex Action (indexer) — watches for new events, parses, stores
    ↓
Convex Database (tables: listings, sales, activity)
    ↓ WebSocket push (automatic, instant)
Browser (React + Convex client)
    ↓
User sees real-time listings, sales, activity feed
```

The browser also talks directly to the contract via wagmi/viem for write operations (list, buy, cancel). Convex handles the read/display side.

---

## Prerequisites

- Node.js 18+
- An Ethereum RPC endpoint (Alchemy or Infura recommended — need WebSocket support for the indexer)
- A Convex account (free tier works for development): https://www.convex.dev
- The marketplace smart contract deployed (with events for Listing, Sale, Cancellation)

---

## Step 1: Project Setup

```bash
npx create-next-app@latest marketplace --typescript --tailwind
cd marketplace
npm install convex
npx convex dev   # initializes Convex project, creates convex/ directory
npm install wagmi viem @tanstack/react-query
npm install @rainbow-me/rainbowkit  # optional, for wallet connect UI
```

Directory structure after setup:
```
marketplace/
├── convex/                  # Convex backend (auto-deployed)
│   ├── schema.ts            # Database schema
│   ├── listings.ts          # Queries: get listings, get activity
│   ├── indexer.ts           # Action: watches chain, writes to DB
│   └── crons.ts             # Scheduled jobs (poll for new events)
├── src/
│   ├── app/
│   │   ├── layout.tsx       # Providers (Convex, wagmi, RainbowKit)
│   │   ├── page.tsx         # Marketplace listing grid
│   │   └── token/[id]/      # Token detail + buy/list actions
│   ├── components/
│   │   ├── ListingCard.tsx
│   │   ├── ActivityFeed.tsx
│   │   └── ListTokenModal.tsx
│   └── lib/
│       ├── contracts.ts     # ABI + addresses
│       └── wagmi.ts         # wagmi config
├── .env.local               # CONVEX_DEPLOYMENT, RPC URLs
└── package.json
```

---

## Step 2: Convex Schema

Define the database tables that store indexed on-chain state.

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // Active listings
  listings: defineTable({
    tokenId: v.number(),
    seller: v.string(),          // address
    price: v.string(),           // wei as string (bigint-safe)
    contractAddress: v.string(),
    blockNumber: v.number(),
    txHash: v.string(),
    active: v.boolean(),
    listedAt: v.number(),        // timestamp
  })
    .index("by_active", ["active"])
    .index("by_token", ["tokenId"])
    .index("by_seller", ["seller"]),

  // Completed sales
  sales: defineTable({
    tokenId: v.number(),
    seller: v.string(),
    buyer: v.string(),
    price: v.string(),
    contractAddress: v.string(),
    blockNumber: v.number(),
    txHash: v.string(),
    soldAt: v.number(),
  })
    .index("by_token", ["tokenId"])
    .index("by_time", ["soldAt"]),

  // All activity (listings, sales, cancellations)
  activity: defineTable({
    type: v.union(v.literal("listed"), v.literal("sold"), v.literal("cancelled")),
    tokenId: v.number(),
    actor: v.string(),           // who performed the action
    price: v.optional(v.string()),
    buyer: v.optional(v.string()),
    blockNumber: v.number(),
    txHash: v.string(),
    timestamp: v.number(),
  })
    .index("by_time", ["timestamp"])
    .index("by_token", ["tokenId"]),

  // Indexer state (tracks last processed block)
  indexerState: defineTable({
    key: v.string(),
    lastBlock: v.number(),
  })
    .index("by_key", ["key"]),
});
```

---

## Step 3: Convex Indexer (Watches the Chain)

This is the critical piece — a Convex "action" that reads events from the blockchain and writes them to the database. It runs server-side on Convex's infrastructure.

```typescript
// convex/indexer.ts
import { action, internalMutation } from "./_generated/server";
import { v } from "convex/values";
import { createPublicClient, http, parseAbiItem } from "viem";
import { mainnet } from "viem/chains";

// Contract config — update these for your contract
const CONTRACT_ADDRESS = "0xYOUR_CONTRACT_ADDRESS" as const;
const RPC_URL = process.env.ETH_RPC_URL!;

// Event signatures — update to match your contract's events
const LISTED_EVENT = parseAbiItem(
  "event Listed(uint256 indexed tokenId, address indexed seller, uint256 price)"
);
const SOLD_EVENT = parseAbiItem(
  "event Sold(uint256 indexed tokenId, address indexed seller, address indexed buyer, uint256 price)"
);
const CANCELLED_EVENT = parseAbiItem(
  "event Cancelled(uint256 indexed tokenId, address indexed seller)"
);

const client = createPublicClient({
  chain: mainnet,
  transport: http(RPC_URL),
});

// Internal mutation to save indexed data (called by the action)
export const saveEvents = internalMutation({
  args: {
    listings: v.array(v.object({
      tokenId: v.number(),
      seller: v.string(),
      price: v.string(),
      blockNumber: v.number(),
      txHash: v.string(),
      timestamp: v.number(),
    })),
    sales: v.array(v.object({
      tokenId: v.number(),
      seller: v.string(),
      buyer: v.string(),
      price: v.string(),
      blockNumber: v.number(),
      txHash: v.string(),
      timestamp: v.number(),
    })),
    cancellations: v.array(v.object({
      tokenId: v.number(),
      seller: v.string(),
      blockNumber: v.number(),
      txHash: v.string(),
      timestamp: v.number(),
    })),
    newLastBlock: v.number(),
  },
  handler: async (ctx, args) => {
    // Save listings
    for (const listing of args.listings) {
      await ctx.db.insert("listings", {
        ...listing,
        contractAddress: CONTRACT_ADDRESS,
        active: true,
        listedAt: listing.timestamp,
      });
      await ctx.db.insert("activity", {
        type: "listed",
        tokenId: listing.tokenId,
        actor: listing.seller,
        price: listing.price,
        blockNumber: listing.blockNumber,
        txHash: listing.txHash,
        timestamp: listing.timestamp,
      });
    }

    // Save sales — also deactivate the listing
    for (const sale of args.sales) {
      // Find and deactivate the listing
      const existing = await ctx.db
        .query("listings")
        .withIndex("by_token", (q) => q.eq("tokenId", sale.tokenId))
        .filter((q) => q.eq(q.field("active"), true))
        .first();
      if (existing) {
        await ctx.db.patch(existing._id, { active: false });
      }

      await ctx.db.insert("sales", {
        ...sale,
        contractAddress: CONTRACT_ADDRESS,
        soldAt: sale.timestamp,
      });
      await ctx.db.insert("activity", {
        type: "sold",
        tokenId: sale.tokenId,
        actor: sale.seller,
        buyer: sale.buyer,
        price: sale.price,
        blockNumber: sale.blockNumber,
        txHash: sale.txHash,
        timestamp: sale.timestamp,
      });
    }

    // Save cancellations — deactivate the listing
    for (const cancel of args.cancellations) {
      const existing = await ctx.db
        .query("listings")
        .withIndex("by_token", (q) => q.eq("tokenId", cancel.tokenId))
        .filter((q) => q.eq(q.field("active"), true))
        .first();
      if (existing) {
        await ctx.db.patch(existing._id, { active: false });
      }

      await ctx.db.insert("activity", {
        type: "cancelled",
        tokenId: cancel.tokenId,
        actor: cancel.seller,
        blockNumber: cancel.blockNumber,
        txHash: cancel.txHash,
        timestamp: cancel.timestamp,
      });
    }

    // Update indexer state
    const state = await ctx.db
      .query("indexerState")
      .withIndex("by_key", (q) => q.eq("key", "lastBlock"))
      .first();
    if (state) {
      await ctx.db.patch(state._id, { lastBlock: args.newLastBlock });
    } else {
      await ctx.db.insert("indexerState", { key: "lastBlock", lastBlock: args.newLastBlock });
    }
  },
});

// The indexer action — fetches new events from the blockchain
export const pollEvents = action({
  args: {},
  handler: async (ctx) => {
    // Get last processed block
    const state = await ctx.runQuery(
      // You'll need a query for this — see queries section
      "indexer:getLastBlock" as any
    );
    const fromBlock = BigInt((state?.lastBlock ?? 0) + 1);
    const currentBlock = await client.getBlockNumber();

    if (fromBlock > currentBlock) return; // nothing new

    // Cap at 2000 blocks per poll to avoid RPC limits
    const toBlock = currentBlock - fromBlock > 2000n
      ? fromBlock + 2000n
      : currentBlock;

    // Fetch all three event types in parallel
    const [listedLogs, soldLogs, cancelledLogs] = await Promise.all([
      client.getLogs({
        address: CONTRACT_ADDRESS,
        event: LISTED_EVENT,
        fromBlock,
        toBlock,
      }),
      client.getLogs({
        address: CONTRACT_ADDRESS,
        event: SOLD_EVENT,
        fromBlock,
        toBlock,
      }),
      client.getLogs({
        address: CONTRACT_ADDRESS,
        event: CANCELLED_EVENT,
        fromBlock,
        toBlock,
      }),
    ]);

    // Get block timestamps for each unique block
    const blockNumbers = new Set([
      ...listedLogs.map((l) => l.blockNumber),
      ...soldLogs.map((l) => l.blockNumber),
      ...cancelledLogs.map((l) => l.blockNumber),
    ]);
    const timestamps: Record<string, number> = {};
    for (const bn of blockNumbers) {
      const block = await client.getBlock({ blockNumber: bn });
      timestamps[bn.toString()] = Number(block.timestamp);
    }

    // Parse events
    const listings = listedLogs.map((log) => ({
      tokenId: Number(log.args.tokenId),
      seller: log.args.seller!.toLowerCase(),
      price: log.args.price!.toString(),
      blockNumber: Number(log.blockNumber),
      txHash: log.transactionHash!,
      timestamp: timestamps[log.blockNumber.toString()] ?? 0,
    }));

    const sales = soldLogs.map((log) => ({
      tokenId: Number(log.args.tokenId),
      seller: log.args.seller!.toLowerCase(),
      buyer: log.args.buyer!.toLowerCase(),
      price: log.args.price!.toString(),
      blockNumber: Number(log.blockNumber),
      txHash: log.transactionHash!,
      timestamp: timestamps[log.blockNumber.toString()] ?? 0,
    }));

    const cancellations = cancelledLogs.map((log) => ({
      tokenId: Number(log.args.tokenId),
      seller: log.args.seller!.toLowerCase(),
      blockNumber: Number(log.blockNumber),
      txHash: log.transactionHash!,
      timestamp: timestamps[log.blockNumber.toString()] ?? 0,
    }));

    // Save to database (if there's anything to save)
    if (listings.length || sales.length || cancellations.length) {
      await ctx.runMutation("indexer:saveEvents" as any, {
        listings,
        sales,
        cancellations,
        newLastBlock: Number(toBlock),
      });
    } else {
      // Still update last block even if no events
      await ctx.runMutation("indexer:saveEvents" as any, {
        listings: [],
        sales: [],
        cancellations: [],
        newLastBlock: Number(toBlock),
      });
    }
  },
});
```

---

## Step 4: Convex Cron Job (Periodic Polling)

Schedule the indexer to run every 15-30 seconds.

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";

const crons = cronJobs();

crons.interval(
  "poll blockchain events",
  { seconds: 15 },
  "indexer:pollEvents"
);

export default crons;
```

---

## Step 5: Convex Queries (Read Data)

These are reactive — any connected client automatically gets updates when the underlying data changes.

```typescript
// convex/listings.ts
import { query } from "./_generated/server";
import { v } from "convex/values";

// All active listings
export const getActiveListings = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db
      .query("listings")
      .withIndex("by_active", (q) => q.eq("active", true))
      .order("desc")
      .collect();
  },
});

// Listings by seller
export const getListingsBySeller = query({
  args: { seller: v.string() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("listings")
      .withIndex("by_seller", (q) => q.eq("seller", args.seller.toLowerCase()))
      .filter((q) => q.eq(q.field("active"), true))
      .collect();
  },
});

// Single token listing
export const getTokenListing = query({
  args: { tokenId: v.number() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("listings")
      .withIndex("by_token", (q) => q.eq("tokenId", args.tokenId))
      .filter((q) => q.eq(q.field("active"), true))
      .first();
  },
});

// Recent activity feed (last 50 events)
export const getRecentActivity = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db
      .query("activity")
      .withIndex("by_time")
      .order("desc")
      .take(50);
  },
});

// Activity for a specific token
export const getTokenActivity = query({
  args: { tokenId: v.number() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("activity")
      .withIndex("by_token", (q) => q.eq("tokenId", args.tokenId))
      .order("desc")
      .take(20);
  },
});

// Sales history
export const getRecentSales = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db
      .query("sales")
      .withIndex("by_time")
      .order("desc")
      .take(20);
  },
});

// Indexer state (for the action to read)
export const getLastBlock = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db
      .query("indexerState")
      .withIndex("by_key", (q) => q.eq("key", "lastBlock"))
      .first();
  },
});
```

---

## Step 6: Frontend Providers

Wrap the app with Convex and wagmi providers.

```typescript
// src/app/layout.tsx
"use client";
import { ConvexProvider, ConvexReactClient } from "convex/react";
import { WagmiProvider, createConfig, http } from "wagmi";
import { mainnet } from "wagmi/chains";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL!);

const wagmiConfig = createConfig({
  chains: [mainnet],
  transports: { [mainnet.id]: http() },
});

const queryClient = new QueryClient();

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <ConvexProvider client={convex}>
          <WagmiProvider config={wagmiConfig}>
            <QueryClientProvider client={queryClient}>
              {children}
            </QueryClientProvider>
          </WagmiProvider>
        </ConvexProvider>
      </body>
    </html>
  );
}
```

---

## Step 7: Frontend Components

### Listing Grid (Real-Time)

```typescript
// src/app/page.tsx
"use client";
import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";

export default function Marketplace() {
  // This re-renders automatically when any listing changes
  const listings = useQuery(api.listings.getActiveListings);
  const activity = useQuery(api.listings.getRecentActivity);

  return (
    <div>
      <h1>Marketplace</h1>

      {/* Listings grid */}
      <div className="grid grid-cols-4 gap-4">
        {listings?.map((listing) => (
          <ListingCard key={listing._id} listing={listing} />
        ))}
      </div>

      {/* Real-time activity feed */}
      <aside>
        <h2>Live Activity</h2>
        {activity?.map((event) => (
          <ActivityItem key={event._id} event={event} />
        ))}
      </aside>
    </div>
  );
}
```

### Buy / List Actions (Direct Contract Interaction)

Write operations go directly to the blockchain via wagmi — NOT through Convex. Convex picks up the resulting events automatically via the indexer.

```typescript
// src/components/BuyButton.tsx
"use client";
import { useWriteContract, useWaitForTransactionReceipt } from "wagmi";
import { MARKETPLACE_ABI, MARKETPLACE_ADDRESS } from "@/lib/contracts";

export function BuyButton({ tokenId, price }: { tokenId: number; price: bigint }) {
  const { writeContract, data: hash } = useWriteContract();
  const { isLoading } = useWaitForTransactionReceipt({ hash });

  return (
    <button
      disabled={isLoading}
      onClick={() =>
        writeContract({
          address: MARKETPLACE_ADDRESS,
          abi: MARKETPLACE_ABI,
          functionName: "buyNow",
          args: [BigInt(tokenId)],
          value: price,
        })
      }
    >
      {isLoading ? "Confirming..." : `Buy for ${formatEther(price)} ETH`}
    </button>
  );
}
```

```typescript
// src/components/ListTokenModal.tsx
"use client";
import { useWriteContract } from "wagmi";
import { parseEther } from "viem";

export function ListTokenModal({ tokenId }: { tokenId: number }) {
  const [price, setPrice] = useState("");
  const { writeContract } = useWriteContract();

  const handleList = () => {
    writeContract({
      address: MARKETPLACE_ADDRESS,
      abi: MARKETPLACE_ABI,
      functionName: "listForSale",
      args: [BigInt(tokenId), parseEther(price)],
    });
  };

  return (
    <div>
      <input value={price} onChange={(e) => setPrice(e.target.value)} placeholder="Price in ETH" />
      <button onClick={handleList}>List for Sale</button>
    </div>
  );
}
```

---

## Step 8: Environment Variables

```bash
# .env.local
NEXT_PUBLIC_CONVEX_URL=https://your-project.convex.cloud

# Convex server-side (set via Convex dashboard > Settings > Environment Variables)
ETH_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
```

The RPC URL must be set in the Convex dashboard, not in `.env.local`, because the indexer runs on Convex's servers, not in the browser.

---

## How It All Connects

```
User clicks "List for Sale" at 0.5 ETH
    ↓
wagmi sends tx to the smart contract (browser → blockchain)
    ↓
Contract emits Listed(tokenId, seller, price) event
    ↓
[~15 seconds later]
    ↓
Convex cron fires pollEvents action
    ↓
Action calls eth_getLogs, finds the Listed event
    ↓
Action calls saveEvents mutation → writes to Convex DB
    ↓
[instant — WebSocket push]
    ↓
ALL connected browsers receive the update
    ↓
useQuery(api.listings.getActiveListings) re-renders
    ↓
New listing appears in the grid for everyone
```

The user who listed sees their tx confirm via wagmi's `useWaitForTransactionReceipt`. Everyone else sees it appear in the grid within ~15 seconds (the cron interval). The activity feed updates simultaneously.

---

## Convex Costs

- **Free tier**: 1M function calls/month, 1GB storage, 5 concurrent WebSocket connections
- **Pro**: $25/month for 10M calls, 10GB, unlimited connections
- For a marketplace with moderate activity, the free tier is sufficient for development and early launch

---

## What's NOT Covered (Future Additions)

- **Bidding / auction system** — would add `bids` table, more events
- **Token metadata caching** — Convex could cache tokenURI responses to avoid repeated RPC calls
- **Price history charts** — query `sales` table with time ranges
- **Notification system** — Convex can trigger webhooks or push notifications on new events
- **Multi-chain support** — add `chainId` field to all tables
- **IPFS/Arweave image caching** — proxy and cache NFT images server-side

---

## Key Decisions for the Implementing Agent

1. **Contract ABI**: The indexer needs the exact event signatures from your marketplace contract. Update `LISTED_EVENT`, `SOLD_EVENT`, `CANCELLED_EVENT` to match.

2. **Starting block**: Set the initial `lastBlock` in `indexerState` to the block your contract was deployed at. Otherwise the indexer tries to scan from block 0.

3. **Chain**: The plan assumes mainnet. For testnet (Sepolia), change the chain config in both wagmi and the indexer's viem client.

4. **Polling interval**: 15 seconds is a good default. Lower = more RPC calls (cost). Higher = more delay before UI updates. The events themselves are never missed — just delayed.

5. **Error handling**: The indexer action should handle RPC failures gracefully (retry logic, exponential backoff). Convex actions automatically retry on failure, but you may want explicit error handling for RPC-specific issues.
