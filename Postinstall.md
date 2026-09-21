# Postinstall tasks

Finish these tasks after installing and syncing Nimbus. Start with status;
run only the tasks applicable to your machine.

[Accounts](#account-and-desktop) · [Machine](#machine-identity) ·
[Boot](#boot-and-encryption) · [Network](#network) ·
[Applications](#local-agents-and-applications)

~~~sh
nimbus postinstall                # list tasks
nimbus postinstall status         # compact checklist
nimbus postinstall TASK --help    # what one task changes and checks
nimbus postinstall TASK --plan    # read-only preview
nimbus postinstall TASK           # run it
nimbus setup-notes                # show guidance and remember it
~~~

Completion is recorded only when verification passes. `--yes` approves
automation, never manual GUI readiness. `--mark-done` confirms a manual
prerequisite without installing anything and still verifies existing setup.
`--reset` clears that task's local evidence without undoing configuration.
Status rechecks native configuration, so old completion cannot hide missing
files. A stopped service can still be configured; a previous verification
is not proof that it is running now. Reboot and logout appear as notices.
`setup-notes --json` reads guidance without marking it seen.

## Account and desktop

### 1Password

`onepassword` guides 1Password's GUI prerequisites and verifies the selected
SSH/Git integration through Chezmoi. It never puts secrets in dotfiles.
`--diff` prints the private diff during guided setup.

### Account picture

`account-picture` registers `~/.config/noctalia/assets/profile-picture.jpg`
for the invoking user through AccountsService. Apply Chezmoi first.

### Lockscreen

`noctalia-lockscreen` restores the managed lockscreen layout after GUI
experiments. Run it in the unlocked desktop session with panels and the
lockscreen editor closed. It backs up settings privately, removes only
`lockscreen_widgets` overrides, and restarts Noctalia. Normal sync never does
this repair.

### Plugins

`noctalia-plugins` checks the enabled plugin selection against the running
shell and updates affected sources through Noctalia's native commands. Retry
after a failed download. Chezmoi and Noctalia own the selection.

`hyprland-plugins` sets up ScrollOverview through HyprPM. Apply Chezmoi first
so `~/.config/hypr/plugins.toml` supplies the selection, then run it inside
the active Hyprland session. HyprPM keeps its own trust and administrator
prompts.

### Fingerprint

`fingerprint` asks before activating an idle fprintd daemon or starting native
enrollment. Status never starts it. Existing enrollment can satisfy setup;
this does not establish that fingerprint login works in the greeter.

## Machine identity

`hostname` sets a persistent static name, `nimbus-<machine-id>`, through
`hostnamectl`. Close browsers first. NetworkManager keeps the static name
stable across Wi-Fi changes and reboots.

`voxtype` downloads the model named in the managed config
(`~/.config/voxtype/config.toml`, `[whisper].model`) and enables the user
service. Press `Super + D` to start and stop recording.

`tailscale-operator` grants your user permission to manage Tailscale. If
sign-in is needed it runs `sudo tailscale up --operator=USER`; approve and
follow the native browser link. Already signed-in machines only get
`sudo tailscale set --operator=USER`.

## Boot and encryption

Disk encryption stays Fedora's: the LUKS2 root unlocks with its passphrase,
shown by the Paper Dark boot theme. Nimbus enrolls no TPM policy and keeps no
key material. After the passphrase, greetd starts the Hyprland session
directly; the Noctalia greeter appears again after logout. The default
keyring is passwordless by design so applications do not prompt; 1Password
keeps its own unlock.

`nvidia-mok` preserves existing signing keys, rebuilds NVIDIA modules that do
not match the akmods certificate, refreshes the boot image and submits MOK
enrollment after approval. If the akmods signing key pair does not exist yet,
run `sudo kmodgenca -a` first. It is the only MOK key. Do not skip the blue
screen at the reboot: **Enroll MOK -> Continue -> Yes**, then verify with
`nvidia-smi` and `mokutil --sb-state`. The driver does not load until the key
is enrolled. Never type a MOK password into Nimbus.

## Network

`dtu-network` installs the reviewed DTU CAT CA bundle and creates a Nimbus
eduroam profile through NetworkManager, using manual credentials or a
1Password item UUID. Existing eduroam/DTUsecure profiles trigger a
keep-or-replace question that defaults to keep; `--yes` cannot bypass it.
NetworkManager stores the password in its root-only system connection file;
Nimbus keeps no copy. Previews and status are offline and never unlock
1Password.

## Local agents and applications

### Agent proxy

`agent-proxy` registers a localhost provider for the GitHub Copilot desktop
app. Apply Chezmoi first so Mise installs the agent CLIs. It builds the
checksum-pinned upstream source with a reviewed patch and registers the
provider through Copilot's own API and credential store. `sync --upgrade`
refreshes models after successful Topgrade updates.

Use `agent-proxy --uninstall` to remove the native installation, including
after deselecting Copilot. It preserves Copilot, credentials and configuration.
If Copilot is closed, follow the report to remove its stale provider entry.
`--reset` disables refresh without uninstalling.

### Zeron

`zeron` opts into the daemon. Without opt-in, sync offers native daemon
removal. Use `zeron --disable` to stop using the daemon; the GUI and native
credentials remain. `--reset` only clears task evidence.

### Application helpers

`copilot`, `wowup` and `proton-cachyos` run their native helper installers.
Start Steam once before Proton-CachyOS; ProtonPlus owns installation and
rolling updates. COPR helpers own downloads, verification and removal.

[Everyday commands](Commands) · [Troubleshooting](Troubleshooting)
