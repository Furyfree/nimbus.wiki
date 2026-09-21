# Fix a problem

<!-- markdownlint-configure-file
{"MD033": {"allowed_elements": ["details", "summary"]}}
-->

Start with the check that matches the problem. These inspection commands
report what they find; they do not repair the computer.

## Check the computer and configuration

~~~sh
nimbus doctor
~~~

Doctor checks the host and selected checkout, then explains failed checks
and possible fixes. Run it when setup or sync stops unexpectedly.

`nimbus status` summarizes pending system changes. Use `nimbus sync --plan`
to see the proposed changes and what blocks them.

If you edited definitions, `nimbus validate` checks their syntax, references
and all machine selections. It does not install anything or prove the
configuration works on hardware.

`nimbus version` reports the installed engine version. `nimbus --version`
is the shortcut. Check it when a command differs from these instructions.

## Sync stops on a repository

If the message says a newer Nimbus engine is available, use
`nimbus sync --upgrade` to update it and continue with sync.

If the message names local edits or diverged history, inspect the checkout
it names with `git status` from that directory. Commit and push changes you
intend to keep, then retry. Nimbus will not stash, discard or commit them.

Selection commands deliberately leave changes in your machine file. See
[keeping selection changes](Customization#choose-profiles).

## Wrong channel or drift

~~~sh
nimbus channel
~~~

This shows whether the saved channel, checkout branch and engine package
source agree. If they do not, use `nimbus channel switch stable` or
`nimbus channel switch develop` for the channel you intend to use.

If the installed engine does not yet have `channel switch`, run
`./install.sh --channel stable` or `./install.sh --channel develop` from the
Nimbus checkout. Switching requires a clean checkout and compatible state.

If stable cannot read state written by develop, stay on develop until a
compatible stable release is available. Do not edit state files to bypass
that check.

## MOK needs sudo or is unenrolled

If status says "Previously verified", Nimbus cannot currently recheck the
certificate without authentication. Run `nimbus postinstall nvidia-mok` to
review and approve that check.

For missing keys or enrollment, follow the
[NVIDIA setup steps](Postinstall-tasks#nvidia-and-disk-unlock). Enrollment
alone does not prove the driver loads; check with `nvidia-smi` afterwards.

## Lockscreen layout after GUI experiments

Run this in your unlocked Noctalia desktop, with its panels and lockscreen
editor closed:

~~~sh
nimbus postinstall noctalia-lockscreen --plan
~~~

If the preview matches the repair you want, rerun without `--plan`. Nimbus
backs up settings, removes only lockscreen layout overrides and restarts
Noctalia. Your applications stay open; the bar briefly disappears.

Backups are private files under `~/.local/state/nimbus` by default. Do not
commit or share them. If Noctalia fails to restart, run `noctalia --daemon`
from a desktop terminal.

## Boot and session recovery

If the graphical disk-unlock prompt fails, try the rescue entry under
**Previous kernels**. To try a text prompt, press `e` on the default GRUB
entry and remove `rhgb` for that boot. You still need the disk passphrase.

If the desktop fails, press `Ctrl + Alt + F3` for a text login. Correct the
relevant configuration, preview it, then apply. If Fedora cannot boot, use
Fedora rescue tools or installation media.

Snapshots do not replace backups. Nimbus does not automatically roll back;
boot files, EFI entries, home directories and application data outside the
root snapshot need separate recovery. Test a restore in a disposable VM
before relying on it.

<details>
<summary>Find configuration, run records and snapshots</summary>

`~/.config/nimbus/config.toml` records your machine, checkout and channel.
The default checkout is `~/.local/share/nimbus`.

`~/.local/state/nimbus/runs` contains private run records for init, sync and
upgrades. Failure reports also show the relevant record path. Records
contain timing and outcomes, not captured command output or credentials.

`~/.local/state/nimbus` also holds setup acknowledgments and notes. If you
set `XDG_STATE_HOME`, use that directory instead of `~/.local/state`.
Nimbus records verified system changes under `/var/lib/nimbus`.

Snapper aims to retain six snapshots around system changes. Pair and active
snapshot rules may keep more; the number is not a disk-space limit.

</details>

---

**[Previous: Customize your setup](Customization)** |
**[Next: Return to the start](Home)**
