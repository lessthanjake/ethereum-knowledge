# EVM Design Space: Thinking in Smart Contracts

This document exists to help you design brilliant, novel smart contract systems on the EVM. Not to list what's possible -- to change how you think about what's possible.

The best onchain work treats the blockchain not as infrastructure but as medium. Not as a database but as a clock, a factory, a stage, a game board, a social experiment. The constraints of the EVM -- gas costs, 12-second blocks, permanent storage, atomic transactions, public state -- aren't limitations. They're the material.

Read this, then forget the categories. The goal is to internalize the vocabulary deeply enough that you can combine it in ways nobody has.

---

## Part I: The Creative Mindset

### See the machine for what it is

The EVM is a global, permissionless state machine with:

- **A heartbeat**: a new block every ~12 seconds, forever. Each block carries unique data (number, timestamp, hash, randomness, gas price, proposer). This isn't metadata -- it's a clock, an entropy source, and a rhythm.
- **Permanent memory**: once written, state persists until overwritten. On a network designed to run indefinitely, "permanent" actually means something.
- **Native money**: ETH flows through every transaction. Value isn't bolted on -- it's woven into the execution environment. Every function call can carry, require, or distribute money.
- **Cryptographic identity**: every participant has an address. Every action is attributable. Privacy is the exception, not the default.
- **Atomic execution**: everything in a transaction either happens completely or not at all. You can bundle arbitrarily complex multi-step operations into a single indivisible moment.
- **Radical transparency**: all state is public. All code is auditable. All history is permanent. There are no secrets on the base layer.
- **Permissionless composability**: any contract can read from, call, or build on any other contract. The entire ecosystem is one shared computing environment.

Stop thinking about what the EVM *can't* do. Start thinking about what only the EVM *can* do:

- Run autonomous processes that no one can stop
- Make commitments that no one can break
- Create economic systems that enforce themselves
- Produce outputs that change with every heartbeat of a global network
- Let strangers coordinate without trusting each other
- Make scarcity, time, identity, and money programmable at the instruction level

### The questions that lead to great work

Don't start with "what token standard should I use." Start with:

- **What does this system do when nobody's watching?** Does it keep running? Does it decay? Does it wait? The answer shapes everything.
- **What can only happen once?** Irreversibility is the most powerful primitive. A burn, a settlement, a lock, a vote -- one-shot actions create meaning because they can't be undone.
- **What do participants actually decide?** Not "what can they do" but "what choice are they really making?" The best systems give people a single, weighty decision under interesting constraints.
- **Where does scarcity come from?** Fixed supply is lazy. Scarcity that emerges from behavior -- from what people choose to do or not do -- is alive.
- **What would Warhol do with a smart contract?** Seriously. What would Duchamp do? What would John Cage do? What would a game theorist do? What would a biologist do? The best onchain work borrows frameworks from outside crypto.
- **What happens over five years?** Over fifty? The chain doesn't stop. Design for deep time.
- **What does the contract know that nobody else does?** It knows its own state, the current block, every past interaction, every holder's balance. What emerges from that knowledge?
- **What tension does this create?** Between individual and collective. Between permanence and change. Between scarcity and abundance. Between control and chaos. Tension is what makes people care.

### Inversion as a design method

The most interesting onchain systems often start by inverting a default assumption:

| Default assumption | Inversion |
|---|---|
| Art is a finished object | Art is a running process; objects are extracted from it |
| Supply is set by the creator | Supply emerges from participant behavior |
| Minting creates something | Burning creates something |
| Scarcity is imposed | Scarcity is earned through collective action |
| The artist controls the output | The artist writes rules; the system and participants produce the output |
| Value comes from rarity | Value comes from the decision to choose this moment over all others |
| Tokens are static | Tokens change with every block, forever, until someone stops them |
| Price is set by the market | Price is a record of cumulative attention |
| Metadata describes the token | Metadata is computed live from onchain state |
| A collection is a set of objects | A collection is an ongoing performance |
| Trading is external to the artwork | Trading literally redraws the artwork |
| Creator allocations are claimed | Creator allocations are systematically destroyed as a performance |
| Coins are traded | Coins consume themselves through trading |
| Ownership means having something | Ownership means being the one who stopped the machine |
| An auction determines a winner | An auction calibrates a system's permanent parameters |

