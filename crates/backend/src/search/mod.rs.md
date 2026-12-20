# `crates/backend/src/search/mod.rs`

Multi-threaded workspace text search service (287 lines) built on `ignore`, `rayon`, and `regex`.

## Contents

- **Constants:** `MAX_RESULTS = 5_000`, `MAX_FILE_SIZE = 4 MiB`, `MAX_LINE_CHARS = 240`, `ALWAYS_SKIPPED` (`.git`, `node_modules`, `target`, `.hg`, `.svn`, `__pycache__`).
- **Types:** `SearchOptions` (query, case sensitivity, whole word, regex, globs), `SearchOutcome`, `SearchService`.
- **Tests:** `test_multithreaded_search`, `long_lines_are_cut_around_the_match`.
