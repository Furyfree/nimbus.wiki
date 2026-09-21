# Hardware

<!-- markdownlint-configure-file
{"MD033": {"allowed_elements": ["details", "summary"]}}
-->

Use these notes before installing on the desktop or changing its disks.
The BIOS settings below are for the MSI MPG Z690 EDGE WIFI; skip that section
on other machines.

Keep your disk passphrase and recovery keys available. Return to the
installation guide when the machine and target disk are ready.

## Desktop BIOS (MSI MPG Z690 EDGE WIFI)

Start from defaults, press **F7** for Advanced Mode. Change or check these;
leave matching values alone. Menu names vary with BIOS version.

<details>
<summary>Open the desktop BIOS settings</summary>

| Menu | Setting | Value |
| --- | --- | --- |
| Settings > Advanced | BIOS CSM/UEFI Mode | UEFI |
| Settings > Advanced | MSI Driver Utility Installer | Disabled |
| Settings > Security > Secure Boot | Secure Boot | Enabled |
| Settings > Security > Secure Boot | Secure Boot Mode | Standard |
| Settings > Security > Secure Boot | Secure Boot Preset | Default / Standard |
| Settings > Security > Trusted Computing | Security Device Support | Enable |
| Settings > Security > Trusted Computing | TPM Device Selection | TPM 2.0 |
| Settings > Security > Trusted Computing | SHA256 PCR Bank | Enabled |
| Settings > Security > Trusted Computing | Pending operation | None |
| OC > CPU Features | Intel Virtualization Tech / VT-D | Enabled |
| Settings > Advanced > PCIe/PCI Sub-system | Above 4G / Re-Size BAR | Enabled |
| Settings > Boot | MSI Fast Boot and Fast Boot | Disabled |
| Settings > Boot | Boot Option #1 | UEFI Hard Disk |

</details>

Keep Secure Boot in **Standard** mode with its factory keys and default
preset. Do not clear the TPM. A Custom/Maximum Security preset has prevented
this board from exposing Secure Boot to Linux.

Leave XMP disabled until installation is reliable. Check cooling and power
limits before changing them. Keep the installed storage mode (VMD/RAID/AHCI);
changing it can stop Windows from booting.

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

Keep the Windows SSDs independent. Leave Windows system and user folders in
their normal locations; move game libraries through the application's own
settings. Use the HDD for bulk storage, not your only backup.

Keep important files off the testing SSD. Use VMs for ordinary experiments
and the testing SSD for graphics, suspend and boot trials.

## Boot, encryption and backups

Keep each operating system's EFI files on its own disk, including test
installations. Fedora is the default; Windows stays selectable. A test
installation must not replace the main Fedora boot files.

Linux uses LUKS2 with Secure Boot; the disk passphrase unlocks it and the
desktop session starts automatically. The only MOK key is NVIDIA's (see
[NVIDIA setup](Postinstall-tasks#nvidia-and-disk-unlock)).

The NAS is the backup destination. Keep ongoing backups for important files
from both systems; the internal HDD is not the sole backup. Store the
BitLocker recovery key outside the encrypted disk.

For the native Windows installation and WSL setup, the
[win-setup](https://github.com/Furyfree/win-setup) repository owns the
machine; Chezmoi owns its dotfiles.

---

**[Back: Installation](Installation)** |
**[Next: Prepared ISO](Prebuilt-ISO)**
