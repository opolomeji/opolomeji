# `crates/frontend/src/code_tester/isolate.rs`

Test isolation generator extracting a target function/module with minimal dependencies and stand-ins.

## Module Documentation

Rust: tests one item on its own.

A file that is part of a crate usually can't be compiled by itself: it imports other
modules and external crates. [`isolate`] builds a standalone program instead, holding
only the target and the items of the same file it uses (types, functions, constants and
the `impl` methods they call), with imports from outside the standard library removed.
Whatever is still missing is then filled in by [`Mocks`], from the compiler's errors:
unknown types become empty structs, unknown functions and methods return

## File Details

- **Lines:** 1480
- **Size:** 57962 bytes

- **Submodules:** `other`
- **Structs:** `Item`, `Isolated`, `MockType`, `Mocks`, `User`
- **Enums:** `Kind`, `Ret`
- **Functions & Methods:** `is_ident_byte`, `mask`, `raw_string_end`, `char_literal_end`, `skip_ws`, `ident_at`, `matching`, `item_end`, `type_name`, `parse_items`, `item`, `strip_leading_generics`, `split_for`, `flatten`, `idents`, `isolate`, `apply_edits`, `remove_foreign_uses`, `strip_module_paths`, `clean_attributes`, `generics`, `is_upper_snake`, `declared_type`, `is_empty`, `learn`, `fix_inference`, `fix_types`, `ensure_mock_value`, `const_value`, `mock_value`
- **Tests:** `keeps_only_what_the_target_uses`, `method_keeps_its_impl_and_strips_paths`, `mocks_are_learned_from_compiler_errors`, `masking_handles_literals_and_lifetimes`, `arity_ignores_nested_commas_and_closures`
