# clone-lin-uniswap-v4-fullmath

Experimental LIN clone of Uniswap v4 `FullMath.mulDiv` /
`mulDivRoundingUp` (uint64-scale leftover).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_fullmath/`, `make uniswap-v4-fullmath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_fullmath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Multiplicand, multiplier and denominator are function arguments.

## What this is not

- Not mainnet uint256 512-bit CRT Uniswap v4 FullMath parity
- Yul assembly, `mulmod`, `not(0)`, unchecked Newton inverse and phantom-overflow CRT are **not executed**
- UnsafeMath wrapping simpleMulDiv, TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes, SwapMath and LiquidityMath are cloned separately
- `d<=0`, negative factors and `a*b` overflow fail-close; WAD `1e18*997/1000` fail-closes on int64; phantom `2^32*2^32/2^32` fail-closes (mainnet CRT would return `2^32`)
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/FullMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `2dc13788debe3ae13fd07d7afcfa402343965e74` SHA-256 `a9607255a6fd604d9c92f6b7416811c38b9d86e5dfdb0c345a494ebd35f7a4a3`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
