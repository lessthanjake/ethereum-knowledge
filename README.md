# Ethereum Knowledge Base

A standalone reference for navigating, building on, and interacting with Ethereum. Contract-neutral — patterns and tools that apply to any project.

## Structure

```
guides/                     # Conceptual knowledge
  ethskills-concepts.md     # Mental models: state machines, incentive design
  ethskills-standards.md    # ERC-20, ERC-721, ERC-1155, ERC-4337, EIP-7702
  ethskills-security.md     # Solidity security patterns, auditing checklist
  ethskills-ship.md         # End-to-end deployment workflow
  ethskills-gas.md          # Gas economics, mainnet vs L2 costs
  ethskills-tools.md        # Foundry, Scaffold-ETH, dev tooling
  ethskills-indexing.md     # Events, The Graph, Dune, querying on-chain data
  ethskills-l2s.md          # Layer 2 landscape, bridging, cost comparisons
  ethskills-wallets.md      # Account abstraction, key derivation, multisig
  ethskills-protocol.md     # EIP lifecycle, fork process, governance
  ethskills-building-blocks.md  # DeFi primitives, MEV, composability
  ethskills-addresses.md    # Verified contract addresses across 15+ chains
  EVM-DESIGN-SPACE.md       # Creative framework: contracts as artistic medium

contracts/                  # Reference Solidity code
  examples/                 # Full contract implementations
  interfaces/               # Standard interfaces
    IERC721.sol, IERC165.sol, etc.
  utilities/                # OpenZeppelin utility contracts
    ERC721.sol, Base64.sol, Strings.sol, Math.sol, etc.

patterns/                   # Reusable architecture patterns
  marketplace/
    marketplace-patterns.md      # Three indexing approaches (custom/Convex/direct)
    convex-marketplace-plan.md   # Full Convex real-time marketplace implementation
  on-chain-art/
    on-chain-rendering.md        # Pixel art, BMP-in-SVG, composable references
    pre-mint-properties.md       # Scanning token traits before mint
  revenue/
    generational-revenue-distribution.md  # MLM/sliding window payout models

reference/                  # Quick-reference materials
  rpc_endpoints.md          # Free public RPCs, fallback strategies
  ethereum_resources.md     # Curated learning resources

tooling/                    # Development workflow
  foundry-cheatsheet.md     # cast, forge, anvil commands + patterns
  contract-investigation.md # Playbook for understanding unknown contracts
```

## How to Use

- **Building a new contract?** Start with `guides/ethskills-ship.md` for the workflow, `ethskills-security.md` for patterns to follow.
- **Investigating an existing contract?** Use `tooling/contract-investigation.md` as a step-by-step playbook.
- **Building a marketplace?** See `patterns/marketplace/` for three approaches with full code.
- **Deploying?** `tooling/foundry-cheatsheet.md` has every command you need.
- **On-chain art?** `patterns/on-chain-art/` covers rendering, composability, and degradation.

## Origin

This knowledge was accumulated through hands-on Ethereum development — deploying contracts, reading on-chain state, building frontends, investigating third-party projects. It started embedded in a project-specific repo and was extracted into this standalone reference.