Try this: take any assumption about how tokens, NFTs, DAOs, or DeFi "should" work. Invert it. Ask what system would make the inversion feel inevitable.

### The blockchain as medium, not storage

Storage is putting a JPEG onchain. Medium is using the chain's properties as creative material:

- **Blocks as frames**: each block is a discrete moment. A contract that renders differently every block is a film projector running at one frame per 12 seconds, forever.
- **Gas as economic texture**: the cost of interaction fluctuates with network demand. A system that pegs its price to gas cost makes the Ethereum network's load a visible part of the work.
- **Addresses as pigment**: wallet addresses are 160-bit numbers. They can be decomposed into colors, coordinates, parameters. Your address literally determines what you see.
- **Transactions as brushstrokes**: every buy, sell, mint, burn, and transfer can modify the state of a visual, musical, or textual output. The market paints the picture.
- **Permanence as material**: "this can never be changed" is not a technical detail. It's the artistic statement. A choice recorded permanently on a network designed to run forever means something different than a choice recorded in a database.
- **Liveness as material**: the contract is always running. It doesn't sleep. It renders a new state with every block whether anyone looks or not. The question isn't "is it on" but "is anyone watching."
- **Money as material**: the fact that minting costs real money, that settling has economic consequences, that editions generate revenue for the settler -- these aren't business model details. They're part of the composition. Financial risk is an aesthetic experience.
- **Collective behavior as material**: the pattern of who mints, who burns, who settles, who waits, who never acts -- this becomes the actual content of the work over time.

### Constraints are the material, not the enemy

A sonnet has 14 lines. A haiku has 17 syllables. These constraints don't limit poetry -- they generate it. The EVM's constraints work the same way:

- **Gas limits**: you can't do everything in one transaction. This forces elegance. The most beautiful onchain systems do the minimum storage and compute the rest on demand. A 32-byte seed that produces infinite visual output is more interesting than a stored JPEG not because it's cheaper, but because the constraint reveals the relationship between compression and expression.
- **24KB contract size limit**: your entire system's logic must fit. This forces modularity -- splitting into token, renderer, auction, editions contracts. But the split itself becomes a design decision. What deserves its own contract? What's permanent and what's swappable?
- **12-second blocks**: you can't go faster than the chain. But this rhythm is a gift. It's a shared global clock that every participant and every contract synchronizes to. Your system has a built-in metronome.
- **256 block hash lookback**: you can only see ~51 minutes into the past via block hashes. This creates a natural horizon. History beyond that window must be stored explicitly or lost. The tension between memory and forgetting is built into the architecture.
- **Public state**: there are no secrets. Everyone can see everything. This means you can't hide information, but it also means any contract can read any other contract's state. Total transparency as creative material.
- **Immutability**: deployed code can't change (unless you've designed for upgradeability). This is terrifying and liberating. Once you ship it, the rules are physics. No patches, no hotfixes, no "we'll change that later." The system is what it is.

When you're designing, don't work around constraints. Lean into them. Ask: what can I make that's only possible *because* of this limitation?

### Steal from everywhere

The best onchain concepts don't come from studying other onchain concepts. They come from importing mental models from other fields and discovering that the EVM already has the primitives to express them.

**From biology**:
- *Evolution*: factory contracts that deploy variations. Selection pressure through participation. The fittest survive (get settled, get minted, get used). The rest fade.
- *Symbiosis*: contracts that feed on each other's state. One contract's output is another's input. Mutualism, parasitism, commensalism -- all implementable.
- *Cellular automata*: simple rules producing complex emergent behavior. A grid of tokens where each token's state is determined by its neighbors' states.
- *Decay and renewal*: tokens that rot without attention. Systems that compost old state into fuel for new growth.

**From music**:
- *John Cage's chance operations*: use block data as the I Ching. Let the chain make compositional decisions the artist refuses to make.
- *Generative music (Brian Eno)*: simple rules that produce infinite non-repeating output. A contract that generates music from block entropy -- never the same piece twice, but always recognizably from the same system.
- *Call and response*: one participant's action becomes the prompt for another's. The system is a conversation.
- *Silence as music*: the blocks where nothing happens are part of the composition.

