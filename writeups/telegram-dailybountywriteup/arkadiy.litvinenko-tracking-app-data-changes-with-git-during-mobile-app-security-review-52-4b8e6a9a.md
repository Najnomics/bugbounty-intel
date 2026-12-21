# Tracking App Data Changes with Git During Mobile App Security Review

- **Source URL:** https://medium.com/@arkadiy.litvinenko/tracking-app-data-changes-with-git-during-mobile-app-security-review-520af779dd49?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821181111/https://medium.com/@arkadiy.litvinenko/tracking-app-data-changes-with-git-during-mobile-app-security-review-520af779dd49
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9612 (id 9612)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Tracking App Data Changes with Git During Mobile App Security Review

During a security review of mobile applications, there might be a situation where you need to track the files that the mobile app creates in its data directory. Also, it is important to understand at what moment a certain file appeared, or when it was deleted or changed.

In this article, I want to share a trick that I use in such cases. As you can guess from the title, the key element of this trick is git.

Why git? Git lets you create a “snapshot” of a directory at a certain point in time, and it works well on any mobile device, whether it’s Android or iOS. What’s more important, there are many handy tools with a user interface that make it easy to read diffs between these “snapshots.”

The idea is very simple: run `add *` and `commit` after key steps when interacting with the app. This way, you get a snapshot of the `/data` directory at that moment.

By key steps, I mean the moments when we expect the app might try to save, change, or delete something in its `/data` directory.

Here are the main key steps I usually use:

- After installation, before the first launch
- After the first launch, without any interaction with the app
- After authentication
- After using the app for N minutes as a regular user
- After logout

This list can be expanded with additional steps if we are interested in what the app is doing at certain moments. What can we catch this way:

- How the app stores the session and whether it uses keystore/keychain. This will be easy to find because we will see the diff between the states before and after authentication.
- Whether the session is deleted after logout
- How different `.xml` files change
- What the app saves or caches during normal use
- And many other things

Possible limitations:

- Changes inside binary files (for example, `.sqlite` databases) most likely can't be viewed with standard git commit tracking tools. We will only see that the file itself has changed. So, if needed, we will have to check such files manually.
- Any file system changes outside the `/data` directory will not be noticed by git. So, this part needs to be monitored separately.

However, these limitations are quite easy to handle; we just need to keep them in mind.

Here is how it looks in practice. As an example, I am using an Android emulator, but it will work the same way on a real device. The same approach also works for iOS, and it might even be easier if jailbreak automatically installs a git package.

## **1. Make sure that git is installed on Android and that it is added to the environment variables**

You can check it with this command: `git --version`

If git is not installed, the easiest way to install it is to use Termux app. In Termux, you can install git and then add it to the environment in adb shell.

You can download the Termux APK from here: [https://github.com/termux/termux-app/releases](https://github.com/termux/termux-app/releases)

After installing and opening it, use the command: `pkg install git` . This will install git. The binary path will most likely be: `/data/data/com.termux/files/usr/bin/git`but it’s better to double-check using `whereis git` command.

Now you can add the path to the git binary to the environment in adb shell, where you plan to work with git. For example, in adb shell, run: `export PATH="$PATH=/data/data/com.termux/files/usr/bin/:$PATH"`

## 2. **Install the target app on the emulator or test device. For now, don’t run it**

I used **InsecureBankV2** as an example, which you can find here: [https://github.com/dineshshetty/Android-InsecureBankv2](https://github.com/dineshshetty/Android-InsecureBankv2)

## 3. **Find the app’s** **data** **directory inside** **/data/data**

## 4. Now, remove any old `.git` folder if it exists, and initialize a new one inside

```
rm -rf .git/
git init
```
## 5. Now there is a small detail — starting from version 2.35 (because of CVE-2022–24765**)** git introduced a check that prevents it from working if the directory and the user you are working under are different. Git will refuse to work until you manually allow this

A simple workaround (considering all SELinux restrictions):

```
alias git="GIT_CONFIG_GLOBAL=/data/data/com.android.insecurebankv2/.git/.gitconfig git"
git config --global --add safe.directory /data/data/com.android.insecurebankv2
git config --global user.email "x"
git config --global user.name "x"
git status
```
Don’t forget to change GIT\_CONFIG\_GLOBAL value.

## 7. Launch the test app for the first time and make the first commit

P.S. In the example, I use commit names like `1` and `2`, but I recommend using more detailed descriptions. This will make the analysis process easier later.

## 8. Do the needed actions with the app and make the next commit

## 9. Repeat as many times as needed. When you finish collecting the changes, download the whole directory to your host machine.

`git pull /data/data/com.android.insecurebankv2`
## 10. Check the diffs between the commits (for example, using Sublime Merge, or similarly with GitLab, GitHub, etc.)

Now we can see which files have changed and what exactly was added or deleted in them. Nothing complicated, but very useful.

In theory, you can even try to automatically analyze the commits using tools like static analyzers or secret scanning tools such as Semgrep, Gitleaks or TruffleHog.

I hope you found something interesting for yourself in this article :)

If you have any ideas, comments, or additions to the article, I will be happy to hear them and update or improve the article.
