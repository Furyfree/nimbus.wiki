# Commands

[Inspect](#status-and-previews) · [Sync](#apply) ·
[Update](#update-software) · [Selection](#machine-shell-and-channel) ·
[JSON](#json)

Use `nimbus COMMAND --help` for flags and examples.

## Status and previews

~~~sh
nimbus status
nimbus sync --plan
nimbus sync --plan --verbose
nimbus doctor
~~~

`status`, `doctor`, `channel` and previews are read-only: no sudo, no
repository fetch, no state writes. `--plan` uses local definitions.
Add `--verbose` for full policy, resource and diagnostic detail.

`nimbus setup-notes` displays guidance and records the revisions you have
seen. Use `nimbus setup-notes --json` to read it without updating that history.

## Apply

~~~sh
nimbus sync
~~~

Sync requests sudo first, checks fresh Nimbus RPM metadata, updates the clean
Nimbus and Chezmoi repositories, reconciles the system, and applies Chezmoi
once. Plain sync stops when a newer engine is available and points at
`nimbus sync --upgrade`.

Both repositories must be clean and track the approved origin. Local edits,
local-only commits or diverged history stop the run with the repository path
and repair advice; Nimbus never stashes, resets or commits for you.

Approvals are separate: native DNF transactions, system changes and Chezmoi
apply each ask on their own. Unchanged checks need no approval. `--yes`
approves automation; it never forces file conflicts, confirms manual GUI
setup, or opts into SSH integration. Previews never request sudo.

## Update software

~~~sh
nimbus upgrade
nimbus upgrade --system --plan
nimbus sync --upgrade
~~~

`sync --upgrade` upgrades Nimbus first when needed, verifies and restarts the
executable, syncs configuration once, then runs Topgrade once. Its callback
is `nimbus upgrade --system`; there is no second apply. When DNF and system
Flatpak metadata are both current, the transaction and its snapshots are
skipped. Failed metadata checks stop the upgrade.

## Package sources

Selected RPMs install and upgrade only from their declared sources. A package
already installed from another repository gets a reviewed source-correction
plan, including a downgrade or reinstall when necessary. Nimbus stops if the
declared source cannot provide the package instead of falling back.

## Run records

Init, sync and upgrades keep private records under
`$XDG_STATE_HOME/nimbus/runs` (default `~/.local/state/nimbus/runs`). Records
identify the engine, machine, definitions commit, timings and outcome, and
exclude command output, error bodies, arguments and credentials. The latest
20 completed or abandoned records are retained; one record is limited to
64 KiB. Failures and verbose reports show the path.

## Output

Nimbus highlights success, pending work, failures and actions, and wraps text
to the terminal width. Pipes, redirected output and JSON stay plain. Set
`NO_COLOR=1` to disable colors; native tools keep their own output.

## Machine, shell and channel

The selector at `~/.config/nimbus/config.toml` records only the checkout,
machine, origin and channel. A machine manifest may set `shell = "bash"` or
`shell = "zsh"`; approve the change with sync and log out and back in.

Use `nimbus profiles`, `nimbus components` and `nimbus packages` to inspect
or change selections; their `--help` describes add/remove and plan options.
An approved selection edit writes the machine manifest before syncing.

`nimbus channel` shows the engine track and any checkout or repository
drift. Use `nimbus channel switch stable` or `nimbus channel switch develop`
to switch after confirmation. See [channel switching](Installation#channels).

## JSON

Read-only commands support JSON. Mutation with `--json` requires `--yes`;
the combined upgrade and channel switching do not support JSON.

[Finish setup](Postinstall) · [Troubleshooting](Troubleshooting)
