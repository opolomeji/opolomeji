# `crates/frontend/src/ui/panels/claude_code.rs`

Claude Code integration panel for running and streaming Claude Code agent sessions inside the IDE.

## Module Documentation

The Claude Code view: its own side bar pane when the Claude Code extension is
installed. It talks only to Claude Code (the `claude` program, the extension's own
copy when Claude Code isn't installed separately) with Claude Code's sign-in, so a
Claude Pro or Max plan works; never the Anthropic API.

## File Details

- **Lines:** 1584
- **Size:** 69383 bytes

- **Structs:** `Message`, `Live`, `ClaudeCodePanel`, `UsageMeter`, `Pace`
- **Enums:** `Role`, `Progress`, `Activity`, `ClaudeCodeAction`, `EditOutcome`
- **Functions & Methods:** `reply`, `new`, `add_text`, `apply`, `status`, `duration`, `new`, `is_running`, `check_status`, `sign_out`, `poll`, `send`, `last_prompt`, `resend`, `send_text`, `composer`, `show`, `fetch`, `due`, `poll`, `reported`, `turn_done`, `tick`, `bar`, `reset_time`, `stop_button`, `until`, `usage_text`, `pace`, `pace_text`
- **Tests:** `the_pane_keeps_its_width`, `usage_shows_the_percentage_and_the_next_session`, `the_bar_marks_the_time_gone_and_when_the_limit_runs_out`, `usage_is_read_on_open_after_replies_and_when_the_session_resets`, `the_account_email_shows_only_when_asked`, `shell_commands_can_be_allowed_or_not`, `sign_out_asks_first`, `edit_files_is_on_by_default`, `prompts_say_where_the_user_is_in_the_editor`, `replies_continue_the_session_and_errors_show`, `the_reply_streams_in_with_what_claude_is_doing`, `the_last_prompt_is_replaced_from_the_session_before_it`
