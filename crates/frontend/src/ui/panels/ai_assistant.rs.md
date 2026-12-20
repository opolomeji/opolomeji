# `crates/frontend/src/ui/panels/ai_assistant.rs`

The AI tab: chat with the model or agent of your choice. Connections
(provider, model, key) are added and switched from the tab itself.

## File Details

- **Lines:** 3204
- **Size:** 135427 bytes

- **Structs:** `ReplyInfo`, `SignInJob`, `Draft`, `AiAssistantPanel`, `Inline`
- **Enums:** `AiAction`, `AiProgress`, `Block`
- **Functions & Methods:** `drop`, `new`, `default`, `USER_BUBBLE`, `icon_button`, `avatar`, `FIELD_BG`, `FIELD_BORDER`, `FIELD_BORDER_HOVER`, `POPUP_BG`, `field_style`, `popup_style`, `chevron`, `field_row`, `text_field`, `dropdown`, `short_name`, `new`, `on_claude_code`, `set_agent_permission`, `apply`, `finish`, `forget_from`, `model_options`, `set_active_model`, `start_model_fetch`, `poll_model_fetch`, `open_connections`, `use_or_add`, `active_connection`
- **Tests:** `replies_are_split_into_headings_paragraphs_and_lists`, `inline_bold_italic_and_code`, `copying_shows_a_toast_that_goes_away`, `the_model_of_the_connection_in_use_can_be_switched`, `set_up_claude_code_uses_or_adds_the_connection`, `clicking_a_connection_goes_back_to_the_chat`, `a_field_row_is_as_tall_as_its_field`, `the_stop_button_shows_in_a_narrow_pane`, `the_last_message_can_be_edited_and_sent_again`, `replies_stream_in_and_say_how_long_they_took`, `the_pane_keeps_its_width_in_every_view`, `shell_blocks_are_read_as_commands`, `shell_commands_show_read_only_with_copy_and_run`, `inline_commands_are_told_from_other_code`, `commands_written_inline_get_a_box_of_their_own`
