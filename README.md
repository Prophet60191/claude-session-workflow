# Session Workflow for Claude Code

**Start a new Claude Code session and know where to pick up.**

Session Workflow is a Claude Code plugin for projects you come back to over multiple sessions. It gives Claude a short orientation, a record of what changed, and a concrete next step, all in Markdown files you can read and edit yourself. You don't have to dig through old chats to remember why a decision was made or which check is still pending.

`Onboard once → Work → Wrap → Resume next time`

## The three commands

| Command | Use it when | What it does |
| --- | --- | --- |
| `/session-workflow:onboard` | An existing project needs notes | Creates a concise `CLAUDE.md` and initializes `CHANGELOG.md`. Stops if either exists. |
| `/session-workflow:resume` | You're returning to a project | Summarizes current state, the next action, and blockers without editing files. |
| `/session-workflow:wrap` | You're ending a working session | Refreshes the short orientation and appends a dated outcome without rewriting history. |

## Try it in one session

Download or clone this repository. With [Claude Code](https://code.claude.com/docs/en/overview) installed, run the following **from the repository root** to use a disposable copy of the example:

```sh
PLUGIN_DIR="$PWD"
DEMO_DIR="$(mktemp -d)"
cp -R "$PLUGIN_DIR/examples/signal-garden/." "$DEMO_DIR/"
cd "$DEMO_DIR"
claude --plugin-dir "$PLUGIN_DIR"
```

1. Run `/session-workflow:onboard`. Expect a short project overview in `CLAUDE.md` and a first entry in `CHANGELOG.md`.
2. Run `/session-workflow:resume`. Expect a handoff without any file changes.
3. Ask Claude to add a `germination_date` column to the fictional tray inventory, leaving unknown dates blank. Check that the file changed, then run `/session-workflow:wrap`.
4. Exit Claude Code, run `claude --plugin-dir "$PLUGIN_DIR"` again from the same demo folder, and run `/session-workflow:resume`. Check whether it picks up the change and tells you what remains open.

## What a handoff can look like

> **Signal Garden**
>
> - **Current state:** The tray inventory has a germination-date column. No dates have been entered yet.
> - **Next action:** Decide how to validate dates before collecting them.
> - **Verification:** The CSV header was checked; date validation has not been tested.

This is fictional output. A real handoff comes from the project's notes, not from a template pretending the work is done.

## Keep it installed

For a local clone, start Claude Code in the clone’s root and enter these commands:

```text
/plugin marketplace add .
/plugin install session-workflow@session-workflow-marketplace
```

A published GitHub repository can also be added with `/plugin marketplace add OWNER/REPO`, substituting its actual owner and repository name. Use `/reload-plugins` if prompted or restart Claude Code, then open it at the root of the project you want to work on. No global registry, hooks, scheduled jobs, MCP server, or third-party dependencies are required. See [Anthropic's plugin documentation](https://code.claude.com/docs/en/plugins/overview).

## What belongs where

- **`CLAUDE.md`**: stable orientation and a short, replaceable current state.
- **`CHANGELOG.md`**: chronological outcomes, decisions and verifications.
- **`WORK.md`** (optional): live threads, blockers, and next actions.
- **`docs/STATUS.md`** (optional): a snapshot updated at meaningful milestones.

## What it doesn’t do

You call these commands when you need them. The plugin does not import past chats or run in the background. The instructions guide Claude; they don’t replace its normal file permissions. Review the notes before committing, particularly in a public project. Never include credentials, identifiable records, backups, or raw conversation logs. The plugin's resume command reads project notes; it doesn't reopen a prior Claude conversation.

See the [verification checklist](docs/verification.md) for maintainers.
