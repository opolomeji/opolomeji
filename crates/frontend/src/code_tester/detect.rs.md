# `crates/frontend/src/code_tester/detect.rs`

Static AST/source scanner detecting testable functions, methods, classes, structs, and parameter types across languages.

## Module Documentation

Finds the testable items in a source file (functions, methods, classes, structs, enums)
and builds a sample value for each parameter from its type.

## File Details

- **Lines:** 2161
- **Size:** 79272 bytes

- **Submodules:** `ts`
- **Structs:** `Param`, `Method`, `TestTarget`, `TypeIndex`, `PyScope`, `FunctionValue`, `User`
- **Enums:** `Lang`, `TargetKind`, `Shape`
- **Functions & Methods:** `from_path`, `label`, `input_hint`, `label`, `analyze`, `find_targets`, `has_top_level_semicolon`, `split_top_level`, `line_starts`, `line_of`, `matching_close`, `param_list`, `signature_text`, `rust_blocks`, `skip_generics`, `parse_rust_params`, `strip_rust_attrs`, `parse_rust_fields`, `rust_targets`, `parse_python_params`, `split_default`, `python_targets`, `parse_js_params`, `js_targets`, `function_value`, `function_value_body`, `js_function_target`, `depth_at`, `fill_samples`, `rust_receiver_sample`
- **Tests:** `rust_finds_items_and_samples`, `python_finds_items_and_samples`, `typescript_finds_items_and_samples`, `split_top_level_respects_nesting`, `references_to_arrays_keep_their_length`, `self_referencing_types_do_not_recurse_forever`, `typescript_functions_overloads_and_arrows`, `typescript_types_become_targets_with_samples`, `typescript_schema_resolves_aliases_and_extends`
