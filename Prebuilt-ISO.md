# Prebuilt ISO

Use the prepared Fedora image for a fresh installation with the Nimbus disk
layout. It installs Fedora; you install Nimbus afterwards.

## Get the image

Download the ISO and `SHA256SUMS` from
[Fedora ISO releases](https://github.com/Furyfree/fedora-iso/releases/latest).
In the download directory, verify before writing USB media:

~~~sh
sha256sum -c SHA256SUMS
~~~

Write the verified image with Fedora Media Writer. Follow the repository's
[installation instructions](https://github.com/Furyfree/fedora-iso#install)
for the disk-selection prompt.

> Review the target disk before confirming. Do not change Installation
> Destination after the prepared layout has been selected.

For manual partitioning or an existing dual-boot disk, follow the
[Fedora setup guide](Installation#fedora-setup). Check your machine's
[hardware and storage notes](Hardware) before changing partitions.

## Continue with Nimbus

Finish Fedora's account, passphrase and network prompts. Reboot, remove the
installation media, then [install Nimbus](Installation#install-nimbus).
