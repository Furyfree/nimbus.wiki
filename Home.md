# Nimbus

Nimbus installs and maintains this Fedora workstation: the selected software,
root-owned system files, drift, and approved changes with a preview first.
The target is Fedora 44 on x86_64, with Hyprland and Noctalia.

Chezmoi owns user configuration and Mise tools. COPR owns packaging. Topgrade
runs the update workflow. Nimbus connects these tools where needed.

## Requirements

- Fedora 44 x86_64 installed per [Installation](Installation), UEFI and
  Secure Boot enabled on hardware
- A normal user with sudo; run Nimbus as that user, never as root

## Install

Prefer a ready partition layout? Install Fedora from the
[prebuilt ISO](Prebuilt-ISO) first, then continue here.

Stable (follows `main`):

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/main/install.sh | bash
~~~

Develop (follows the `develop` branch and its COPR project):

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/develop/install-develop.sh | bash
~~~

The first run asks for the machine name: `desktop`, `laptop` or `vm`. Nimbus
shows the installation plan and asks before applying it. Reruns reuse the
saved machine; choose explicitly with `bash -s -- --machine vm`.

Switch channels from the checkout at any time; the installer moves the
branch, engine and repository together:

~~~sh
./install.sh --channel develop
./install.sh --channel stable
~~~

`nimbus channel` shows the current track and any drift. A develop machine
always returns to stable with a normal upgrade.

## Everyday commands

| Task | Command |
| --- | --- |
| See what needs attention | `nimbus status` |
| Preview system changes | `nimbus sync --plan` |
| Apply system changes | `nimbus sync` |
| Update installed software | `nimbus upgrade` |
| Update Nimbus, sync once, then upgrade | `nimbus sync --upgrade` |
| List setup tasks | `nimbus postinstall --help` |
| Check remaining setup | `nimbus postinstall status` |
| Review setup guidance | `nimbus setup-notes` |
| Diagnose a problem | `nimbus doctor` |
| Show the engine channel | `nimbus channel` |

See [Commands](Commands) for plans, approvals, updates and state, and
[Postinstall tasks](Postinstall) for guided setup.

## More

- [Installation](Installation): Fedora choices and disk layout
- [Commands](Commands): the everyday workflow
- [Postinstall tasks](Postinstall): hostname, dictation, FDE, MOK and more
- [Hardware](Hardware): BIOS, storage and dual boot
- [Troubleshooting](Troubleshooting): common problems and recovery limits

Contracts, ownership and security live in
[SPEC.md](https://github.com/Furyfree/nimbus/blob/main/docs/SPEC.md). Open
work and deferred scope live in
[ROADMAP.md](https://github.com/Furyfree/nimbus/blob/main/docs/ROADMAP.md).
