# Hardware

Reference for the owner's desktop and the general dual-boot layout. Follow
the Fedora disk layout in [Installation](Installation) for every Linux
installation.

[BIOS](#desktop-bios-msi-mpg-z690-edge-wifi) ·
[Storage](#desktop-storage) · [Boot and backups](#boot-encryption-and-backups)

## Desktop BIOS (MSI MPG Z690 EDGE WIFI)

Start from defaults, press **F7** for Advanced Mode. Change or check these;
leave matching values alone. Menu names vary with BIOS version.

| Menu | Setting | Value |
| --- | --- | --- |
| Settings > Advanced | BIOS CSM/UEFI Mode | UEFI |
| Settings > Advanced | MSI Driver Utility Installer | Disabled |
| Settings > Security > Secure Boot | Secure Boot | Enabled |
| Settings > Security > Secure Boot | Secure Boot Mode | Standard |
| Settings > Security > Secure Boot | Secure Boot Preset | Default / Standard |
| Settings > Security > Trusted Computing | Security Device Support | Enable |
| Settings > Security > Trusted Computing | TPM Device Selection | fTPM 2.0 |
| Settings > Security > Trusted Computing | SHA256 PCR Bank | Enabled |
| Settings > Security > Trusted Computing | Pending operation | None |
| OC > CPU Features | Intel Virtualization Tech / VT-D | Enabled |
| Settings > Advanced > PCIe/PCI Sub-system | Above 4G / Re-Size BAR | Enabled |
| Settings > Boot | MSI Fast Boot and Fast Boot | Disabled |
| Settings > Boot | Boot Option #1 | UEFI Hard Disk |

Keep the factory Secure Boot keys and do not clear the TPM. Leave XMP
disabled until the base installation is reliable. Inspect cooling and power
limits before changing them; a water-cooler preset can raise them
substantially. Preserve the storage mode (VMD/RAID/AHCI) the installed
systems use; changing it can stop Windows from booting.

Keep Secure Boot in its default configuration: Mode **Standard**, factory
keys, and the default preset. Do not switch to a Custom/Maximum Security
preset. MSI firmware with that combination has been observed to stop
exposing Secure Boot to Linux: `mokutil --sb-state` reports unsupported and
`bootctl` reports disabled (unsupported). MOK enrollment and signed kernels
work normally in Standard mode.

Set **UEFI Hard Disk Drive BBS Priorities > Boot Option #1** to the Fedora
entry and keep Windows Boot Manager available. After testing both systems,
save a profile to a FAT USB drive with **OC PROFILE > OC Profile Save to
USB** and record the BIOS version.

## Desktop storage

Linux is the primary system. Native Windows covers the remaining
applications and games; keep a separate SSD for testing Linux installations
on real hardware.

| Drive | Role | Layout |
| --- | --- | --- |
| Samsung 990 PRO 2 TB NVMe | Main Linux | Encrypted Btrfs + boot |
| Samsung 990 PRO 1 TB NVMe | Windows and apps | NTFS `C:` + boot/recovery |
| WD 1 TB NVMe | Windows games/data | NTFS `D:` |
| WD 500 GB NVMe | Linux testing | Per installation |
| Seagate 2 TB HDD | Bulk storage | NTFS |

Everyday rules:

- Give Linux the largest SSD; keep projects, games, containers and VMs there.
- Keep `Users`, `AppData`, `ProgramData` and `Program Files` in their normal
  Windows locations. Put large game libraries on `D:` through the
  application's own settings.
- Keep the two Windows SSDs independent; do not stripe or span them.
- Use the HDD for bulk storage only. It uses SMR recording.
- Keep important files off the testing SSD; use VMs for ordinary
  experiments and the physical SSD for graphics, suspend and boot tests.

## Boot, encryption and backups

Keep each operating system's EFI files on its own disk, including test
installations. Fedora is the default; Windows stays selectable. A test
installation must not replace the main Fedora boot files.

Linux uses LUKS2 with Secure Boot; the disk passphrase unlocks it and the
desktop session starts automatically. The only MOK key is NVIDIA's (see
[Postinstall tasks](Postinstall)).

The NAS is the backup destination. Keep ongoing backups for important files
from both systems; the internal HDD is not the sole backup. Store the
BitLocker recovery key outside the encrypted disk.

For the native Windows installation and WSL setup, the
[win-setup](https://github.com/Furyfree/win-setup) repository owns the
machine; Chezmoi owns its dotfiles.
