# Verification checklist

Validate the manifests and skills with `claude plugin validate --strict .` when supported by your Claude Code version. Use the README's disposable demo, not a project with active collaborators. Look at the file changes after each step:

1. Onboard a fresh project: exactly the two project notes are created. Run again and verify both notes are byte-for-byte unchanged.
2. Resume with notes present: it reports the project and next action and makes no changes. Resume in a directory without notes and confirm it stops.
3. Record a real change in the demo session and wrap: the current state stays short, the old changelog entry remains, and one new dated entry describes the outcome. Run wrap again without new work and check there is no duplicate.
4. Repeat with an existing `WORK.md` and `docs/STATUS.md`: ordinary sessions leave unrelated sections and milestone documentation alone.
5. Before publishing, inspect the exact tracked files and scan them for secrets and personal information. Start with a new git history, not the history or backups of a working Claude installation. Do not commit test transcripts.

## Release checks recorded for 0.1.0

Claude Code 2.1.316 validated both manifests with strict checks and installed the plugin from its bundled local marketplace into an isolated configuration. The installed plugin was enabled. These checks validate packaging and installation, not the model's behavior during a live session. The numbered exercise above is the functional smoke test.
