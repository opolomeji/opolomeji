# `crates/frontend/src/code_tester/advice.rs`

Diagnostic advice and fix suggestions for failing or untestable code units in the Code Tester.

## Module Documentation

Suggestions that make code easier to test, in the tester and with the project's own
test runner: a spec to start from, a test for the method, mocks the spec lacks, and
dependencies the code reaches for itself instead of receiving them.

## File Details

- **Lines:** 961
- **Size:** 49645 bytes

- **Structs:** `Advice`, `RunContext`, `ValueSource`
- **Enums:** `Fix`, `Source`, `Runner`
- **Functions & Methods:** `diagnose`, `value_source`, `subject_before`, `failing_frame`, `failing_line`, `guard_before`, `undefined_calls`, `package_name`, `advise`, `framework`, `fn_mock`, `up`, `is_dependency_type`, `class_text`, `body_of`, `mock_object`, `render`, `setup_lines`, `sample_args`, `test_block`, `spec_file`, `indent`, `imported_instances`, `uses_path_alias`, `target`, `titles`, `without_a_spec_offers_one_built_from_what_the_class_uses`, `with_a_spec_suggests_the_missing_test_and_mocks`, `run`, `an_undefined_mock_result_is_traced_to_its_call`
- **Tests:** `without_a_spec_offers_one_built_from_what_the_class_uses`, `with_a_spec_suggests_the_missing_test_and_mocks`, `an_undefined_mock_result_is_traced_to_its_call`, `without_a_line_the_undefined_stand_in_calls_are_offered`, `a_missing_dependency_gets_a_mock`, `a_dependency_without_the_called_function_gets_a_mock`, `a_deliberate_exception_names_the_check`, `a_real_client_is_swapped_for_a_mock`, `a_missing_package_offers_the_install_command`
