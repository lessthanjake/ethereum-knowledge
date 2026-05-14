# Foundry Cheatsheet

## Installation

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

Three binaries: `cast` (read/write chain), `forge` (compile/test/deploy), `anvil` (local testnet)

## cast — CLI Contract Interaction

### Read contract state
```bash
cast call --rpc-url $RPC $CONTRACT "name()(string)"
cast call --rpc-url $RPC $CONTRACT "balanceOf(address)(uint256)" $ADDR
cast call --rpc-url $RPC $CONTRACT "tokens(uint256)(uint32,uint8,uint8,bool,uint80,uint128)" 1
```

### Send transactions
```bash
cast send --rpc-url $RPC --private-key $KEY $CONTRACT "mint()" --value 0.01ether
cast send --rpc-url $RPC --private-key $KEY $CONTRACT "transfer(address,uint256)" $TO 1000
```

### Utility
```bash
cast sig "transfer(address,uint256)"          # get function selector
cast resolve-name --rpc-url $RPC "vitalik.eth" # ENS lookup
cast balance --rpc-url $RPC $ADDR --ether      # check balance
cast block-number --rpc-url $RPC               # current block
cast codesize --rpc-url $RPC $CONTRACT         # contract size
cast lookup-address --rpc-url $RPC $ADDR       # reverse ENS
```

## forge — Compile, Test, Deploy

### Project setup
```bash
forge init my-project --no-git
forge install OpenZeppelin/openzeppelin-contracts --no-git
```

### foundry.toml
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc = "0.8.26"
optimizer = true
optimizer_runs = 200
via_ir = true  # needed for complex contracts (stack too deep)

remappings = [
    "@openzeppelin/contracts/=lib/openzeppelin-contracts/contracts/",
]

fs_permissions = [{ access = "read", path = "art/" }]  # for vm.readFileBinary

[profile.default.fuzz]
runs = 256
```

### Testing
```bash
forge test                    # run all tests
forge test -vvv               # verbose with traces
forge test --match-test "name" # run specific test
forge test --gas-report       # show gas per function
```

### Deployment
```bash
# Single contract
forge create --rpc-url $RPC --private-key $KEY --broadcast \
  src/MyContract.sol:MyContract --constructor-args $ARG1 $ARG2

# Via script (recommended for multi-contract deploys)
forge script script/Deploy.s.sol --rpc-url $RPC --private-key $KEY --broadcast -vv
```

## anvil — Local Testnet

```bash
anvil                                          # default (port 8545)
anvil --port 8546                              # custom port
anvil --fork-url $RPC                          # fork mainnet state
anvil --fork-url $RPC --no-rate-limit          # fork without throttling
anvil --gas-limit 300000000                    # high gas for heavy compute
```

Default accounts: 10 pre-funded with 10,000 ETH each.
First account key: `0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80`

## Common Patterns

### Read contract verified source from Sourcify
```bash
curl -s "https://sourcify.dev/server/files/any/1/$CONTRACT_ADDR" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for f in data.get('files', []):
    if f['name'].endswith('.sol'):
        print(f['content'])
"
```

### Batch read with parallel cast calls
```python
import subprocess, concurrent.futures

def check(token_id):
    r = subprocess.run(
        ["cast", "call", "--rpc-url", RPC, CONTRACT, "ownerOf(uint256)(address)", str(token_id)],
        capture_output=True, text=True, timeout=10
    )
    return (token_id, r.stdout.strip())

with concurrent.futures.ThreadPoolExecutor(max_workers=30) as pool:
    results = list(pool.map(check, range(1, 10001)))
```

### Deploy + seed in one flow
```solidity
// script/Deploy.s.sol
contract DeployScript is Script {
    function run() external {
        vm.startBroadcast();
        MyContract c = new MyContract();
        c.initialize(args);
        vm.stopBroadcast();
    }
}
```

## RPC Endpoints (Free, No API Key)

From chainlist.org/chain/1:
- `https://ethereum-rpc.publicnode.com`
- `https://eth.llamarpc.com`
- `https://1rpc.io/eth`
- `https://mainnet.gateway.tenderly.co` (rate-limits aggressively)

Always use a fallback list — no single free RPC is reliable for heavy use.

## Sepolia Testnet

- Chain ID: 11155111
- RPC: `https://eth-sepolia.g.alchemy.com/v2/{KEY}` or public RPCs
- Faucet: Google Cloud Sepolia faucet, Alchemy faucet
- Explorer: `https://sepolia.etherscan.io`