**From conceptual art**:
- *Sol LeWitt's wall drawings*: the artist writes instructions, others execute them. The instructions are the art, not the result. A smart contract *is* a set of instructions that others execute.
- *Duchamp's readymades*: declaring something art by framing it differently. What if you declared an existing contract an artwork? What if your contract's only function was to point at another contract and say "look at this"?
- *Yoko Ono's instruction pieces*: "Light a match and watch till it goes out." What's the smart contract equivalent? "Deploy a token and watch it burn itself."

**From game theory**:
- *Prisoner's dilemma*: settle now (guaranteed but potentially suboptimal) vs. wait (risky but potentially better). Every system with irreversible choice contains this.
- *Schelling points*: coordination without communication. If everyone has to choose independently, where do they converge? The interesting numbers (block 20,000,000), the obvious visual states, the culturally significant moments.
- *Mechanism design*: you're not just building a system, you're designing the incentives that shape behavior within it. The rules create the game. The game creates the culture.

**From physics**:
- *Entropy*: systems tend toward disorder. What if a token's visual state followed the second law -- becoming more chaotic with each block, unless someone pays to restore order?
- *Quantum superposition*: the token is in all states until observed (settled). The act of observation (settlement) collapses the wave function.
- *Conservation laws*: value can't be created or destroyed, only transformed. A burn here is a mint there. A fee here is a reward there. Trace where the value flows.

**From economics**:
- *Tragedy of the commons*: a shared resource that individuals have incentive to deplete. What if the artwork was the commons?
- *Veblen goods*: things that become more desirable as they become more expensive. The escalating mint price isn't a bug -- it's a status signal.
- *Keynesian beauty contest*: you're not choosing what you like, you're choosing what you think others will like. Every settlement in a collection with editions has this dynamic.

**From literature**:
- *Borges' Library of Babel*: a space containing every possible book. A generative system containing every possible output. The library is complete; the question is which books get read (settled, minted, chosen).
- *OuLiPo constrained writing*: Perec wrote a novel without the letter 'e'. What's the equivalent constraint for a smart contract? A collection generated from a single opcode? An artwork that can only use 3 colors? Constraints breed invention.
- *Choose your own adventure*: branching narratives where the reader's choice determines the story. Each token is a different path through the same system.

The point isn't to make "biology-themed NFTs" or "music on the blockchain." The point is to think in frameworks that reveal possibilities the EVM already supports but that nobody has thought to use that way.

### The psychology of participation

A technically brilliant system that nobody wants to interact with is an empty room. The best onchain work creates genuine *desire* -- to participate, to choose, to hold, to burn, to wait, to watch.

**What makes people care**:
- *Skin in the game*: real money at stake. Not "you might lose your 0.01 ETH" but "this choice is irreversible and economically meaningful." When settling costs something, the settlement means something.
- *Scarcity of attention, not objects*: FOMO isn't about missing a token. It's about missing a *moment*. A 69-minute mint window isn't scarce supply -- it's scarce time. You had to be there.
- *The weight of irreversibility*: when you can only settle once, you watch longer. You care more. You develop a relationship with your token's stream. The constraint creates emotional investment.
- *Identity expression*: your settled frame says something about you. Your collection of burns says something about you. Onchain choices are public and permanent -- they become part of your identity.
- *Collective authorship*: being part of something bigger. The collection's character emerges from everyone's choices. Your settlement isn't just yours -- it's a contribution to a shared archive.
- *Discovery and surprise*: the system does something unexpected. A new block produces an output nobody anticipated. A cascade triggers a consequence nobody foresaw. Delight is underrated in smart contract design.
- *Status and signaling*: early participation, rare choices, expensive burns. These aren't shallow -- they're honest signals of commitment that the chain makes verifiable.
- *The feeling of stopping a machine*: there's something visceral about being the one who says "this is the frame." You didn't create it, but you chose it. That choice is yours forever.

**What kills engagement**:
- Complexity that doesn't serve the core tension
- Too many choices (decision fatigue is real)
- Reversible actions masquerading as meaningful
- Systems where the optimal strategy is obvious
- Mechanics that reward bots over humans
- No payoff for attention and patience

