# `crates/frontend/src/second_brain.rs`

Second Brain: what to do next in a repository.

The editor reads the repository's state (git, problems, TODO comments, changed files
without tests) and turns it into candidate tasks, most pressing first. When an AI
connection is set up, the model ranks and words the top five. The developer's own
queue, and the suggestions they skipped, are kept per repository in
`~/.alcatrace/second-brain.json`.

## File Details

- **Lines:** 1468
- **Size:** 52013 bytes

- **Structs:** `Suggestion`, `Task`, `Note`, `Problem`, `Signals`, `AiItem`, `RepoBrain`, `Picks`, `Saved`, `Store`
- **Functions & Methods:** `places`, `parse_files`, `split_place`, `location`, `location`, `candidates`, `pick`, `ai_prompt`, `clip`, `parse_ai`, `do_prompt`, `is_code`, `is_test`, `subject_name`, `test_candidates`, `current`, `unix_now`, `repo`, `stamp`, `read_saved`, `project_key`, `first_commit`, `in_memory`, `load`, `key`, `refresh`, `change`, `opened`, `ai_ranking`, `ai_choice`
- **Tests:** `candidates_put_what_blocks_work_first`, `pick_skips_queued_and_skipped_and_shows_five`, `the_models_ranking_is_read_leniently`, `the_prompt_stays_small`, `notes_and_test_files_are_recognised`, `files_for_a_new_task_are_read_leniently`, `a_task_with_files_says_where_to_work`, `picks_are_kept_per_repository_and_survive_a_restart`, `one_project_is_one_entry_whatever_the_path_looks_like`, `two_windows_dont_undo_each_other`, `a_moved_project_keeps_its_tasks`, `projects_gone_for_a_long_time_are_forgotten`, `the_store_keeps_queues_and_skips_per_repository`
