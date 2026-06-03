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

## Gotcha: silent-empty `eth_getLogs` on public RPCs

Public RPCs can return `{"result": []}` with no error for log queries they can't fully serve — usually when the block range is too wide, the node behind a load-balancer lacks a full log index, or the node is mid-sync. The query *looks* like a clean "no matches" but is actually unanswered.

Observed during an NFT history scan: a ~6,800-block query on a contract returned 0 logs from `publicnode`, while the same filter on a single block inside that window returned the 5 actual `Transfer` logs. Trusting the first answer would have produced a confidently wrong "this wallet never held the token."

Cross-RPC test of the same single-block log query (`eth_getLogs` for a known `Transfer`):

| Endpoint                              | Result          |
|---------------------------------------|-----------------|
| `ethereum-rpc.publicnode.com`         | 5 logs (correct)|
| `eth.drpc.org`                        | 5 logs (correct)|
| `rpc.mevblocker.io`                   | 5 logs (correct)|
| `eth-mainnet.public.blastapi.io`      | 5 logs (correct)|
| `1rpc.io/eth`                         | **0 logs (wrong, silent)** |
| `rpc.flashbots.net`                   | **0 logs (wrong, silent)** |
| `eth.merkle.io`                       | error (`no response`)      |
| `eth.llamarpc.com`                    | HTTP 503                   |

**How to apply when scanning logs:**
- Chunk the range small (≤10k blocks) and rotate across multiple reliable RPCs.
- Cross-verify on a second RPC before reporting "zero hits" as a real answer.
- Validate the scan methodology against a known-positive case (a wallet you *know* transacted) before trusting a known-negative result.
- For NFT/token history specifically, Blockscout's no-key API is a useful independent check — see `tooling/contract-investigation.md` Step 6.
