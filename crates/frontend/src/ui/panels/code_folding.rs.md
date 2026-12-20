# `crates/frontend/src/ui/panels/code_folding.rs`

Code folding range computation and gutter/fold-state management for the code editor.

## Module Documentation

Code folding for the editor.

[`find_fold_regions`] finds the blocks that can be folded (functions, classes, `impl`s,
objects, ...): `{ }` / `[ ]` blocks for brace languages and indented blocks for Python,
YAML, Ruby and similar. [`FoldView`] is the text the editor shows while some blocks are
folded (the folded bodies removed), and maps positions and edits between that text and
the real file content.

## File Details

- **Lines:** 748
- **Size:** 27590 bytes

- **Structs:** `FoldRegion`, `Hidden`, `FoldView`
- **Enums:** `Side`
- **Functions & Methods:** `uses_indent_folding`, `uses_end_keyword`, `uses_triple_quotes`, `uses_hash_comments`, `is_sql`, `is_php`, `find_fold_regions`, `code_part`, `bracket_regions`, `is_word_byte`, `ends_a_statement_block`, `bracket_region`, `rust_char_literal_len`, `lines_inside_triple_quotes`, `indent_regions`, `is_end_line`, `line_starts`, `build`, `view_to_content`, `content_offset`, `view_offset`, `content_range`, `diff_span`, `shift_folds`, `finds_rust_functions_and_blocks`, `keeps_else_line_visible`, `spans`, `folds_c_style_class_and_method_from_their_headers`, `folds_typescript_class_methods_and_arrow_functions`, `closing_line_with_comment_is_hidden`
- **Tests:** `finds_rust_functions_and_blocks`, `keeps_else_line_visible`, `folds_c_style_class_and_method_from_their_headers`, `folds_typescript_class_methods_and_arrow_functions`, `closing_line_with_comment_is_hidden`, `folds_python_class_methods_docstrings_and_signatures`, `folds_ruby_blocks_with_their_end`, `caret_inside_folded_body_moves_to_header_end`, `finds_python_blocks_by_indent`, `view_hides_body_and_maps_lines`, `edits_through_view_keep_hidden_text`, `fold_at_end_of_file_without_newline`, `diff_span_handles_multibyte`, `shift_folds_moves_and_drops`, `sql_folds_parentheses_and_begin_end_blocks`, `php_hash_comments_are_skipped_but_attributes_are_code`