### Anti-patterns: what makes onchain work boring

- **"It's an NFT but..."**: if you're starting with "it's like a regular NFT but with one twist," you're decorating, not designing. Start from the constraint, not the format.
- **Complexity for its own sake**: if you can't explain why a mechanic exists in terms of the core tension, remove it. The best systems are simple rules with complex emergent behavior.
- **Imported metaphors that don't use the medium**: calling something a "gallery" or "museum" onchain without using any property of the chain (permanence, liveness, programmable money, composability) is just a website with extra steps.
- **Fixed supply as the only interesting property**: "there are only 100" is not a design. It's a number.
- **Ignoring time**: most collections exist in a single moment (mint) and then freeze. The chain keeps going. What does your system do at block 30,000,000?
- **Royalty-dependent models**: building a system whose only value accrual is secondary sale royalties is building on sand. The interesting economic designs are embedded in the contract's core mechanics.
- **Forgetting that participants are humans**: bots will find optimal strategies. Humans have feelings, taste, patience, spite, loyalty, FOMO, curiosity. Design for the humans.

---

## Part II: The Vocabulary

Everything below is a tool. Tools are boring by themselves. The magic is in combination.

### Tokens: What Can Exist

**Fungible (ERC-20)**: interchangeable units. Not just "coins" -- think of them as shares in a system, votes in a process, fuel for a machine, material to be consumed.

**Non-fungible (ERC-721)**: unique items with individual identity. Not just "digital art" -- think of them as machines that run, records of decisions, keys to experiences, nodes in a network, vessels that accumulate history.

**Multi-token (ERC-1155)**: both fungible and non-fungible in one contract. Editions, variants, resource systems, layered collections.

**Soulbound (ERC-5192)**: non-transferable. Bound to an address permanently. Credentials, reputation, proof of participation, identity.

**Token-bound accounts (ERC-6551)**: NFTs that own other assets. A token that has its own wallet, can hold tokens, can interact with contracts. Tokens as agents.

**Tokenized vaults (ERC-4626)**: standardized yield-bearing wrappers. Deposit X, receive shares that appreciate. Not just for DeFi -- any system where participation accumulates value.

### State: What Can Change

Every interesting system is a state machine. The art is in choosing which states exist and which transitions are allowed.

**Things that can be stored**: numbers, booleans, addresses, bytes, arrays, mappings (key-value lookups, arbitrarily nested). All permanent unless overwritten. All public.

**Things that don't need to be stored**: anything derivable from block data + stored seeds. A generative system can store a 32-byte seed at mint and compute infinite visual outputs from it by mixing in the current block number, hash, or timestamp. The output exists only when queried -- it lives in the computation, not in storage.

**State transitions worth thinking about**:
- One-way (irreversible): mint to settled. unsettled to burned. open to locked. These create meaning.
- Cascading: one action triggers a chain. A settlement opens a mint window, adjusts the price, creates an edition window, updates global counters. A single human choice ripples through the system.
- Accumulative: each action adds to a history. The history *is* the content.
- Conditional: transition only allowed when X. The conditions shape behavior.
- Cyclical: the system breathes. Phases rotate. Rules change with the season.

### Time: What Keeps Moving

**Block number** as an epoch counter. **Block timestamp** as a clock. **Block hash / prevrandao** as per-block entropy. These are free inputs that change every ~12 seconds.

**Duration patterns**: fixed windows (available for N blocks), rolling windows (resets on activity), cooldowns (wait N blocks between actions), decay (value decreases over time), vesting (value releases gradually).

**Liveness patterns**: the system needs participation to stay alive. No one settles, no new mint windows open. No one bids, the auction stalls. Dead man's switches. Heartbeat requirements. The system *depends* on humans to keep going.

**Lazy evaluation**: don't compute until someone asks. When they ask, calculate everything that happened since the last update. Time passes silently; interaction catches up.

### Money: What Flows

**Pricing**: fixed, linear escalation, exponential/multiplicative (1.05x per mint), per-address escalation (your Nth mint costs more than your first), bonding curves (price = f(supply)), Dutch auction (starts high, decays), VRGDA (targets an issuance schedule), gas-pegged (price tracks network cost), oracle-based.

