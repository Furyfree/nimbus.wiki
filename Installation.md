# Install Fedora and Nimbus

## Install Fedora

Start with the [prepared Fedora ISO](Prebuilt-ISO). It sets up Fedora 44
with the Nimbus disk layout; Nimbus itself comes next.

For another installation route, use [manual Fedora setup](Manual-Fedora).
The [hardware notes](Hardware) cover the desktop BIOS and storage layout.
Already on the intended Fedora setup? Continue below.

## Install Nimbus

Log in as the normal administrator user and open a terminal. Pick one
installer and run it without sudo in front.

### Stable

Stable follows releases.

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/main/install.sh | bash
~~~

### Develop

Develop follows ongoing work.

~~~sh
curl -fsSL https://raw.githubusercontent.com/Furyfree/nimbus/develop/install-develop.sh | bash
~~~

Both install the Nimbus engine and start setup. Choose `desktop`, `laptop`
or `vm`, then review the proposed changes. After approval, Nimbus installs
the selected software and applies the dotfiles. A rerun uses the saved
machine selection.

For a new machine definition or a separate init run, see
[initial setup options](Customization#initial-setup-options). To change an
existing installation, use [channel switching](Commands#choose-stable-or-develop).

## Before rebooting

Read the closing report and finish any steps it requires before reboot,
especially [NVIDIA key enrollment](Postinstall-tasks#nvidia-and-disk-unlock).

At boot, enter the disk passphrase. The desktop starts automatically;
after logout, Noctalia shows the login screen.

---

**[Previous: Start here](Home)** |
**[Next: Finish setup](Postinstall)**
