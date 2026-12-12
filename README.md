# Session Workflow for Claude Code

**Start a new Claude Code session and know where to pick up.**

Session Workflow gives you three Claude Code commands for projects you come back to over multiple sessions. It gives Claude a short orientation, a record of what changed, and a concrete next step, all in Markdown files you can read and edit yourself. You don't have to dig through old chats to remember why a decision was made or which check is still pending.

`Onboard once → Work → Wrap → Resume next time`

## The three commands

| Command | Use it when | What it does |
| --- | --- | --- |
| `onboard` | An existing project needs notes | Creates a concise `CLAUDE.md` and initializes `CHANGELOG.md`. Stops if either exists. |
| `resume` | You're returning to a project | Summarizes current state, the next action, and blockers without editing files. |
| `wrap` | You're ending a working session | Refreshes the short orientation and appends a dated outcome without rewriting history. |

For `/resume`, you can say which project you want: `/resume Signal Garden`. If a name could mean more than one repo, paste its full URL: `/resume https://github.com/OWNER/REPO`. A URL identifies the repository; it does not clone it. You can also give the local folder path. If the right project is already open, `/resume` on its own still works.

## Install

Download or clone this repository. From its root, copy the three command files into your personal Claude Code commands folder:

```sh
mkdir -p "$HOME/.claude/commands"
cp -n commands/onboard.md commands/resume.md commands/wrap.md "$HOME/.claude/commands/"
```

This skips existing files with the same names. Restart Claude Code, open your project, and type `/onboard`, `/resume`, or `/wrap`.

No plugin is needed. If you installed the earlier plugin, you can uninstall it to remove the old prefixed entries. In a local Claude Code terminal session, the custom `/resume` reads project notes instead of opening the built-in chat picker; use `claude --resume` from your shell to reopen a past chat. See [Claude Code’s command and skill docs](https://code.claude.com/docs/en/skills) for how local commands are loaded.

## Try it on a sample project

After installing the commands, copy the fictional example into a temporary directory. Run this from the repository root:

```sh
DEMO_DIR="$(mktemp -d)"
cp -R examples/signal-garden/. "$DEMO_DIR/"
cd "$DEMO_DIR"
claude
```

1. Run `/onboard` to create `CLAUDE.md` and `CHANGELOG.md`.
2. Run `/resume` to get a handoff without changing any files.
3. Ask Claude to add a `germination_date` column to the fictional tray inventory, leaving unknown dates blank. Then run `/wrap`.
4. Restart Claude Code in the same demo folder and run `/resume` to pick up where you left off.

## What a handoff can look like

> **Signal Garden**
>
> - **Current state:** The tray inventory has a germination-date column. No dates have been entered yet.
> - **Next action:** Decide how to validate dates before collecting them.
> - **Verification:** The CSV header was checked; date validation has not been tested.

This is fictional output. A real handoff comes from the project's notes, not from a template pretending the work is done.

## What belongs where

- **`CLAUDE.md`**: stable orientation and a short, replaceable current state.
- **`CHANGELOG.md`**: chronological outcomes, decisions and verifications.
- **`WORK.md`** (optional): live threads, blockers, and next actions.
- **`docs/STATUS.md`** (optional): a snapshot updated at meaningful milestones.

## What it doesn’t do

You call these commands when you need them. The commands don’t import past chats or run in the background. The instructions guide Claude; they don’t replace its normal file permissions. Review the notes before committing, particularly in a public project. Never include credentials, identifiable records, backups, or raw conversation logs.

See the [verification checklist](docs/verification.md) for maintainers.