**Distribution**: direct payment, pull pattern (recipients withdraw), streaming (continuous flow), splits (automatic division), escrow (held until conditions met), revenue share (proportional to holdings), refund mechanics.

**Burning**: holder burn (voluntary), protocol burn (automatic), burn-to-mint (transformation), burn-to-reveal, burn-to-earn. Deflationary pressure. Fee burning. Recursive self-consumption.

**Staking**: time-locked, liquid (receipt token), conviction (weight grows with duration), ragequit (exit with your share), slashing (penalty for bad behavior).

### Access: Who Can Act

**Static**: Merkle allowlists, signature-based approvals, role-based permissions.

**Dynamic**: token-gated (must hold X), balance-gated (must hold N of X), history-gated (must have done Y), time-gated (only during window Z), state-gated (only when contract is in phase W), payment-gated (costs money to access).

**Privacy-preserving**: commit-reveal (submit hash, reveal later -- prevents front-running), ZK-proof gating (prove a condition without revealing data).

**Account abstraction (ERC-4337)**: smart contract wallets with custom validation. Session keys, social recovery, gasless interactions via paymasters.

### Interaction: What Humans Do

**Individual**: mint, burn, settle/lock/freeze, claim, stake, vote, bid, trigger/execute.

**Multi-party**: auctions (English, Dutch, sealed-bid, Vickrey), coordination games, threshold triggers (action unlocks when enough participate), sequential dependencies (B can only act after A).

**MEV awareness**: public mempools mean transactions can be front-run. Commit-reveal, batch auctions, private submission, and MEV-Share are countermeasures. Ordering within a block is a design constraint.

### Output: What the Contract Produces

**Onchain rendering**: SVG generation, HTML/JS via data URIs, ASCII/Unicode art, base64-encoded images. Fully self-contained, no external dependencies.

**Dynamic metadata**: tokenURI returns different content based on current contract state. The NFT's image, name, description, attributes change over time or in response to events.

**Layered seed systems**: collection-wide seed (shared character) + token-specific seed (individual identity) + block-derived seed (temporal variation). Three layers of determinism producing infinite variety within coherent constraints.

**Renderer contracts**: separate the rendering logic from the token contract. The renderer can be upgraded, swapped, or extended without touching ownership or state.

### Composition: What Connects

**Contract-to-contract**: any contract can call any other. Read state, trigger actions, send value. Delegate calls execute foreign code in your own context (proxies, upgrades). Callbacks enable hooks and plugins.

**Protocol integration**: AMMs (Uniswap, Curve), lending (Aave, Compound), oracles (Chainlink, Pyth), NFT marketplaces (Seaport), name services (ENS), attestations (EAS), creator coins (Zora).

**Multi-contract architectures**: factory pattern (one contract deploys many), proxy pattern (upgradeable logic), diamond pattern (modular facets), hub-and-spoke (coordinator + peripherals), token + renderer + auction + editions as separate concerns.

### Randomness: What Surprises

**PREVRANDAO**: beacon chain randomness per block. Free but manipulable by proposers.

**Chainlink VRF**: provably fair randomness via oracle. Gold standard for high stakes.

**Commit-reveal**: participants contribute randomness. Combined values are fair if at least one participant is honest.

**Deterministic PRNG**: hash a seed with variable inputs. `keccak256(seed, blockNumber, tokenId)` gives you a unique, reproducible value for every combination. Not "random" -- deterministically unpredictable.

---

## Part III: Thinking in Systems

### The patterns nobody's named yet

The real frontier isn't in any single mechanic. It's in the spaces between them. Here are frames for thinking about novel combinations:

**The system that observes itself**: a contract that reads its own history -- past transactions, holder behavior, price movements, settlement patterns -- and uses that as input to its generative process. The output is a portrait of the system's own life.

**The system that negotiates with its participants**: the contract has a "desire" (encoded as an optimization function). Participants have desires (encoded as economic incentives). The system adjusts its parameters to balance these tensions. Not a DAO -- an autonomous agent that bargains.

**The system that teaches itself to die**: a contract with a built-in sunset, but the sunset is participation-dependent. If activity drops below a threshold, the system starts winding down. If it revives, the countdown resets. A living thing that needs attention to survive.

