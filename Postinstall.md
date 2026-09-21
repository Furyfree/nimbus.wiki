# Finish setup

After installation, finish account sign-ins and any hardware setup for this
machine. Start with its task status rather than running everything.

## Check what remains

~~~sh
nimbus postinstall status
~~~

This reports missing setup and any reboot or logout requirements. It does
not run tasks or ask for authentication. `nimbus postinstall` lists the
available task commands.

## Preview a task

For example, if 1Password needs setup:

~~~sh
nimbus postinstall onepassword --plan
~~~

`--plan` explains the action without applying it. Read the task details
for prerequisites and any manual steps:

[1Password](Postinstall-tasks#1password) ·
[NVIDIA](Postinstall-tasks#nvidia-and-disk-unlock) ·
[All setup tasks](Postinstall-tasks)

## Run it

Remove `--plan` to start the task:

~~~sh
nimbus postinstall onepassword
~~~

Follow the prompts and complete the sign-in in 1Password. For another task,
replace `onepassword` with its name from status. `--yes` can approve
automation, but sign-in and hardware enrollment still need manual input.

## Recheck setup

~~~sh
nimbus postinstall status
~~~

Rerun this after setup or a requested reboot. A completed task means its
checks passed; it does not necessarily mean the service is running now.
[Task records](Postinstall-tasks#task-records) explains how to verify an
existing setup or clear an old completion record.

`nimbus setup-notes` shows guidance for the selected setup and remembers
which revisions have been read. It does not run setup tasks. Add `--json`
to read the guidance without marking it seen.

---

**[Previous: Install Fedora and Nimbus](Installation)** |
**[Next: Everyday use](Commands)**
