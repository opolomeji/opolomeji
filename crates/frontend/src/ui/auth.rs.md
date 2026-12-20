# `crates/frontend/src/ui/auth.rs`

Sign-in, sign-up, and lock-screen UI (`AuthState`, `UserAccount`, `AuthMode`).

## File Details

- **Lines:** 758
- **Size:** 30187 bytes

- **Structs:** `UserAccount`, `AuthState`
- **Enums:** `AuthMode`
- **Functions & Methods:** `default`, `new`, `is_authenticated`, `switch_mode`, `is_gated`, `lock`, `submit_unlock`, `sign_out`, `submit_login`, `submit_signup`, `show`, `show_lock`, `is_valid_email`, `field_label`, `mode_tab`, `status_banner`, `auth_text_field`, `static_credentials_authenticate_on_login`, `static_credentials_reject_wrong_password_or_email`, `signup_creates_account_and_authenticates`, `signup_validates_fields_and_password_match`, `locking_needs_the_password_to_unlock`, `the_lock_screen_shows_the_user`
- **Tests:** `static_credentials_authenticate_on_login`, `static_credentials_reject_wrong_password_or_email`, `signup_creates_account_and_authenticates`, `signup_validates_fields_and_password_match`, `locking_needs_the_password_to_unlock`, `the_lock_screen_shows_the_user`
