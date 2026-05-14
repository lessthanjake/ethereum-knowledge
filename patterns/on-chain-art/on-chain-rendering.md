# On-Chain Art Rendering Patterns

## Pixel Art as Byte Arrays

The simplest on-chain art format: a flat byte array where each byte = one pixel's grayscale value (0-255).

```
Grid size = ceil(sqrt(byteLength))
Pixel at (x, y) = artData[y * cols + x]
Color: rgb(v, v, v) for grayscale
       rgb(v, 0, 0) for red mode
       rgb(0, v, 0) for green mode
       rgb(0, 0, v) for blue mode
```

## SVG Rendering (Individual Rects)

Each pixel becomes an SVG rect element. Simple but verbose — O(n) elements for n pixels.

```solidity
function renderSVG(bytes memory art) internal pure returns (string memory) {
    // For each pixel: <rect x="X" y="Y" width="1" height="1" fill="rgb(V,V,V)"/>
    // Wrap in: <svg viewBox="0 0 cols rows" shape-rendering="crispEdges">
}
```

**Limitation**: Memory-intensive for large grids. At 2304 pixels (48x48), this hits EVM memory limits in view calls.

## BMP-in-SVG Rendering (Efficient)

Encode pixels as a BMP image, base64 it, embed in SVG. Constant output size regardless of pixel values.

```solidity
function renderBmpSvg(bytes memory art) internal pure returns (string memory) {
    bytes memory bmp = buildBmp(art, cols, rows);
    return string(abi.encodePacked(
        '<svg xmlns="http://www.w3.org/2000/svg" ',
        'style="image-rendering:pixelated">',
        '<image href="data:image/bmp;base64,', Base64.encode(bmp), '"/>',
        '</svg>'
    ));
}
```

BMP format (8-bit indexed color):
- 14-byte file header
- 40-byte DIB header
- 1024-byte grayscale palette (256 entries x 4 bytes)
- Pixel data (bottom-up scanlines, padded to 4-byte boundaries)

**Used by various on-chain art projects

## Composable Art (Cross-Contract References)

Instead of storing art bytes, store a pointer to another contract and read at render time.

```solidity
struct ArtSource {
    address sourceContract;
    uint256 sourceTokenId;
}

function resolveArt(uint256 tokenId) internal view returns (bytes memory) {
    ArtSource memory src = artSources[tokenId];
    if (src.sourceContract != address(0)) {
        return ISource(src.sourceContract).getData(src.sourceTokenId);
    }
    return artData[tokenId]; // fallback to stored
}
```

**Benefit**: Art provenance is verifiable on-chain. No stored copy needed.
**Cost**: Each render requires a cross-contract call (more gas for view functions).

## On-Chain HTML Size Constraints

When storing HTML/JS in contract storage or calldata:
- **Slot capacity** is measured in SOURCE BYTES, not hex characters
- Hex encoding doubles the size: 1 source byte = 2 hex chars
- Always prepend `0x` to hex output
- Example: 4,997 byte slot = 4,997 bytes of HTML, which becomes ~9,994 hex chars

### Minification Strategies (~40% reduction achievable)

1. Math destructuring: `const{cos,sin,min,max,random}=Math`
2. Single-letter variable names
3. Remove default values (e.g., `smoothingTimeConstant=0.8`)
4. Combine loops sharing counters
5. Inline single-use constants
6. Use `onmousemove=` instead of `addEventListener`
7. Drop webkit fallbacks: `new AudioContext()` only
8. Unicode escapes for special chars

## Token URI Pattern (Fully On-Chain Metadata)

```solidity
function tokenURI(uint256 tokenId) public view returns (string memory) {
    string memory svg = renderSVG(artData[tokenId]);
    string memory image = string(abi.encodePacked(
        "data:image/svg+xml;base64,", Base64.encode(bytes(svg))
    ));
    string memory json = string(abi.encodePacked(
        '{"name":"Token #', tokenId.toString(),
        '","image":"', image,
        '","attributes":[...]}'
    ));
    return string(abi.encodePacked(
        "data:application/json;base64,", Base64.encode(bytes(json))
    ));
}
```

## Degradation / Generative Mutation

Deterministic art corruption across generations using keccak256 per pixel:

```solidity
function degrade(bytes memory parent, uint8 gen, uint128 seed) returns (bytes memory child) {
    for (uint i = 0; i < parent.length; i++) {
        uint256 h = uint256(keccak256(abi.encodePacked(seed, i, gen)));
        // Noise: shift pixel value by generation-scaled amount
        // Dropout: replace pixel entirely with hash-derived value
    }
}
```

Quadratic curve (gentle early, steep late):
- `noiseScale = (gen^2 * 9) / 10 + gen` → Gen1=4, Gen5=40, Gen10=130
- `dropoutThreshold = (gen^2 * 5) / 10 + gen/2` → Gen1=1, Gen5=15, Gen10=55
