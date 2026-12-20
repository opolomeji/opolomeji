# `crates/frontend/src/ui/panels/second_brain.rs`

Second Brain UI panel displaying AI-ranked repository tasks, blockers, and work queues.

## Module Documentation

The Second Brain pane: the next five tasks for the open repository, and the developer's
own queue. It keeps itself up to date while it is open: the git state every few seconds,
TODO comments and untested changes every half minute (or when the changed files do), and,
with an AI connection, the model's ranking when the candidates change.

## File Details

- **Lines:** 1722
- **Size:** 64703 bytes

- **Structs:** `NewTask`, `SecondBrainPanel`
- **Enums:** `SecondBrainAction`, `RankReason`, `AiKind`, `CardClick`, `RowClick`
- **Functions & Methods:** `label`, `default`, `new`, `files_open`, `is_busy`, `ai_on`, `is_ranking`, `tick`, `current_picks`, `suggestions`, `show`, `header`, `ai_toggle`, `add_form`, `up_next`, `queue`, `scan`, `relative`, `project_name`, `ago`, `card`, `queue_row`, `caps`, `muted`, `link`, `field`, `location_link`, `teal_button`, `plain_button`, `icon_button`
- **Tests:** `cards_queue_skip_and_send_to_ai`, `the_box_is_ticked_with_an_api_connection_and_untick_keeps_the_picks`, `the_ai_picks_on_opening_a_new_task_or_coming_back_not_on_a_timer`, `each_project_keeps_its_own_picks_and_a_new_one_starts_fresh`, `the_plus_button_adds_a_task_to_the_queue`, `it_reads_a_real_repository_through_the_backend`
