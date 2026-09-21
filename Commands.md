# Everyday use

Run Nimbus from a terminal as the normal user. It remembers the machine and
checkout, so the current directory does not matter.

| Command | Use it to |
| --- | --- |
| `nimbus sync` | Fetch and apply the selected setup |
| `nimbus sync --upgrade` | Update Nimbus, sync, then update software |
| `nimbus upgrade` | Run software updates through Topgrade |

[Preview](#preview-changes) · [Sync](#apply-the-setup) ·
[Updates](#sync-and-update) · [Channels](#choose-stable-or-develop) ·
[Options](#options-and-output) · [Browser](#open-a-browser-or-webapp)

## Check what needs attention

~~~sh
nimbus status
~~~

This compares the selected setup with the computer and reports missing
packages, pending settings and anything blocking sync. It changes nothing.

## Preview changes

~~~sh
nimbus sync --plan
~~~

`--plan` (`-p`) shows proposed changes using local files and cached package
information. It changes nothing, downloads nothing and does not ask for
sudo. Add `--verbose` for the full details.

## Apply the setup

~~~sh
nimbus sync
~~~

Sync fetches the Nimbus and dotfiles repositories, makes software and system
settings match the selection, then applies the dotfiles through Chezmoi.
It asks for sudo and approval before applying the system changes.

Sync can install or remove software to match the selection. General software
updates need `--upgrade`. If a newer Nimbus engine is available, sync stops
and asks for that option. [Local checkout edits](Troubleshooting#sync-stops-on-a-repository)
also need resolving before sync can continue.

## Sync and update

~~~sh
nimbus sync --upgrade
~~~

This is the full maintenance run: update Nimbus and restart into it when
needed, sync the setup, then run Topgrade once. Topgrade updates software
through the tools enabled in its configuration.

`nimbus sync --upgrade --plan` previews this workflow using local information.
It cannot show changes that a later download will introduce.

## Update software only

~~~sh
nimbus upgrade
~~~

This starts Topgrade with its configuration and prompts. It does not run the
full Nimbus and dotfiles sync. `nimbus upgrade --plan` shows the Topgrade
command it would run, rather than a list of pending software updates.

For system packages and system-wide Flatpaks only:

~~~sh
nimbus upgrade --system
~~~

Topgrade also uses this command for its Nimbus system update step. Add
`--plan` to preview system updates or `--yes` to approve them automatically.
Plain `nimbus upgrade` does not accept `--yes`; pass Topgrade's own options
after `--`. For example, `nimbus upgrade -- --help` shows its help.

## Choose stable or develop

~~~sh
nimbus channel
~~~

This shows the saved channel and checks that the checkout and package source
agree. Stable follows releases; develop follows ongoing work.

To switch to develop:

~~~sh
nimbus channel switch develop
~~~

To return to stable:

~~~sh
nimbus channel switch stable
~~~

The switch asks for approval before changing the checkout and engine
package. It does nothing if they already match. Run `nimbus sync` afterwards
to apply the setup. Local edits and incompatible older state block a switch.

Older releases may lack `channel switch`. Check `nimbus version` and
`nimbus channel --help`; the [installer fallback](Troubleshooting#wrong-channel-or-drift)
covers those installations.

## Options and output

`--help` (`-h`) explains a command's options, for example
`nimbus sync --help`. Run `nimbus` for the command list.

`--yes` (`-y`) approves automated changes where supported. With
`sync --upgrade`, that includes Topgrade. Passwords, file conflicts and
manual sign-in can still need input.

`nimbus status --json` (`-j`) returns structured output for scripts. Applying
changes with JSON, such as `nimbus sync --json --yes`, still needs `--yes`.
Channel switching, browser launches, Topgrade upgrades and `sync --upgrade`
do not support JSON output.

`nimbus sync --plan --machine vm` previews the VM selection against this
computer; it does not connect to a VM or change the saved selection.
`--checkout /path/to/nimbus` selects another local definitions checkout.

## Open a browser or webapp

`nimbus launch browser` opens the configured browser. Add a URL to open a
page, or `--private` for a private window:

~~~sh
nimbus launch browser --private https://example.org
~~~

`nimbus launch webapp https://example.org` opens an app-style window using a
supported browser. It also accepts `--private`.

---

**[Previous: Finish setup](Postinstall)** |
**[Next: Customize the setup](Customization)**
