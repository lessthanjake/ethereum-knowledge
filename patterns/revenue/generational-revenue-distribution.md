# Generational Revenue Distribution Planning

## Status: PLANNING ONLY — Not yet implemented

## Reference: doTERRA Unilevel Compression

doTERRA's MLM rewards **depth over proximity**. The deeper ancestors earn MORE per transaction, not less.

| Level | Relationship            | Payout |
|-------|-------------------------|--------|
| 1     | Direct recruit (parent) | 2%     |
| 2     | Grandparent             | 3%     |
| 3     | Great-grandparent       | 5%     |
| 4     | 4th gen up              | 5%     |
| 5     | 5th gen up              | 7%     |
| 6     | 6th gen up              | 7%     |
| 7     | 7th gen up              | 7%     |

The parent gets the smallest cut. The person who started the chain earns the most per transaction. This incentivizes building deep trees — you want your recruits to recruit, because YOU earn more from their depth than from your direct sales.

---

## Chosen Model: Sliding 7-Level Window

### Core Rules

1. **Platform always earns 3%** — fixed, deducted first, regardless of depth
2. **Revenue flows to the 7 nearest ancestors** — a sliding window that moves with the tree
3. **Nobody outside the 7-level window earns anything** — including Gen-0 once the tree is deep enough
4. **Depth is rewarded** — higher-level ancestors in the window earn more than the parent
5. **Unclaimed tiers** (when fewer than 7 ancestors exist) roll to the highest ancestor in the window

### Fixed Tier Percentages (within the 7-level window)

```
Platform:                  3%  (always)
Level 1 — Parent:          2%
Level 2 — Grandparent:     4%
Level 3 — Great-GP:        6%
Level 4 — 4th ancestor:    8%
Level 5 — 5th ancestor:   10%
Level 6 — 6th ancestor:   12%
Level 7 — 7th ancestor:   15%
                          ────
Subtotal fixed tiers:     60%
Remainder:                37%  → split evenly among existing levels in window
```

### How the Window Slides

The window always starts at the parent and walks UP 7 levels. Once the tree is deeper than 7, earlier ancestors fall out of scope.

| Mint event | Who earns (window) | Who's out of scope |
|---|---|---|
| Gen-1 minted | Gen-0 only (gets 97%) | — |
| Gen-3 minted | Gen-2, Gen-1, Gen-0 | — |
| Gen-7 minted | Gen-6 through Gen-0 (full window) | — |
| Gen-8 minted | Gen-7 through Gen-1 | **Gen-0 out** |
| Gen-10 minted | Gen-9 through Gen-3 | Gen-0, 1, 2 out |
| Gen-15 minted | Gen-14 through Gen-8 | Gen-0 through 7 all out |

### Example Payouts

**Gen-1 mint (shallow — 1 ancestor in window):**
```
Platform  → 3%  = 0.003 ETH
Gen-0     → 97% = 0.097 ETH  (only ancestor, gets base + all remainder)
```

**Gen-3 mint (3 ancestors in window):**
```
Platform       → 3%
Parent (G2)    → 2%  + 12.3% remainder = 14.3%
Gen-1          → 4%  + 12.3% remainder = 16.3%
Gen-0          → 6%  + 12.3% remainder = 18.3%
Missing L4-L7  → their 45% base redistributed among existing 3 levels (+15% each)
                 (already included in remainder split above)
```
Gen-0 total: ~48.3% (remainder from missing tiers flows up)

**Gen-7 mint (full 7-level window, all tiers populated):**
```
Platform       → 3.0%
Parent (G6)    → 2%  + 5.3% = 7.3%
Grandparent    → 4%  + 5.3% = 9.3%
Great-GP       → 6%  + 5.3% = 11.3%
Level 4        → 8%  + 5.3% = 13.3%
Level 5        → 10% + 5.3% = 15.3%
Level 6        → 12% + 5.3% = 17.3%
Gen-0 (L7)     → 15% + 5.3% = 20.3%
```
Gen-0 total: 20.3% — still the biggest slice but not extractive.

