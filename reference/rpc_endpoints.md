---
name: Ethereum RPC Endpoints
description: Use public RPCs from chainlist.org for on-chain data calls — no API key needed
type: feedback
---

For infrequent blockchain data calls, always use a public RPC from chainlist.org.

**Ethereum mainnet public RPC list:** https://chainlist.org/chain/1

**Why:** No API key, no signup, free for low-frequency reads (eth_call, eth_getStorageAt, eth_getLogs, etc.). Fine for puzzle investigation scripts and on-chain HTML viewers.

**How to apply:** Any time code needs to fetch from Ethereum — Python scripts, HTML viewers, investigation tools — default to a public RPC from that list rather than hardcoding one that might rate-limit or go down. If one endpoint fails, swap for another from the same page.

Current working endpoints used in this project:
- `https://ethereum.publicnode.com` — used in pixel_renders_v6.html
- `https://1rpc.io/eth` — used in Python scripts (requires User-Agent header)
