# Installation

Install **Fedora 44 Everything/netinstall, x86_64**, from official Fedora
media. Boot in **UEFI** mode and keep Secure Boot enabled on hardware with
its default settings; do not select a vendor Custom/Maximum Security preset
(see [Hardware](Hardware)).

Alternatively, the [prebuilt ISO](Prebuilt-ISO) installs the same layout
without the manual partitioning steps below.

[Fedora setup](#fedora-setup) · [Install Nimbus](#install-nimbus) ·
[First boot](#first-boot) · [Channels](#channels)

## Fedora setup

Run Nimbus as a normal administrator user, never as root. For a manual
Fedora installation, follow these installer sections in order.

### 1. Keyboard

**Danish**, then **English (US)**. Test the keys used in your passwords.

### 2. Installation Source

Network source: **Closest mirror**. Leave additional repositories empty.
If the source cannot load, enable networking in step 6 first.

### 3. Installation Destination

Choose **Advanced Custom (Blivet-GUI)** and use **GPT**.

#### Boot partitions

Device type: **Partition**. Leave labels empty.

| Filesystem | Mountpoint | Size | Encrypt |
| --- | --- | --- | --- |
| EFI System Partition (FAT32) | `/boot/efi` | 1 GiB | No |
| ext4 | `/boot` | 2 GiB | No |

#### Encrypted system volume

Device type: **Btrfs Volume**. Leave **Mountpoint** empty.

| Filesystem | Name / label | Size | Encrypt | Sector size |
| --- | --- | --- | --- | --- |
| btrfs | `fedora` | Remaining | Yes, LUKS2 | Automatic |

#### Subvolumes

Device type: **Btrfs Subvolume**, filesystem **btrfs**. Create all entries
directly inside `fedora`, as siblings, using these names without `@` prefixes.

| Name | Mountpoint | Size | Encrypt |
| --- | --- | --- | --- |
| `root` | `/` | Shared | Inherited |
| `home` | `/home` | Shared | Inherited |
| `snapshots` | `/.snapshots` | Shared | Inherited |
| `log` | `/var/log` | Shared | Inherited |
| `cache` | `/var/cache` | Shared | Inherited |
| `swapfile` | `/var/swap` | Shared | Inherited |
| `flatpak` | `/var/lib/flatpak` | Shared | Inherited |
| `windows` | `/var/lib/nimbus/windows` | Shared | Inherited |
| `docker` | `/var/lib/docker` | Shared | Inherited |
| `containerd` | `/var/lib/containerd` | Shared | Inherited |

### 4. Language Support

**English (Denmark)**.

### 5. Software Selection

Base environment: **Fedora Custom Operating System**. Select only:

- **Standard**
- **Common NetworkManager Submodules**
- **Guest Agents** for a VM only

### 6. Network & Host Name

Enable Ethernet or Wi-Fi and set the hostname.

### 7. Time & Date

**Europe/Copenhagen**, with network time enabled.

### 8. Root Account

Enable the root account and set a password. Leave root SSH access disabled.

### 9. User Creation

Create your normal user, require a password and select **Make this user
administrator**.

### 10. Begin Installation

Review the partition changes, then choose **Begin Installation**. When done,
reboot and remove the installation media.

## Install Nimbus

Run in an interactive terminal as your normal user:

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/main/install.sh | bash
~~~

For develop:

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/develop/install-develop.sh | bash
~~~

Choose `desktop`, `laptop` or `vm` when asked. Nimbus shows its plan before
applying system changes. A rerun reuses your saved machine; append
`bash -s -- --machine vm` in place of `bash` to choose explicitly.

## First boot

Follow the closing report: complete any pre-reboot task, reboot when asked,
and enter the disk passphrase. Greetd starts Hyprland; after logout you see
the Noctalia greeter. Continue with [Postinstall](Postinstall).

If you use NVIDIA, complete the [MOK steps](Postinstall#boot-and-encryption)
before expecting the driver to load.

## Channels

Check your current selection with `nimbus channel`. Switch from any directory:

~~~sh
nimbus channel switch develop
nimbus channel switch stable
~~~

Nimbus asks for confirmation, then uses your saved checkout's installer to
move the branch, engine and package repository together. An already aligned
channel does nothing. Run `nimbus sync` after switching to reconcile the
workstation.

The installer refuses local checkout changes and incompatible applied state.
A stable release at or above the develop version permits return through a
normal upgrade; an older stable engine may not be compatible.

If your installed engine predates `channel switch`, run
`./install.sh --channel stable` or `./install.sh --channel develop` from the
Nimbus checkout.

[Next: finish setup](Postinstall)
