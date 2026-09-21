# Nimbus

Your Fedora workstation, from first boot to everyday maintenance.

Nimbus installs selected software, manages system configuration and shows
changes before asking you to apply them. It targets Fedora 44 x86_64 with
Hyprland and Noctalia. Chezmoi handles your dotfiles; Topgrade handles updates.

## Start here

| You want to... | Go to |
| --- | --- |
| Set up a fresh machine | [Installation](Installation) |
| Use the prepared Fedora image | [Prebuilt ISO](Prebuilt-ISO) |
| Sync or update an installed system | [Commands](Commands) |
| Finish account, driver or desktop setup | [Postinstall](Postinstall) |
| Check BIOS settings or disk layout | [Hardware](Hardware) |
| Find a failure or recover | [Troubleshooting](Troubleshooting) |

## Already installed?

~~~sh
nimbus status             # what needs attention
nimbus sync --plan        # review system changes
nimbus sync               # apply after approval
nimbus sync --upgrade     # update Nimbus, sync, then upgrade software
~~~

After an installation or reboot, start with:

~~~sh
nimbus postinstall status
nimbus setup-notes
~~~

`setup-notes` remembers which guidance you have seen. It does not run the
setup tasks for you.

## About the project

[Source](https://github.com/Furyfree/nimbus) ·
[Open work](https://github.com/Furyfree/nimbus/blob/main/docs/TASKS.md) ·
[Behavior contracts](https://github.com/Furyfree/nimbus/blob/main/docs/SPEC.md)
