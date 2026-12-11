# How To Convert Your Android Device In A Recon Device ?

- **Source URL:** https://bitpanic.medium.com/how-to-convert-your-android-device-in-a-recon-device-4ad22c3bbdab?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250123212445/https://bitpanic.medium.com/how-to-convert-your-android-device-in-a-recon-device-4ad22c3bbdab
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8572 (id 8572)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How To Convert Your Android Device In Recon Device ?

Having a portable device with lots of recon tools installed is the dream of a bug bounty hunter. To complete this dream I am going to Walk you through the steps that will convert your mobile into a recon device.

Laptops are more portable compared to PCs but not as mobile phones. You can’t carry them in your pockets or use them whenever or wherever.

Having installed all your recon tools on your android device can help you to increase your efficiency of recon & You can do recon anytime and anywhere.

So, Let’s Start with our Steps :

Install Termux


# What is Termux?

Termux is a terminal emulator app in which you can do various linux activities like running scripts , creating scripts using language like python , golang and many more. You can also install various linux distros which can be used in the Command Line Interface (CLI). Maximum commands of Linux are supported in Termux.

You can use Termux to Practice your Linux Skills. It has its own package manager which will help you to install languages or Linux Tools.

You can download the latest version of Termux from F-droid using : [https://f-droid.org/en/packages/com.termux/](https://f-droid.org/en/packages/com.termux/)

Now install Termux on your Device. After Opening termux You will be greeted with the following :

First you need to update and upgrade the installed packages in termux for that :

```
pkg update && pkg upgrade -y
```
After that you can try to install your required tools for recon and also don’t forget to install languages required to run this tools.

For Example , I am going to Install Nuclei .

Above mentioned tool is written in go language and for that we need to install go in termux using :

`pkg install golang -y`
This will install Go Language and then you need to install git because It is not pre-installed in termux and other tools written in various languages except go will need to clone using git.

`pkg install git -y`
Then after this process we are going to install Nuclei using :

```
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```
This will install nuclei and create a directory named go in $home directory. Change to the go directory using

```
cd go
```
Then change to the bin in go directory

`cd bin` OR

You can directly change to bin

`cd /go/bin`
After that list the contents of the bin directory using ls there you will see an executable named nuclei you can execute it using nuclei commands but you need to firstly change your directory to /go/bin then you can run nuclei from it.

So To eliminate the Changing directory process we can move or copy the nuclei executable to /bin directory of TERMUX for that execute the following command still remaining in /go/bin directory :

```
mv nuclei /data/data/com.termux/files/usr/bin
```
OR

`cp nuclei /data/data/com.termux/files/usr/bin`
For backup reasons I don’t delete the nuclei executable in /go/bin.

You can install all the tools that are written using the Go Language by the above method.

After Reading this Post I can guarantee that you can install any tool for reconnaissance.

In the next Article I am going to Teach you How to automate your reconnaissance?

For that you need to Follow me on Medium.

# Subscribe To My Newsletter :

[https://spectatorguy.beehiiv.com/subscribe](https://spectatorguy.beehiiv.com/subscribe)

# Follow me on X :

[https://x.com/spectat0rguy?t=bp6JxuQNWR](https://x.com/spectat0rguy?t=bp6JxuQNWR)
