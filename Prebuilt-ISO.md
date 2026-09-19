# Prebuilt ISO

Install Fedora 44 with the supported partition layout in one pass, then run
the normal Nimbus install.

## What it is

The official Fedora 44 Everything/netinstall x86_64 ISO with a kickstart
injected by `mkksiso`. Signed boot binaries are untouched. It prefills
Danish/US keyboard, English (Denmark), Europe/Copenhagen, and the
workstation layout used by [Installation](Installation):

- EFI System Partition 1 GiB and ext4 `/boot` 2 GiB
- LUKS2 btrfs system volume with ten subvolumes: `root`, `home`,
  `snapshots`, `log`, `cache`, `swapfile`, `flatpak`, `windows`, `docker`,
  `containerd`

## What it does not automate

- The target disk: confirm it on the installer console with `YES`, or pass
  `inst.disk=/dev/sdX` on the kernel command line.
- The LUKS passphrase, root account, user, and network.

Do not open Installation Destination; changing it there replaces the
kickstart layout.

## Download and verify

Grab the newest release from
https://github.com/Furyfree/fedora-iso/releases/latest

Download `fedora-44-nimbus.iso` and `SHA256SUMS`, then verify:

~~~sh
sha256sum -c SHA256SUMS
~~~

The image is not Fedora-signed; verify it before flashing.

## Flash and install

Write the ISO to a USB stick with Fedora Media Writer or `dd`. Boot in UEFI
mode and keep Secure Boot enabled. The installer asks for the disk, then
runs the prefilled layout; finish the passphrase, account and network steps
yourself.

## ISO or manual?

Use the ISO on a fresh disk when you want the supported layout without
manual partitioning. Follow [Installation](Installation) instead when you
need a custom layout, an existing disk, or a dual-boot setup.

## Then install Nimbus

The ISO only installs Fedora. Reboot and run the install from
[Home](Home) to add Nimbus, its packages and the workstation configuration.
