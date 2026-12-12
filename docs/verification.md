# Verification checklist

Install the three command files using the README, ideally with a disposable configuration. Use the README's disposable demo, not a project with active collaborators. Look at the file changes after each step:

1. Onboard a fresh project: exactly the two project notes are created. Run again and verify both notes are byte-for-byte unchanged.
2. Resume with notes present: it reports the project and next action and makes no changes. Try a matching project name, a local path, and a full repository URL. A mismatched URL should prompt for the right checkout rather than reading the current notes or cloning. Resume in a directory without notes and confirm it stops.
3. Record a real change in the demo session and wrap: the current state stays short, the old changelog entry remains, and one new dated entry describes the outcome. Run wrap again without new work and check there is no duplicate.
4. Repeat with an existing `WORK.md` and `docs/STATUS.md`: ordinary sessions leave unrelated sections and milestone documentation alone.
5. Before publishing, inspect the exact tracked files and scan them for secrets and personal information. Start with a new git history, not the history or backups of a working Claude installation. Do not commit test transcripts.

## Installation checks

In Claude Code 2.1.316, an isolated configuration loaded all three standalone commands under their short names. The checklist above verifies the model’s behavior in a live session; discovering a command is not the same as running that workflow end to end.
