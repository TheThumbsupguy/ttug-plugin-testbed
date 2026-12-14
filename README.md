# ttug-plugin-testbed

Public testbed for tests of the `thethumbsupguy` Claude Code plugins (claude-plugins): build-to-merge runs, cloud sessions, GitHub routes. Throwaway PRs and branches are fine here; close them when a test is done.

- `.claude/build-to-merge.md` holds the settings under test; change it per test.
- Delete-on-merge is on.
- Tests so far:
  - 2026-12-09, a cloud session marking a draft ready through `ccr/ready_for_review` (PRs #1 and #2).
  - 2026-12-14, a cloud session started by another session with only the build-to-merge command.

Admin merge test.