**The system that makes copies of itself**: a factory contract that deploys variations of itself based on interaction patterns. Each child contract inherits traits from its parent's state. Artificial selection through collective behavior.

**The system where destruction is creation**: every burn, every trade, every gas expenditure leaves a visible mark. The more the system is used, the more it transforms. High activity doesn't mean growth -- it means metamorphosis. The coin erases its own artwork through speculation. Extensions are minted by burning the coin. Creation and destruction are the same act.

**The system that distributes refusal**: instead of claiming an allocation, systematically reject it in a publicly visible way. Turn the act of not-taking into a performance. Auction off the right to execute each rejection. The artifact is proof that value was intentionally destroyed.

**The system where presence is the medium**: deposit value to be "here." Withdraw to leave. The artwork visualizes who is present and how much they've committed. The image is a map of attention and stake.

**The system that makes the invisible visible**: take something that exists but isn't seen -- gas costs, MEV extraction, block proposer identity, mempool activity, network congestion -- and render it. Make the infrastructure the subject.

**The system where every participant is both audience and author**: the rules are fixed. The choices are individual. The aggregate pattern of choices is the artwork. No one controls the whole, but everyone contributes. The collection's character emerges from the intersection of individual taste and systemic constraint.

**The system that rewards patience over speed**: in a world of instant transactions and MEV bots, design for slow. Conviction staking where power grows over months. Outputs that only become beautiful after years of block data accumulation. Decisions that take effect after a delay. Make waiting the optimal strategy.

**The system that remembers everything**: every interaction is recorded and affects future behavior. The contract treats its transaction history as a genome. Early choices constrain later possibilities. The system's character is the sediment of every decision ever made within it. At block 100 it's a blank canvas. At block 10,000,000 it's a fossil record.

**The system that only exists in the gaps**: the contract does nothing when called directly. It only activates as a side effect of other contracts' activity. It listens to Uniswap swaps, monitors ENS registrations, watches for specific events on other contracts, and renders those activities as its own output. Parasitic art. The host doesn't know it's being observed.

**The system that plays against its participants**: the contract has an explicit goal that conflicts with participant incentives. Participants try to extract value; the contract tries to preserve it (or vice versa). The game is visible, the rules are fair, and the outcome is genuinely uncertain. Not adversarial by accident -- adversarial by design.

**The system where the medium is the message**: the contract's source code is poetry. The function names tell a story. The variable names are a manifesto. The bytecode, when rendered as an image, forms a picture. The gas costs of different actions encode a value system. Every technical decision is simultaneously an artistic one. There is no separation between the mechanism and the meaning.

**The system that builds consensus on beauty**: participants vote not on governance proposals but on aesthetic questions. Which frame is beautiful? Which output is ugly? The votes don't just record opinion -- they alter the generative parameters. The system literally evolves toward what its participants find beautiful. Or, if they disagree, it fractures into competing aesthetic lineages.

**The system where provenance is the artwork**: the token looks different depending on who held it before you. Each transfer leaves a visible mark. A token that's been traded 100 times looks completely different from one that's been held since mint. The image is a geological record of attention, speculation, and loyalty.

### The contract as character

A contract is not a tool. It's an entity with behavior, boundaries, and something resembling personality. The most compelling systems feel like they have agency -- even though every action is deterministic and every rule is visible.

Think about your contract the way a novelist thinks about a character:

- **What does it want?** Not literally, but functionally. A system that pegs its price to gas cost "wants" to reflect network reality. A system that opens mint windows only after settlements "wants" to be fed. A system that burns itself through trading "wants" to disappear. This framing helps you find the system's voice.
- **What are its moods?** A contract's behavior changes based on state. When the mint window is open, it's generous. When it's closed, it's withholding. When the price is high, it's exclusive. When supply is low, it's precious. These aren't human emotions, but they create an emotional experience for participants.
- **What's its relationship to participants?** Is it a collaborator? An adversary? An indifferent machine? A generous host? A dying animal? The answer shapes every design decision.
- **What's its life story?** It's deployed (born), calibrated (childhood), enters its first mint window (coming of age), accumulates settlements (maturity), and either keeps growing or falls silent (old age or eternity). What arc does it follow?
- **What's its body?** The visual output, the metadata, the state -- this is how the contract manifests in the world. A contract with rich visual output and minimal state is all surface. A contract with deep state and no visual output is all skeleton. The interesting ones have both.

