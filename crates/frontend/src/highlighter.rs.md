# `crates/frontend/src/highlighter.rs`

Syntax highlighter (`CodeHighlighter`) powered by `syntect` and `two-face` with fast paths for plain text/log files and custom grammar aliases.

## File Details

- **Lines:** 325
- **Size:** 13249 bytes

- **Structs:** `CodeHighlighter`
- **Functions & Methods:** `default`, `new`, `set_syntaxes`, `set_theme`, `background`, `foreground`, `highlight`, `syntax_for`, `plain`, `plain_text_job`, `grammar_alias`, `fill_gaps`, `test_log_fast_path`, `test_rust_highlighting_preserved`, `test_txt_fast_path`, `color_of`, `typescript_names_get_their_own_colors`, `check_typescript`, `go_php_and_sql_are_highlighted_past_their_comments`, `the_highlighted_text_is_the_file_text`
- **Tests:** `test_log_fast_path`, `test_rust_highlighting_preserved`, `test_txt_fast_path`, `typescript_names_get_their_own_colors`, `go_php_and_sql_are_highlighted_past_their_comments`, `the_highlighted_text_is_the_file_text`
