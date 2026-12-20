# `crates/frontend/src/ui/panels/scheduled_commits.rs`

Scheduled Git commits UI panel for configuring automated/timed commit schedules.

## Module Documentation

Commits (and pushes) set to run at a chosen time: what is scheduled, kept in
`~/.alcatrace/scheduled-commits.json`, and the times shown for them.

A scheduled commit runs while the app is open. One whose time passed while the app was
closed is not run by surprise later: it is marked missed, to run or remove by hand.

## File Details

- **Lines:** 349
- **Size:** 11603 bytes

- **Structs:** `ScheduledCommit`, `ScheduleStore`, `SavedSchedules`, `ScheduleForm`
- **Enums:** `ScheduleState`
- **Functions & Methods:** `subject`, `default_dir`, `load`, `save`, `add`, `get`, `remove`, `update`, `for_root`, `take_due`, `secs_to_next`, `new`, `set`, `set_tomorrow_morning`, `at`, `local`, `day_label`, `when_label`, `countdown`, `due_commits_run_once_and_late_ones_are_missed`, `schedules_are_saved_and_read_back`, `the_form_picks_local_times`, `countdowns`
- **Tests:** `due_commits_run_once_and_late_ones_are_missed`, `schedules_are_saved_and_read_back`, `the_form_picks_local_times`, `countdowns`
