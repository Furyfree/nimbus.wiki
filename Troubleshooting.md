# Troubleshooting

Start with these read-only checks:

~~~sh
nimbus doctor
nimbus status
~~~

| Symptom | Check |
| --- | --- |
| Sync stops before applying | [Repository checks](#sync-stops-on-a-repository) |
| Engine and checkout disagree | [Channel drift](#wrong-channel-or-drift) |
| NVIDIA driver does not load | [MOK enrollment](#mok-needs-sudo-or-is-unenrolled) |
| Unlock prompt is missing | [Boot recovery](#boot-and-session-recovery) |
| Lockscreen layout is wrong | [Lockscreen repair](#lockscreen-layout-after-gui-experiments) |

## Sync stops on a repository

Plain sync stops when a newer Nimbus engine exists:

~~~sh
nimbus sync --upgrade
~~~

Dirty, diverged or locally edited checkouts stop the run with the repository
path. Commit, push or discard your changes yourself; Nimbus never stashes,
resets or commits. Check `git -C <checkout> status` for the named repository.

## Wrong channel or drift

~~~sh
nimbus channel
./install.sh --channel stable
./install.sh --channel develop
~~~

The selector records the channel; the installer moves the checkout branch,
engine and package repository together. On the first sync with a compatible
engine, a schema-1 selector migrates to schema 2 on stable, preserving the
checkout, machine and origin. The preview announces it; `--plan` does not
write the migration.

## MOK needs sudo or is unenrolled

`nimbus postinstall status` may label a previously verified certificate
"Previously verified" and show `nimbus postinstall nvidia-mok`. Run that as
your normal user to request the read-only sudo check; completion stays in
your own local state. If the signing key pair does not exist yet, generate it
with `sudo kmodgenca -a`, then retry; missing certificates stay blocked until
then.

## Lockscreen layout after GUI experiments

~~~sh
nimbus postinstall noctalia-lockscreen --plan
nimbus postinstall noctalia-lockscreen
~~~

Run it inside the unlocked Noctalia session with panels and the lockscreen
editor closed. It backs up settings under
`${XDG_STATE_HOME:-~/.local/state}/nimbus/` (private; never commit or share
them) and removes only `lockscreen_widgets` overrides. If Noctalia fails to
restart, run `noctalia --daemon` from a desktop terminal.

## Boot and session recovery

If the graphical unlock prompt fails, try the rescue entry under Previous
kernels. Alternatively, press `e` on the default GRUB entry and remove `rhgb`
for that boot to use a console prompt. Keep your disk passphrase available.

For a broken desktop, try `Ctrl + Alt + F3` to log in through a TTY. Correct
the relevant Nimbus definition or dotfile, review the plan, then apply.
Fedora rescue tools or installation media are needed when the system cannot
boot. Nimbus does not provide automatic rollback.

## Recovery limits

Native Snapper creates bounded snapshots around system changes, with a
six-snapshot retention target. Native pair and active-snapshot rules can
keep more; this is not a disk-space cap. Boot files, EFI entries, user data
and native application state are outside snapshots, and there is no automatic
rollback. The LUKS passphrase and Fedora's GRUB entries remain the fallback
boot path. Test recovery behavior on a disposable system before relying on
it.

## Where things live

| What | Location |
| --- | --- |
| Selector (identity, channel) | `~/.config/nimbus/config.toml` |
| Definitions checkout | `~/.local/share/nimbus` |
| User state (notes, task evidence, notices) | `$XDG_STATE_HOME/nimbus` |
| Run records | `$XDG_STATE_HOME/nimbus/runs` |
| Verified operations (receipts) | `/var/lib/nimbus` |

[Command reference](Commands) · [Postinstall tasks](Postinstall)
