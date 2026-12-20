# `crates/frontend/src/code_tester/ts_types.rs`

TypeScript for the tester: where a type ends, the members of interfaces and object
types, `interface` / `type` declarations, and a schema to check a value against a type
when it runs.

## File Details

- **Lines:** 691
- **Size:** 24126 bytes

- **Structs:** `Member`, `Decl`
- **Enums:** `Shape`
- **Functions & Methods:** `close`, `string_end`, `is_ident`, `type_end`, `return_type`, `strip_comments`, `members`, `member`, `generic_names`, `decls`, `substitute`, `record_fields`, `type_args`, `schema`, `split_at_top`, `a_type_ends_before_the_body_or_an_arrow`, `members_handle_nesting_methods_and_comments`, `finds_interfaces_and_aliases`
- **Tests:** `a_type_ends_before_the_body_or_an_arrow`, `members_handle_nesting_methods_and_comments`, `finds_interfaces_and_aliases`
