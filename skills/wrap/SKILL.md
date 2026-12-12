---
name: wrap
description: Close a meaningful session by updating the short project state, appending a dated outcome, and carrying forward next actions.
disable-model-invocation: true
---

# Wrap up a project session

Use the current working directory and this conversation. If the root is ambiguous or the session covered multiple projects, ask which project to wrap. Limit all changes to the confirmed project's note files. Do not follow symlinks outside it. Do not run hooks, change global settings, or use the network. Never include private data, credentials, raw transcripts, or private URLs in notes.

1. Read `CLAUDE.md` and `CHANGELOG.md`, plus `WORK.md` and `docs/STATUS.md` if present and relevant. If either required note is missing, report which one and stop; do not replace or invent project history. If no meaningful project outcome or decision can be established, report that and leave the notes alone.
2. Check for existing edits. Preserve unrelated changes and ask before touching the same section another editor is changing. Record verified outcomes and distinguish checks actually run from checks still pending. Do not claim an untested change passed.
3. Update the short Current State in `CLAUDE.md` in place. Refresh the Next Action if warranted. Keep the rest stable unless a factual change is needed. Keep today’s chronology out of the orientation.
4. Add one `## YYYY-MM-DD — Short outcome` heading below existing dated entries in `CHANGELOG.md`, using the current local date, with two to five useful bullets when there is enough to say. Keep older entries intact. Do not duplicate an outcome already logged.
5. If live work actually changed, update existing `WORK.md` with state, a specific next step and any blocker. If missing, offer to create it only when multiple threads or a material deferral justify it. Update existing `docs/STATUS.md` only for a meaningful milestone; leave it alone during routine sessions.
6. Review the resulting note changes, including for private information. Report what was updated, what wasn't verified, and the next action. Do not change implementation code, create a commit, push, deploy, or contact anyone.
