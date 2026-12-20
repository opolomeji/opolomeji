# `crates/frontend/src/ui/panels/source_control.rs`

The Source Control side panel: git account and identity, the commit box, staged and
unstaged changes, and the commit graph of all branches.

## File Details

- **Lines:** 3718
- **Size:** 135934 bytes

- **Structs:** `GraphRow`, `LoginForm`, `SourceControlPanel`, `Firing`
- **Enums:** `GhStatus`, `SourceControlAction`, `FiringStage`, `FileSection`, `ScheduleAction`
- **Functions & Methods:** `HINT`, `INPUT_BG`, `INPUT_BORDER`, `HOVER_BG`, `SELECTED_BG`, `layout_graph`, `default`, `new`, `load_schedules`, `reset`, `request`, `next_op`, `is_busy`, `tick`, `schedule_step_done`, `schedule_blocker`, `schedule_failed`, `schedule_done`, `apply`, `show`, `title_bar`, `undo_buttons`, `status_line`, `account_section`, `gh_login_card`, `branch_bar`, `actions_bar`, `operation_banner`, `commit_box`, `schedule_card`
- **Tests:** `graph_lanes_for_a_merge`, `browser_sign_in_shows_the_code_and_polls`, `dates_and_relative_times`, `cherry_picks_offer_commits_not_on_the_branch`, `undo_says_what_it_undoes_and_gives_the_message_back`, `nothing_to_pick_greys_the_button_instead_of_opening_a_menu`, `merge_rebase_and_cherry_pick_menus_and_the_banner`, `panel_runs_one_operation_at_a_time_and_renders`, `a_scheduled_commit_runs_at_its_time_then_pushes`, `a_scheduled_commit_waits_for_its_branch_and_late_ones_are_missed`, `a_scheduled_commit_with_nothing_staged_does_not_run`, `the_clock_button_schedules_without_a_message_first`, `scheduling_from_the_commit_menu`, `a_scheduled_commit_commits_in_a_real_repository`
