# Customize the setup

<!-- markdownlint-configure-file
{"MD033": {"allowed_elements": ["details", "summary"]}}
-->

The machine file records what Nimbus should install. A **profile** groups
software for a purpose, such as development. A **component** supplies one
feature, which can include packages, services and system files.

Choose the change needed for this machine. The commands below are examples,
not a checklist.

Profile, component and package commands edit the machine file and apply the
system changes after approval. Those edits stay as local Git changes.
Review, commit and push them before the next ordinary sync; Nimbus leaves
that part to you. `--plan` changes nothing; `--yes` skips approval.

[Profiles](#choose-profiles) · [Components](#choose-individual-components) ·
[Packages](#add-or-remove-a-package) ·
[System files](#keep-a-system-file-edit) ·
[Initial setup](#initial-setup-options)

## Choose profiles

~~~sh
nimbus profiles list
~~~

This shows available profiles and marks the ones your machine uses.

To preview adding the development profile:

~~~sh
nimbus profiles add development --plan
~~~

To apply the previewed selection:

~~~sh
nimbus profiles add development
~~~

Review the proposed changes and approve them. Follow the printed Chezmoi
refresh command to apply the profile to the dotfiles too. If Nimbus cannot
determine that command, `nimbus doctor` explains what needs attention.

Review the machine-file diff in the Nimbus checkout, then commit and push
the intended change. The next `nimbus sync` uses that saved selection.

To undo the selection, use `nimbus profiles remove development`, then review
and save that change in the same way. The required `common` profile stays.

Leaving off the name opens a picker: `nimbus profiles add` or
`nimbus profiles remove`. You can also supply several profile names.

## Choose individual components

~~~sh
nimbus components list
~~~

This shows components and what selected them. For example,
`nimbus components add docker --plan` previews explicitly selecting Docker;
remove `--plan` to apply it after approval.

`nimbus components remove docker` removes an explicit selection. If a
profile still requires Docker, it remains selected. Use
`nimbus components add` or `nimbus components remove` to choose in a picker.

## Add or remove a package

~~~sh
nimbus packages install ripgrep
~~~

This searches cached package information and opens a picker. Choose the
package, review the proposed change, then approve installation. If the cache
is missing, Nimbus reports that you need to refresh it.

`nimbus packages remove ripgrep` lets you select matching packages to remove
from the desired setup. If a profile supplies the package, Nimbus records an
exclusion for your machine. With no search term, `packages remove` shows all
selected packages.

Both commands accept `--plan` to preview without writing the selection or
changing installed software. The install picker searches RPM packages;
Flatpak selections can be edited in the machine or profile file.

## Understand what selected a package

~~~sh
nimbus why docker
~~~

This explains which profile or component selected Docker. It changes
nothing. You can ask about a package, profile or system resource too, such
as `nimbus why login-shell`.

## Check what Nimbus manages

`nimbus packages installed` shows explicitly installed packages and whether
Nimbus manages them. Add a search term, such as
`nimbus packages installed ripgrep`, to narrow the result.

`nimbus managed` shows packages Nimbus owns or can take over because they
match your selection. `nimbus unmanaged` shows manually installed packages
outside that ownership. Add `--all` to include packages that were present
before Nimbus took over.

<details>
<summary>Remove unneeded, unmanaged packages</summary>

~~~sh
nimbus sync --prune --plan
~~~

`--prune` (`-r`) adds eligible unmanaged packages to the removal plan.
Review that list before running `nimbus sync --prune` to apply it. Ordinary
sync does not perform this extra cleanup.

</details>

## Keep a system-file edit

If you edited a system file that Nimbus already manages, `files accept`
copies the reviewed content back into its source file in your checkout.
For example, if your selected setup manages `/etc/docker/daemon.json`:

~~~sh
nimbus files accept /etc/docker/daemon.json --plan
~~~

Inspect the diff, then run the same command without `--plan` to save it after
approval. `--yes` approves the capture without asking. The file must already
be managed by Nimbus; never capture passwords or other secrets into Git.

Review the resulting checkout edit before committing it. This command
captures the live file; it does not overwrite it with the old configuration.

<details>
<summary>Change your shell or edit definitions directly</summary>

Machine files live in `machines/` inside your Nimbus checkout. Set
`shell = "bash"` or `shell = "zsh"` in the relevant file, then check it with
`nimbus validate` and review `nimbus sync --plan`.

Commit and push your intended definition changes before ordinary sync
fetches updates. Apply with `nimbus sync`, then log out and back in for a
shell change.

</details>

## Initial setup options

To select the VM configuration without the machine question:

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/main/install.sh | bash -s -- --machine vm
~~~

The installer runs `nimbus init` for you. Init saves the selected machine,
previews its system changes, then installs the setup and initializes Chezmoi
for your personal settings.

If the engine is already installed, you can preview init directly:

~~~sh
nimbus init --checkout ~/.local/share/nimbus --machine vm --plan
~~~

Remove `--plan` only when you intend to apply that setup. `--checkout` chooses
the definitions folder; `--machine` chooses an existing machine in it.

`nimbus init --new NAME` opens a dialogue to create a new machine file.
Replace `NAME` with its ID. With `--new`, `--dotfiles URL` chooses its dotfiles
repository, while `--no-dotfiles` skips personal configuration.

`--onepassword-ssh` selects 1Password SSH integration during initial setup.
`--yes` approves automated setup, but passwords and file conflicts can still
prompt. `init --channel` records the channel; use `channel switch` to change
an installed engine's channel.

---

**[Previous: Everyday use](Commands)** |
**[Next: Fix a problem](Troubleshooting)**
