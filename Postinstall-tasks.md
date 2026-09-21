# Postinstall tasks

Use `nimbus postinstall status` to see what the machine still needs. Each
task below supports `--plan` for a preview before applying it.

[1Password](#1password) · [NVIDIA](#nvidia-and-disk-unlock) ·
[Desktop](#desktop) · [Network](#network-and-hostname) ·
[Applications](#applications-and-agents) · [Task records](#task-records)

## 1Password

~~~sh
nimbus postinstall onepassword
~~~

Follow the prompts to sign in, unlock 1Password and enable its desktop CLI
integration. Nimbus can then verify the connection and apply the selected
SSH/Git integration through Chezmoi.

SSH integration is an explicit choice; `--yes` does not enable it for you.
Use `--diff` if you want to see the full private configuration diff before
applying it.

## NVIDIA and disk unlock

The disk still unlocks with its Fedora encryption passphrase. Nimbus does
not add TPM unlocking. After unlocking, the desktop starts automatically;
1Password retains its own unlock.

On NVIDIA machines, the driver needs its signing key enrolled in Secure
Boot. Start the guided task when status asks for it:

~~~sh
nimbus postinstall nvidia-mok
~~~

It preserves existing signing keys, rebuilds modules when needed and offers
key enrollment. If the signing key pair is missing, run `sudo kmodgenca -a`
first, then retry. The guided helper still needs a real installation trial;
verify the driver after reboot.

At reboot, choose **Enroll MOK -> Continue -> Yes** in the blue enrollment
screen. Enter its password only in the native enrollment prompt, never into
Nimbus. Afterwards, rerun the task to verify enrollment and use `nvidia-smi`
to check the driver. `mokutil --sb-state` reports Secure Boot's state.

## Desktop

### Account picture

`nimbus postinstall account-picture` registers the picture supplied by your
dotfiles as your account picture. Apply your dotfiles first.

### Fingerprint

`nimbus postinstall fingerprint` checks enrollment and starts enrollment
when needed. Approve activation of the fingerprint service when prompted.
Enrollment alone does not confirm that fingerprint login works.

### Noctalia plugins

`nimbus postinstall noctalia-plugins` installs missing enabled plugins.
Run it inside your Noctalia session. Your dotfiles and Noctalia settings
choose which plugins to enable.

### Hyprland plugins

`nimbus postinstall hyprland-plugins` installs the selected plugins through
HyprPM, including ScrollOverview. Apply your dotfiles first, then run it in
the active Hyprland session and follow HyprPM's prompts.

### Dictation

`nimbus postinstall voxtype` downloads your configured speech model and
enables dictation at login. The download can exceed a gigabyte. Use your
configured dictation shortcut to try it once setup finishes.

### Lockscreen

`nimbus postinstall noctalia-lockscreen` restores the layout from your
managed settings after GUI experiments. Use the
[lockscreen repair instructions](Troubleshooting#lockscreen-layout-after-gui-experiments)
before running it.

## Network and hostname

### Computer name

`nimbus postinstall hostname` applies the hostname from the machine file.
Close browsers first, then reopen them afterwards with their usual profiles.

### Tailscale

`nimbus postinstall tailscale-operator` lets your user manage Tailscale.
If the machine needs sign-in, follow the browser link. An already signed-in
machine only needs the operator setting; a stopped connection stays stopped.

### DTU eduroam

`nimbus postinstall dtu-network` configures eduroam using DTU's reviewed
certificate bundle. Enter credentials through the guided flow, or add
`--onepassword-item ITEM_UUID` to read username/password fields from that
1Password item after approval.

If another eduroam or DTUsecure profile exists, Nimbus asks whether to keep
or replace it. Keeping it is the default, including with `--yes`.
NetworkManager stores the password; Nimbus keeps no copy.

You can configure this off campus and connect later. A completed setup check
does not prove that campus Wi-Fi or Internet access works.

## Applications and agents

### Copilot

`nimbus postinstall copilot` runs the selected installer helper for the
GitHub Copilot desktop app. Sign in through the app after installation.

### Agent proxy

`nimbus postinstall agent-proxy` connects Copilot to your local agents.
Apply your dotfiles first so the agent tools are installed. Follow the
registration prompts; `sync --upgrade` refreshes models after updates.

`nimbus postinstall agent-proxy --uninstall` removes the proxy and its
services while keeping Copilot, credentials and configuration. With Copilot
closed, the report may ask you to remove its old provider entry later.

`nimbus postinstall agent-proxy --reset` disables automatic model refresh
without uninstalling the services.

### Zeron

`nimbus postinstall zeron` opts into its background service. Without that
opt-in, sync offers to remove the background service.

`nimbus postinstall zeron --disable` removes the service and clears the
opt-in. It keeps the GUI and native credentials.

### WoWUp

`nimbus postinstall wowup` installs WoWUp CurseForge through its helper.
Configure addons inside WoWUp; Nimbus does not manage your addon settings.

### Proton-CachyOS

`nimbus postinstall proton-cachyos` opens the setup flow for Proton-CachyOS
Latest. Start Steam once and close games first. ProtonPlus manages the runner
and its updates.

## Task records

For `onepassword`, `nvidia-mok`, `proton-cachyos` and `fingerprint`,
`--mark-done` checks existing setup without installing or configuring it.
For example, `nimbus postinstall onepassword --mark-done` can still request
1Password authorization to verify the setup.

Standard tasks support `--reset` to forget Nimbus's completion record.
It does not undo configuration or restore backups. The agent proxy has the
separate reset behavior described above; Zeron uses `--disable` instead.

`--yes` approves automation but cannot complete GUI sign-in or manual
hardware steps. Use `nimbus postinstall TASK --help` for a task's options.

---

**[Back: Finish setup](Postinstall)** |
**[Next: Recheck setup](Postinstall#recheck-setup)**
