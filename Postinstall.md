# Postinstall tasks

Guided setup that runs after Nimbus itself is installed and synced. Each task
previews its native changes, asks for approval, and verifies completion.

~~~sh
nimbus postinstall                # list tasks
nimbus postinstall status         # compact checklist
nimbus postinstall TASK --help    # what one task changes and checks
nimbus postinstall TASK --plan    # read-only preview
nimbus postinstall TASK           # run it
nimbus setup-notes                # all applicable guidance, read-only
~~~

Completion is recorded only when verification passes. `--yes` approves
automation, never manual GUI readiness. `--mark-done` confirms a manual
prerequisite without installing anything and still verifies existing setup.
`--reset` clears that task's local evidence without undoing configuration.
Status rechecks native configuration, so old completion cannot hide missing
files. Reboot and logout requirements appear as notices.

## Account and desktop

`onepassword` guides 1Password's GUI prerequisites and verifies the selected
SSH/Git integration through Chezmoi. It never puts secrets in dotfiles.
`--diff` prints the private diff during guided setup.

`account-picture` registers `~/.config/noctalia/assets/profile-picture.jpg`
for the invoking user through AccountsService. Apply Chezmoi first.

`noctalia-lockscreen` restores the managed lockscreen layout after GUI
experiments. Run it in the unlocked desktop session with panels and the
lockscreen editor closed. It backs up settings privately, removes only
`lockscreen_widgets` overrides, and restarts Noctalia. Normal sync never does
this repair.

`noctalia-plugins` checks the enabled plugin selection against the running
shell and updates affected sources through Noctalia's native commands. Retry
after a failed download. Chezmoi and Noctalia own the selection.

`hyprland-plugins` sets up ScrollOverview through HyprPM. Apply Chezmoi first
so `~/.config/hypr/plugins.toml` supplies the selection, then run it inside
the active Hyprland session. HyprPM keeps its own trust and administrator
prompts.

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

`fde` inspects the LUKS2, TPM2 and Secure Boot state read-only. Step 1 builds a
signed Unified Kernel Image through Fedora's shim and, under Secure Boot,
requests MOK enrollment; reboot into the image, then run the task again. Step 2
binds the TPM policy and keeps the passphrase as the fallback. Status reports
the recorded policy, offers renewal when measurements change, and `--remove`
wipes only Nimbus's recorded enrollment. Sync and upgrades never enroll
automatically.

`nvidia-mok` preserves existing signing keys, rebuilds NVIDIA modules that do
not match the akmods certificate, refreshes the boot image and submits MOK
enrollment after approval. If the akmods signing key pair does not exist yet,
run `sudo kmodgenca -a` first. When `fde` also requests a MOK key, use the
same temporary password for each import so one MOK manager session enrolls
both at the next boot. Desktop only. Confirm at reboot under
**Enroll MOK -> Continue -> Yes**, then verify with `nvidia-smi` and
`mokutil --sb-state`. Never type a MOK password into Nimbus.

## Network

`dtu-network` installs the reviewed DTU CAT CA bundle and creates a Nimbus
eduroam profile through NetworkManager, using manual credentials or a
1Password item UUID. Existing eduroam/DTUsecure profiles trigger a
keep-or-replace question that defaults to keep; `--yes` cannot bypass it.
NetworkManager stores the password in its root-only system connection file;
Nimbus keeps no copy. Previews and status are offline and never unlock
1Password.

## Local agents and applications

`agent-proxy` registers a localhost provider for the GitHub Copilot desktop
app. Apply Chezmoi first so Mise installs the agent CLIs. It builds the
checksum-pinned upstream source with a reviewed patch and registers the
provider through Copilot's own API and credential store. `sync --upgrade`
refreshes models after successful Topgrade updates.

`copilot`, `wowup` and `proton-cachyos` run their native helper installers.
Start Steam once before Proton-CachyOS; ProtonPlus owns installation and
rolling updates. COPR helpers own downloads, verification and removal.
