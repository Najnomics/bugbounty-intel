# Setting up Lab for Active Directory

- **Source URL:** https://medium.com/@sohailahmed0x0/setting-up-lab-for-active-directory-9b0cb69041cd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501135634/https://medium.com/@sohailahmed0x0/setting-up-lab-for-active-directory-9b0cb69041cd
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8584 (id 8584)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Setting up Lab for Active Directory

What is Active Directory?

Active Directory (AD) is a Microsoft service that stores information about users, computers, and other resources, and controls access to corporate networks. It also helps administrators manage security settings.

I was setting up my Active Directory Lab. I thought that maybe I could create a medium blog and in this way, maybe I will be able to help anyone else and also remember how I set up my Active Directory.

I used VMware Workstation to set this up on my Laptop.

*Minimum Requirements.*


The minimum requirements for setting up your AD in your PC/Laptop are as follows.

- 1 Windows Server, 2 Windows Workstations.
- 16 GB of Ram.
- 60 GB of Disk Space.

We first need to download the following things.

1. **VMware Workstation**. You can download VMware Workstation from [here](https://vmware-player.en.uptodown.com/windows/download).
2. **Windows Server 2022**. You can download Windows Server 2022 from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022).
3. **Windows 10 ISO**. You can download Windows ISO from [here](https://go.microsoft.com/fwlink/?LinkId=2265055). You can download “Media Creation Tool” from this link. The Media Creation Tool will show you an option which you can use to download ISO.

Now, lets start the process.

Follow these steps to set up a new Virtual Machine (VM) for Windows Server 2022 in VMware:

1. **Open VMware** and click on **Create a New Virtual Machine**.
2. Choose the **Typical (Recommended)** setup option.
3. Select **I will install the operating system later** and click **Next**.
4. Under the **Guest Operating System** section:

- Choose **Microsoft Windows**.
- Set the **Version** to **Windows Server 2022**.
- Name your VM (e.g., **Windows Server 2022**).
- Choose the location where you’d like to store the VM (make sure it has at least **30 GB** of available space).

Once you’ve completed the above steps, click **Finish** to create your VM.

# Configure the Virtual Machine

1. **Go to the VM’s settings** by right-clicking on the VM and selecting **Settings**.
2. In the **Hardware** tab, find **CD/DVD (SATA)**, and:

- Select **Use ISO image file**.
- Browse to the location of your **Windows Server 2022 ISO** and select it.

# Start the Virtual Machine

1. Now, go back to your VM and click **Play this Virtual Machine**.
2. When prompted, press **any key** to begin the installation process from the ISO.

This will take some time and will install everything. After installation you will enter your password for Administrator and Log in into your machine.

You will be welcomed with the following screen.

1. Click on Manage.
2. Click on Add Roles and Features.

Click on Install and wait for some time. Do not close this screen. Let it finish.

**The next step is very crucial, do not miss this step.**

Once the installation process finishes, you will be prompted with the following screen.

Enter any name which you want to give to you domain. I am following TCM Academy for my learning and we used Marvel theme here. So I used MARVEL” as domain name. Remember, add .local in the end of you domain name. For example: MARVEL.local

After setting the name.

Leave the next step “DNS Options” default.

You Machine is set up with Basic Active Directory. After this, you will need to Add Organizational Units (OUs), Users, Groups etc etc.

I guess, this information is enough for today’s blog. I hope I was helpful.

Thank you for reading. Good luck :)
