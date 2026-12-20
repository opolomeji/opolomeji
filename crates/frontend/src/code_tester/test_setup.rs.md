# `crates/frontend/src/code_tester/test_setup.rs`

Whether the project around a file can run its unit tests, and a plan that sets that
up for its language and framework: Jest (with ts-jest) or Vitest for JavaScript and
TypeScript, pytest for Python. Rust needs nothing: `cargo test` is built in.

## File Details

- **Lines:** 586
- **Size:** 26558 bytes

- **Structs:** `SetupPlan`
- **Enums:** `Step`, `PackageManager`
- **Functions & Methods:** `describe`, `describe`, `indent`, `shell_words`, `check`, `check_node`, `jest_config`, `spec_tsconfig`, `tsconfig_aliases`, `strip_json_comments`, `add_dev_dependencies`, `npm_pkg_set`, `of`, `add_dev`, `install`, `check_python`, `apply`, `nearest`, `up`, `project`, `runs`, `a_typescript_project_without_tests_gets_jest_with_ts_jest_and_its_aliases`, `a_vite_project_gets_vitest`, `jest_listed_but_not_installed_or_without_typescript`, `python_gets_pytest_unless_it_has_tests`
- **Tests:** `a_typescript_project_without_tests_gets_jest_with_ts_jest_and_its_aliases`, `a_vite_project_gets_vitest`, `jest_listed_but_not_installed_or_without_typescript`, `python_gets_pytest_unless_it_has_tests`
