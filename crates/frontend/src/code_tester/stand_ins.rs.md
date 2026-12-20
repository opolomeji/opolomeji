# `crates/frontend/src/code_tester/stand_ins.rs`

Minimal stand-in implementations (e.g., Keccak/SHA3/hex) injected into isolated Rust test programs when external crates are referenced.

## Module Documentation

Working replacements for a few popular crates, so isolated Rust code that uses them gives
real results instead of mocked blanks. A stand-in is added only when the original file
uses the crate and the isolated program names the item without defining it.

## File Details

- **Lines:** 228
- **Size:** 9721 bytes

- **Structs:** `StandIn`, `GolemSponge`, `Keccak`, `Sha3`
- **Enums:** `FromHexError`
- **Functions & Methods:** `new`, `absorb`, `squeeze`, `encode`, `encode_upper`, `fmt`, `decode`, `v224`, `v256`, `v384`, `v512`, `update`, `finalize`, `v224`, `v256`, `v384`, `v512`, `update`, `finalize`, `keccak256`, `for_program`, `only_used_crates_get_stand_ins`
- **Tests:** `only_used_crates_get_stand_ins`
