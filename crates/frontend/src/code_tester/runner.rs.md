# `crates/frontend/src/code_tester/runner.rs`

Test execution engine running generated unit tests via Cargo, Node/Jest/Vitest, or pytest and parsing results.

## Module Documentation

Runs one function, method, class, struct or enum of a file with the language's runtime.

Each language gets a small harness: it loads the file (the editor's current text, saved
or not), evaluates the inputs as expressions of that language, calls the target, and
prints the result as JSON after a marker line. What the code itself prints comes before
the marker and is shown as its output.

## File Details

- **Lines:** 1915
- **Size:** 81262 bytes

- **Submodules:** `helpers`
- **Structs:** `RunInputs`, `RunRequest`, `RunOutcome`, `ProcResult`, `TempDir`, `TempFile`, `RustBuild`, `Cart`
- **Enums:** `CompileError`
- **Functions & Methods:** `failed`, `run`, `find_tool`, `version_key`, `child_path`, `run_process`, `new`, `drop`, `drop`, `finish`, `kind_name`, `harness_config`, `string_literal`, `run_python`, `is_exported`, `node_major`, `find_tsx`, `find_ts_node`, `tools_dir`, `install_tsx`, `explain_node_error`, `is_esm_project`, `node_supports`, `run_node`, `type_name_of`, `esc`, `ok`, `err`, `main`, `rust_edition`
- **Tests:** `exported_detection`, `rust_call_binds_arguments`, `tidies_rust_types`, `runs_python_function_and_method`, `runs_node_function_and_class`, `runs_rust_function_struct_and_panic`, `runs_rust_item_of_a_crate_file_on_its_own`, `rust_crates_with_stand_ins_give_real_results`, `python_mocks_missing_imports`, `checks_typescript_values_against_types`, `explains_typescript_node_cannot_run`, `decorators_without_tsx_ask_for_it`, `types_check_even_when_node_cannot_load_the_file`, `dependencies_get_stand_ins`