**Gen-15 mint (deep tree — Gen-0 is OUT of window):**
```
Platform       → 3.0%
Parent (G14)   → 7.3%
G13            → 9.3%
G12            → 11.3%
G11            → 13.3%
G10            → 15.3%
G9             → 17.3%
G8             → 20.3%
Gen-7 and below → nothing. Out of window.
```
Gen-0 earns zero. The system is self-sustaining at this depth.

### Gen-0 Earnings Curve Over Time

| Tree depth | Gen-0's effective share |
|---|---|
| Gen-1 | 97% |
| Gen-2 | ~75% |
| Gen-3 | ~48% |
| Gen-4 | ~35% |
| Gen-5 | ~25% |
| Gen-6 | ~22% |
| Gen-7 | ~20% (minimum while in window) |
| Gen-8+ | 0% (out of window) |

Gen-0 holders are richly rewarded for fostering the first 7 generations of depth. After that, their influence — both visual (degradation) and economic (revenue) — has faded completely. Just like the art.

---

## Thematic Alignment

The sliding window mirrors the art degradation:
- **Visual**: By Gen-7+ the art is barely recognizable. By Gen-10+ it's noise.
- **Economic**: By Gen-8 the founder is out of the revenue window. By Gen-10+ the system runs on its own.
- **Identity**: The original's influence fades — both aesthetically and financially. Echoes of the original, not the original itself.

The "memecoin zone" (Gen-10+) is entirely self-sustaining. Value flows between recent participants. The founders had their era. The system moved on.

---

## Does Ponzinomics Cheapen the Art?

**The synthesis:** The art and the economics are inseparable. The degradation curve and the revenue curve are two sides of the same system. Visual fidelity decreases as you go deeper, economic activity increases. The tension between "the copy is worse" and "the copy generates income" IS the statement.

The question isn't whether ponzinomics cheapens the art — it's whether the art is ABOUT the ponzinomics. If yes, then making the economics explicit and visible (via the Dendrite, via the revenue splits) elevates both.

---

## Implementation Notes (for when we build this)

```solidity
// Fixed tiers in basis points (100 = 1%)
uint16[7] TIERS = [200, 400, 600, 800, 1000, 1200, 1500]; // 2%, 4%, 6%, 8%, 10%, 12%, 15%
uint16 PLATFORM_BPS = 300; // 3%

function _distributePayment(uint256 childTokenId, uint256 amount) internal {
    // 1. Platform cut
    uint256 platformShare = amount * PLATFORM_BPS / 10000;
    payable(platformAddress).call{value: platformShare}("");
    uint256 remaining = amount - platformShare;

    // 2. Walk up to 7 ancestors
    uint256 current = tokens[childTokenId].parentId;
    uint256 ancestorCount = 0;
    uint256 distributed = 0;

    for (uint256 i = 0; i < 7 && current != 0; i++) {
        uint256 share = amount * TIERS[i] / 10000;
        payable(ownerOf(current)).call{value: share}("");
        distributed += share;
        current = tokens[current].parentId;
        ancestorCount++;
    }

    // 3. Remainder split evenly among those same ancestors
    uint256 remainder = remaining - distributed;
    if (ancestorCount > 0 && remainder > 0) {
        uint256 perAncestor = remainder / ancestorCount;
        current = tokens[childTokenId].parentId;
        for (uint256 i = 0; i < ancestorCount; i++) {
            payable(ownerOf(current)).call{value: perAncestor}("");
            current = tokens[current].parentId;
        }
    }
}

// Gas cost: 7 × (SLOAD + ETH transfer) × 2 passes ≈ 50-70K extra gas
// Bounded, predictable, no unbounded loops
```

---

## Decisions Made

- [x] Sliding 7-level window — ancestors beyond 7 levels earn nothing
- [x] Platform fee: 3% fixed
- [x] Depth rewarded: 2% parent → 15% highest ancestor in window
- [x] Remainder split evenly among existing ancestors in window
- [x] Gen-0 falls out of window at Gen-8 — system becomes self-sustaining

## Decisions Still Needed

- [ ] Should the platform fee be configurable by admin?
- [ ] Should Gen-0 holders be able to set a "minimum replication price" for their lineage?
- [ ] Should the tier percentages be upgradeable or immutable at deploy?
- [ ] Dust handling: what happens to wei remainders from integer division?
- [ ] Should there be a "treasury" address that collects dust/remainders?
