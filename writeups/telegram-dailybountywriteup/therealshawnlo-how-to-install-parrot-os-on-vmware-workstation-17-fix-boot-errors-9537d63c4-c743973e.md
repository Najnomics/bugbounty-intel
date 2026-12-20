# How to Install Parrot OS on VMware Workstation 17 (Fix Boot Errors)

- **Source URL:** https://medium.com/@therealshawnlo/how-to-install-parrot-os-on-vmware-workstation-17-fix-boot-errors-9537d63c4e8f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822144236/https://medium.com/@therealshawnlo/how-to-install-parrot-os-on-vmware-workstation-17-fix-boot-errors-9537d63c4e8f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10389 (id 10389)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How to Install Parrot OS on VMware Workstation 17 (Fix Boot Errors)

When running ParrotOS on VMware using the official prebuilt VMDK, you’ll almost certainly run into boot errors if you use the default settings. This guide shows how to properly set up the VM, attach the disk, and fix the errors so it boots cleanly.

**Quick Notes:** (if you don’t want to read the full guide):

- Use the official ParrotOS \`.vmdk\` image

- Remove the \*\*CD/DVD (SATA)\*\* device

- Change \*\*Firmware type\*\* to \*\*UEFI\*\* (won’t boot without this)

- Default login: user/parrot | root/parrot

**Prerequisites:**

VMware Workstation Pro / Player 17

Official ParrotOS `.vmdk` image available at [https://parrotsec.org/download/](https://parrotsec.org/download/)

**Create the Virtual Machine**

Open VMware → **Create a New Virtual Machine**.

Choose **Custom (Advanced)**.

Select **Workstation 17.x compatibility**.

For **Guest OS Installation**, pick **I will install the operating system later**.

Choose **Linux → Debian 12.x 64-bit**.

Name the VM and set a location.

Specify the CPU, and Memory that you would like to allocate

Choose your Network type, I often choose NAT

**Controller and Disk**: LSI Logic (Recommended).

**Select a Disk:** Use an existing Virtual disk.

Browse and attach the ParrotOS `.vmdk`

I prefer to convert my disk when it asks, you can do either

At this point your VM is created

Now if we power on you will get the common errors that come up

The system will likely not boot properly at this time.

Here is the fix for these issues, power off the VM. Right Click the Parrot OS VM select settings and make the following changes

This is the most important part the most people miss the VMDK that you download from the website requires UEFI Bios BIOS will be selected so change this to UEFI. For myself I like to also disable side channel mitigation.

Power on the VM, and run updates when prompted
