# `crates/core/src/utils/rope.rs`

Balanced binary-tree Rope data structure (708 lines) for O(log N) text editing and O(1) line counting.

## Contents

- **Constants:** `MAX_LEAF_LEN = 1024`, `MIN_LEAF_LEN = 512`.
- **Types:** `Rope`, `RopeStats`, internal `Node` enum.
- **Key Operations:** `new`, `from_str`, `len`, `char_len`, `lines_count`, `depth`, `leaf_count`, `stats`, `concat`, `split_at`, `insert`, `append`, `delete_range`, `line_to_byte`, `byte_to_line`, `clamp_utf8_char_boundary`.
- **Tests:** 7 unit tests covering empty ropes, insert/delete, split/concat, line indexing, large-file stress balancing, and multi-byte UTF-8 handling.
