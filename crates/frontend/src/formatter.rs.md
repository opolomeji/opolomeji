# `crates/frontend/src/formatter.rs`

Formats ("indents") files: with the project's own formatter when there is one
(rustfmt, Prettier, Ruff/Black, gofmt, clang-format), the Prettier bundled with the
Prettier extension when it is installed and the project has none, otherwise with a built-in
re-indenter for brace languages. Languages where indentation carries meaning (Python,
YAML, Markdown) are never re-indented by guesswork.

## File Details

- **Lines:** 572
- **Size:** 23173 bytes

- **Structs:** `ProjectPlan`, `ProjectReport`
- **Enums:** `Tool`, `ProjectEvent`
- **Functions & Methods:** `set_bundled_prettier`, `bundled_prettier`, `prettier_command`, `label`, `ext_of`, `node_bin`, `tool_for`, `node_free`, `format_text`, `pipe`, `rust_edition`, `is_markup_js`, `indent_unit`, `reindent`, `summary`, `plan_project`, `git_files`, `walk`, `format_project`, `reindents_by_brackets`, `leaves_strings_and_comments_alone`, `keeps_the_files_indent_unit`, `rust_lifetimes_and_multiline_strings`, `refuses_what_it_cannot_do_well`
- **Tests:** `reindents_by_brackets`, `leaves_strings_and_comments_alone`, `keeps_the_files_indent_unit`, `rust_lifetimes_and_multiline_strings`, `refuses_what_it_cannot_do_well`
