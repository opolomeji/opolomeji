# `crates/frontend/src/llm.rs`

LLM provider integration and streaming client supporting multiple AI backends, model selection, and tool/chat workflows.

## Module Documentation

Connections to LLMs for the AI tab: hosted APIs (Anthropic, OpenAI, Gemini
and OpenAI-compatible services), local servers (Ollama, LM Studio), and
coding agents installed on this machine (Claude Code, Codex, Gemini CLI).

Connections are saved in `~/.alcatrace/ai.json`. API keys are kept out of
that file: in the macOS Keychain, or elsewhere in `ai-secrets.json`
readable only by the user. A connection with no saved key uses the
provider's environment variable (e.g. `OPENAI_API_KEY`) when it is set.

## File Details

- **Lines:** 2817
- **Size:** 116453 bytes

- **Structs:** `Connection`, `LlmSettings`, `FileContext`, `Selection`, `ChatRequest`, `Streamed`
- **Enums:** `ProviderKind`, `Protocol`, `Access`
- **Functions & Methods:** `label`, `access`, `required_tool`, `protocol`, `is_agent`, `default_base_url`, `default_model`, `suggested_models`, `key_env`, `needs_key`, `key_help`, `supports_browser_sign_in`, `cli_binary`, `title`, `help`, `new`, `uses_sign_in`, `title`, `default_dir`, `load`, `in_memory`, `save`, `active`, `upsert`, `remove`, `stored_key`, `store_key`, `key_for`, `env_key`, `get`
- **Tests:** `turns_drop_errors_merge_roles_and_start_with_the_user`, `settings_round_trip_and_keys_stay_out_of_the_settings_file`, `models_have_readable_names_and_thinking_support`, `missing_key_and_model_are_explained`, `providers_are_grouped_by_how_they_sign_in`, `claude_sessions_resume_and_parse_the_result`, `claude_code_progress_is_read_from_its_stream`, `agents_install_with_their_official_commands`, `agent_prompt_carries_the_conversation`, `the_model_is_told_where_the_user_is`, `local_server_errors_are_readable`, `older_settings_load_without_the_sign_in_flag`, `a_signed_in_anthropic_connection_needs_no_key`, `replies_stream_in_from_every_kind_of_provider`, `stream_errors_and_stopping`, `pkce_challenge_is_base64url_sha256`, `the_sign_in_callback_takes_the_code_only_with_our_state`, `ant_login_failures_are_explained`, `agent_sign_in_commands_and_status`
