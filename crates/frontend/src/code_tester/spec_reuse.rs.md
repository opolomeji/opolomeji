# `crates/frontend/src/code_tester/spec_reuse.rs`

Persistence and reuse of saved test specifications/inputs for functions across edits.

## Module Documentation

Reuses a file's existing unit tests (Jest or Vitest specs) in the tester: the mocks a
spec builds the class with, and, when a test calls the method, its arguments and the
mock setup before the call. Only reads the spec; it is never run.

## File Details

- **Lines:** 590
- **Size:** 23538 bytes

- **Structs:** `JsImport`, `SpecValues`, `SpecTest`
- **Functions & Methods:** `find_specs`, `load`, `extract`, `instance_name`, `provided_value`, `assigned_value`, `tests`, `setup_before`, `statement_start`, `statement_end`, `value_end`, `strip_ts`, `ident_of`, `imports_used`, `split_args`, `js_close`, `string_end`, `target`, `reads_constructor_mocks_and_the_happy_test`, `a_method_without_a_test_still_gets_the_mocks`, `reads_nest_testing_module_providers`, `strips_typescript_from_expressions`
- **Tests:** `reads_constructor_mocks_and_the_happy_test`, `a_method_without_a_test_still_gets_the_mocks`, `reads_nest_testing_module_providers`, `strips_typescript_from_expressions`
