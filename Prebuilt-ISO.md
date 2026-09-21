# Install from the prebuilt ISO

The prepared Fedora image includes the Nimbus disk layout. Install Fedora
from it, then return to the Nimbus install commands.

## Get the image

Download the ISO and `SHA256SUMS` from
[Fedora ISO releases](https://github.com/Furyfree/fedora-iso/releases/latest).
In the download directory, verify before writing USB media:

~~~sh
sha256sum -c SHA256SUMS
~~~

The checksum checks that your downloaded image matches the release. Continue
only when the check for your image says `OK`.

## Install Fedora

Write the verified image to a USB drive with Fedora Media Writer. Boot that
drive in UEFI mode. Follow the repository's
[installation instructions](https://github.com/Furyfree/fedora-iso#install)
for the disk-selection prompt.

> Review the target disk before confirming. Do not change Installation
> Destination after the prepared layout has been selected.

For manual partitioning or an existing dual-boot disk, follow the
[manual Fedora guide](Manual-Fedora). Check the machine's
[hardware and storage notes](Hardware) before changing partitions.

## Continue with Nimbus

Finish Fedora's account, passphrase and network prompts. Reboot and remove
the installation media. Your next step is to install Nimbus from a terminal.

---

**[Back: Installation](Installation)** |
**[Next: Install Nimbus](Installation#install-nimbus)**