This isn't anthropomorphism for its own sake. It's a design heuristic. If you can describe your contract as a character in one paragraph, the system has coherence. If you can't, it's probably a collection of mechanics without a soul.

### What the chain knows that you can use

Things that are available to any contract, right now, for free or cheap:

- Current block number, timestamp, hash, basefee, prevrandao, coinbase
- Any contract's code, storage, and balance
- Any token's holders, balances, approvals, and transfer history (via events or direct reads)
- ENS names and their records
- Uniswap pool reserves and price data
- Aave/Compound interest rates and utilization
- Attestations from EAS
- The contract's own entire history of interactions

Any of these can be an input to a generative system, a gating condition, a pricing function, or a state transition trigger.

### Combining primitives: a framework

When designing a system, define these five things:

1. **The loop**: what happens continuously without intervention? (block-reactive rendering, token emission, decay, accumulation)
2. **The intervention**: what can a participant do exactly once (or rarely) that changes the system? (settle, burn, calibrate, vote, lock)
3. **The cascade**: what does that intervention trigger? (new windows, price changes, derivative creation, state transitions)
4. **The record**: what permanent trace does each action leave? (settled frames, burned tokens, onchain history, accumulated metadata)
5. **The emergence**: what pattern appears over time that nobody designed? (the collection's aesthetic character, the price curve as attention record, the archive as fossil record of collective taste)

If you can answer all five, you have a system. If the answers surprise you, you have a good one.

---

## Part IV: The Raw Material (Reference)

### EVM Opcodes That Matter for Design

| Opcode | What it gives you |
|--------|-------------------|
| SSTORE/SLOAD | Permanent state. The backbone of everything. |
| TSTORE/TLOAD | Transaction-scoped state. Flags and locks that vanish after the tx. |
| KECCAK256 | Hashing. Randomness generation, commitments, Merkle proofs, seed mixing. |
| CALL | Talk to any other contract. Composability starts here. |
| DELEGATECALL | Execute someone else's code in your context. Proxies, upgrades, plugins. |
| STATICCALL | Read-only external calls. Safe state reads. |
| CREATE/CREATE2 | Deploy contracts from contracts. Factories, deterministic addressing. |
| PREVRANDAO | Per-block randomness from the beacon chain. |
| BASEFEE | Current gas price. Network load as a visible input. |
| NUMBER/TIMESTAMP | The chain's clock. |
| COINBASE | Who proposed this block. |
| SELFBALANCE | How much ETH the contract holds. |
| LOG0-LOG4 | Events. The bridge between onchain and offchain. |
| REVERT | Atomic rejection. If any condition fails, nothing happened. |
| CODECOPY/EXTCODECOPY | Read bytecode. Contracts that inspect themselves or others. |
| MCOPY | Efficient memory operations for complex computation. |

### Token Standards Quick Reference

| Standard | Core idea | Creative use |
|----------|-----------|-------------|
| ERC-20 | Fungible units | Fuel, votes, material to consume, self-destructing coins |
| ERC-721 | Unique items | Machines that run, records of moments, keys, vessels |
| ERC-1155 | Multi-token | Editions, variants, layered collections, resource systems |
| ERC-4626 | Yield-bearing vault | Any system where participation accumulates value |
| ERC-5192 | Soulbound | Permanent credentials, proof of participation |
| ERC-6551 | Token-bound accounts | Tokens that own things, tokens as autonomous agents |
| ERC-2981 | Royalty info | Revenue flows on secondary sales |
| ERC-7572 | Contract metadata | Contracts that describe themselves |

### Precompiles

Elliptic curve operations (signatures, pairings), SHA-256, RIPEMD-160, modular exponentiation, Blake2 compression, KZG point evaluation. Available for complex cryptographic operations at reduced gas cost.

### L2 Considerations

L2s (Arbitrum, Optimism, Base, zkSync, etc.) offer cheap gas and high throughput. This unlocks: frequent state updates, micro-transactions, real-time interaction, complex onchain computation that would be prohibitive on L1. The creative tradeoff: less cultural weight than mainnet Ethereum, but vastly more room to experiment.

---

## Part V: Prompts for Ideation

Use these to generate concepts. Don't just combine randomly -- feel for the tension, the surprise, the thing that makes you say "wait, you can do that?"

### The meta-prompt

> Design a smart contract system that treats [EVM property] as [non-obvious metaphor]. The system should create tension between [force A] and [force B]. Participants make exactly one meaningful choice: [what]. The consequence cascades into [what]. Over time, the system produces [emergent property] that nobody designed.

### Starter provocations

- What if a token's image was a portrait of everyone who ever held it?
- What if minting required destroying something from a completely different project?
- What if the price of participation was literally the cost of the computation itself -- nothing more, nothing less?
- What if a DAO's voting power was determined by how long you'd been silent, not how much you hold?
- What if an NFT collection could only grow when it was also shrinking?
- What if the contract's code was the artwork, and every upgrade was a new edition?
- What if you could mint a token that represents a bet against the collection's success?
- What if a generative system used MEV activity as its entropy source -- the art of extraction rendered as literal art?
- What if settling a token didn't freeze it but split it into two tokens, each with half the original's parameter space?
- What if a smart contract ran an art residency -- selecting, funding, and exhibiting other contracts?
- What if a token's rarity was determined by how boring its transaction history is?
- What if a collection's metadata was stored across 1000 different contracts, each holding one pixel, and reassembly required collective action?
- What if ownership decayed -- you had to periodically re-commit to holding a token, or it returned to a public pool?
- What if every contract on Ethereum was secretly part of the same artwork, and you just had to find the right way to read it?
- What if the contract's source code was a novel, and each function call read the next chapter aloud?
- What if a token got more beautiful the longer you held it, but uglier the moment you tried to sell it?
- What if minting was free but settling cost your entire ETH balance, and the only way to get it back was if someone else settled after you?
- What if the artwork was a clock that ran for exactly 100 years, and each second was a unique generative frame that could be claimed by exactly one person?
- What if the system was a Prisoner's Dilemma where cooperating meant not settling, and defecting meant settling, and the collective payoff depended on how many people resisted the urge to lock their frame?
- What if a contract read the Ethereum mempool's failed transactions and turned them into art -- a gallery of intentions that never materialized?
- What if owning the token obligated you to something -- a periodic payment, a creative contribution, a public statement -- and failure to comply burned it?

### The combination matrix

Pick one from each column. Then ask yourself: what's the tension? What's the one choice? What emerges over time?

**Mechanic**: burn-to-mint | block-reactive generation | bonding curve | irreversible settlement | participation-gated supply | time decay | streaming payment | token-bound accounts | commit-reveal | soulbound credentials | recursive fee burning | gas-pegged pricing | lazy evaluation | factory deployment | oracle-reactive state | quadratic voting | flash loan composability | multi-seed determinism | cross-contract state reading | delegated execution

**Structure**: process + archive | self-consuming loop | cascading state changes | epoch/phase system | networked authorship | progressive decentralization | reputation accumulation | compression pipeline | emergent scarcity | derivative generation | calibration through participation | system self-observation | designed mortality

**Domain**: generative art | prediction markets | social coordination | identity/reputation | DeFi primitives | autonomous worlds | curation/taste-making | knowledge markets | physical-digital bridges | public goods funding | cultural commentary | infrastructure visualization | collective memory | economic experimentation

### After you generate a concept

Pressure-test it with:

1. **Why onchain?** If this could work as a web app with a database, it's not using the medium. What makes it impossible without the EVM?
2. **What's the one-liner?** If you can't explain the core tension in one sentence, it's not clear enough.
3. **What does year 3 look like?** The chain doesn't stop. Does the system get more interesting or less?
4. **Who cares and why?** Not "who would use this" but "who would feel something about this?"
5. **What's the emergent property?** What pattern appears from collective behavior that you didn't explicitly code?

---

*The EVM is a machine that runs forever. The interesting question is never what it can do. It's what it means when someone chooses to stop it, start it, feed it, starve it, or just watch.*
