# OverTheWire-Bandit Notes

- **Source URL:** https://medium.com/@m.abdullah06272/overthewire-bandit-notes-ef96961600c3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260522053643/https://medium.com/@m.abdullah06272/overthewire-bandit-notes-ef96961600c3
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13439 (id 13439)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# OverTheWire-Bandit Notes

8 min readMay 1, 2026

## Level 0 → Level 1

- **Goal:** Log into the game using SSH and find the password in the `readme` file.
- **Commands & Concepts:** \* Connect using SSH: `ssh bandit0@bandit.labs.overthewire.org -p 2220`
- *Note:* SSH runs on port 22 by default, but OverTheWire uses port 2220 (`-p 2220`).
- List files: `ls`
- Read the file: `cat readme` to get the password for the next level.

## Level 1 → Level 2

- **Goal:** Read a file named `-` (a dash).
- **Commands & Concepts:**
- Using `cat -` normally makes the bash shell expect standard input or treat it as a switch/flag.
- To tell bash you are referring to a file, use the relative path: `cat ./-`

## Level 2 → Level 3

- **Goal:** Read a file that has spaces in its filename (`spaces in this filename`).
- **Commands & Concepts:**
- If you type `cat spaces in this filename`, the shell treats it as four separate files.
- Use escape sequences (backslashes) before the spaces: `cat spaces\ in\ this\ filename` or wrap the filename in quotes.

## Level 3 → Level 4

- **Goal:** Find a hidden file inside the `inhere` directory.
- **Commands & Concepts:**
- Change directory: `cd inhere`
- List all files (including hidden ones): `ls -a` or `ls -la` (hidden files start with a `.`).
- Read the file: `cat .hidden`

## Level 4 → Level 5

- **Goal:** Find a human-readable file among multiple files named `-file00` to `-file09`.
- **Commands & Concepts:**
- Use the `file` command to determine the file type: `file ./-file0*`
- To automate this, the video uses a quick bash loop: `for i in $(ls); do file ./$i; done`
- Look for the file identified as `ASCII text` (`-file07`).
- Read the file: `cat ./-file07`

## Level 5 → Level 6

- **Goal:** Find a file somewhere under the `inhere` directory that is human-readable, exactly 1033 bytes in size, and not executable.
- **Commands & Concepts:**
- Use the `find` command with multiple flags: `find . -type f -size 1033c ! -executable`
- `-size 1033c`: 'c' stands for bytes.
- `!`: The NOT operator to exclude executable files.
- Read the matching file that is output by the command.

## Level 6 → Level 7

- **Goal:** Find a file hosted anywhere on the server (`/`) owned by user `bandit7`, group `bandit6`, and exactly 33 bytes in size.
- **Commands & Concepts:**
- Command: `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
- `2>/dev/null`: This redirects `stderr` (Standard Error) to the "garbage bin" (null device). It prevents your terminal from being spammed with "Permission denied" errors while searching the root server.

## Level 7 → Level 8

- **Goal:** Find the password inside `data.txt` right next to the word "millionth".
- **Commands & Concepts:**
- Use `grep` to filter out specific strings: `cat data.txt | grep millionth` or `grep millionth data.txt`

## Level 8 → Level 9

- **Goal:** Find the password in `data.txt` which is the *only* line of text that occurs exactly once.
- **Commands & Concepts:**
- Sort the file first: `sort data.txt`
- Pipe it to `uniq` to find unique counts: `sort data.txt | uniq -c` (`-c` displays the count of occurrences).
- Look for the string that has a count of 1.

## Level 9 → Level 10

- **Goal:** Find the password in `data.txt` preceded by several `=` characters (inside a binary data file).
- **Commands & Concepts:**
- Use `strings` to extract human-readable text from a binary file: `strings data.txt`
- Pipe it to grep: `strings data.txt | grep "=="`

## Level 10 → Level 11

- **Goal:** Decode Base64 encoded data inside `data.txt`.
- **Commands & Concepts:**
- Command: `cat data.txt | base64 -d` (`-d` stands for decode).

## Level 11 → Level 12

- **Goal:** Decode text that has been encrypted using ROT13 (each letter rotated by 13 positions).
- **Commands & Concepts:**
- The creator copied the cipher output and used an external website (`rot13.com`) to decode it. *(Alternatively, this can be done purely in the shell using* *cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'*
*)*.

## Level 12 → Level 13

- **Goal:** Retrieve the password from a hex dump that has been repeatedly compressed.
- **Commands & Concepts:**
- First, make a temporary working directory: `mkdir /tmp/game` and copy the file there.
- Reverse the hex dump into a binary file: `xxd -r data.txt > hexdump`
- Use the `file` command repeatedly to check the compression type and decompress it step-by-step:
- If gzip: rename to `file.gz` and run `gzip -d file.gz`
- If bzip2: rename to `file.bz2` and run `bzip2 -d file.bz2`
- If tar: run `tar -xvf file.tar`
- Repeat until `file` outputs "ASCII text", then `cat` it.

## Level 13 → Level 14

- **Goal:** Use an SSH private key (`sshkey.private`) instead of a password to access Bandit 14.
- **Commands & Concepts:**
- `scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .`
- chmod 600 sshkey.private
- `ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220`
- Once inside, read the password for Bandit 14: `cat /etc/bandit_pass/bandit14`

## Level 14 → Level 15

- **Goal:** Submit the current level’s password to port 30000 on localhost to receive the next password.
- **Commands & Concepts:**
- Use netcat (`nc`): `nc localhost 30000`
- Paste the level 14 password into the prompt.

## Level 15 → Level 16

- **Goal:** Submit the password to port 30001 using SSL encryption.
- **Commands & Concepts:**
- Use OpenSSL: `openssl s_client -connect localhost:30001`
- Provide the current level’s password.

## Level 16 → Level 17

- **Goal:** Scan ports `31000` to `32000` on localhost to find an SSL server that will reply with credentials (not an echo server).
- **Commands & Concepts:**
- Use Nmap for port scanning: `nmap -p 31000-32000 localhost`
- Connect to the open SSL port (e.g., 31790) using `openssl s_client -connect localhost:31790`
- echo “kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx” | openssl s\_client -connect localhost:31790 -ign\_eof
- Paste the password. It will return an RSA private key.
- scp -P 2220 bandit16@bandit.labs.overthewire.org:/tmp/ali12/rsafile .
- Save the key to a file (e.g., `key.private`), change permissions `chmod 600 key.private` (strictly read/write for the user only), and `ssh -i` into Bandit 17.
- ssh -i rsafile bandit17@bandit.labs.overthewire.org -p 2220

## Level 17 → Level 18

- **Goal:** Find the single line that has been changed between `passwords.old` and `passwords.new`.
- **Commands & Concepts:**
- Use the `diff` tool: `diff passwords.old passwords.new`

## Level 18 → Level 19

- **Goal:** The `.bashrc` file has been modified to instantly kick you out when you SSH in. Read the `readme` file.
- **Commands & Concepts:**
- You can bypass interactive shell invocation by passing a command directly into the SSH string.
- Command: `ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat readme'`

## Level 19 → Level 20

- **Goal:** Exploit a SetUID (SUID) binary executable (`bandit20-do`).
- **Commands & Concepts:**
- A SetUID binary runs with the privileges of its owner (in this case, user Bandit 20), not the user running it.
- Command: `./bandit20-do cat /etc/bandit_pass/bandit20`

## Level 20 → Level 21

- **Goal:** Interact with an SUID binary `suconnect` that connects to a local port you specify, reads a line of text, compares it to Bandit 20's password, and sends Bandit 21's password if it matches.
- **Commands & Concepts:**
- Open terminal 1 and start a Netcat listener: `nc -lvp 2222`
- Open terminal 2 and execute the binary: `./suconnect 2222`
- Go back to terminal 1 and paste Bandit 20’s password into the listener to receive Bandit 21’s password.

## Level 21 → Level 22

- **Goal:** Examine a cronjob configuration in `/etc/cron.d/` to see what command is being executed.
- **Commands & Concepts:**
- Read the config: `cat /etc/cron.d/cronjob_bandit22`
- It executes a shell script. Read the script to find that it extracts the password and redirects it to a public temp file.
- Read the specified temp file: `cat /tmp/<generated_filename>`

## Level 22 → Level 23

- **Goal:** Reverse-engineer the Bandit 23 cron script.
- **Commands & Concepts:**
- The script calculates an MD5 hash of the string “I am user bandit23” and uses it as the filename in `/tmp/`.
- Replicate the hash locally: `echo I am user bandit23 | md5sum | cut -d ' ' -f 1`
- Read the outputted hash filename in the `/tmp/` directory.

## Level 23 → Level 24

- **Goal:** A cronjob executes any shell script placed in `/var/spool/bandit24/foo/` automatically every 60 seconds as user Bandit 24.
- **Commands & Concepts:**
- Make a directory you own: `mkdir /tmp/game255` and `chmod 777 /tmp/game255`
- Create a script `pass.sh`:

Bash

`#!/bin/bash`

`cat /etc/bandit_pass/bandit24 > /tmp/game255/pass_received.txt`

- Make the script fully executable: `chmod 777 pass.sh`
- Copy it into `/var/spool/bandit24/foo/`
- Wait up to 60 seconds and read the new `/tmp/game255/pass_received.txt` file.

## Level 24 → Level 25

- **Goal:** A daemon listening on port 30002 requires the current password followed by a secret 4-digit PIN code. Brute force it.
- **Commands & Concepts:**
- Write a basic Bash `for` loop to send all combinations from 0000 to 9999.
- Command: `for i in {0000..9999}; do echo "<bandit24_password> $i"; done | nc localhost 30002`
- Scroll through the output to find where it succeeded and provided the flag.

## Level 25 → Level 26

- **Goal:** The shell for Bandit 26 isn’t `bash`; it's a script launching the `more` command, which kicks you out upon completion.
- **Commands & Concepts:**
- scp -P 2220 bandit25@bandit.labs.overthewire.org:bandit26.sshkey .
- Make your terminal window vertically tiny. When you SSH in, the `more` pager will pause text execution instead of printing it all and exiting.
- Press `v` inside the `more` pager to drop into the `vi` text editor.
- Inside `vi`, type `:set shell=/bin/bash` and hit enter.
- Type `:shell` to launch a fully interactive bash shell as Bandit 26.
- Read the password using `cat /etc/bandit_pass/bandit26`.

## Level 26 → Level 27

- **Goal:** Grab the password using a SUID binary for Bandit 27.
- **Commands & Concepts:**
- Since you just obtained a functional shell in the previous step, stay in it.
- Run the binary: `./bandit27-do cat /etc/bandit_pass/bandit27`

## Level 27 → Level 28

- **Goal:** Clone a Git repository and find the password.
- **Commands & Concepts:**
- 1\. Clone the repository locally

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo

1. 2\. **2. Enter the password**

When prompted, enter the password you found for `bandit27` in the previous level.

1. 3\. **3. Retrieve the next password**

Once the repository finishes cloning, a new folder named `repo` will be created on your local machine. Navigate into it and read the contents to find the flag for level 28

## Level 28 → Level 29

- **Goal:** Clone another Git repository. The password was removed in a previous commit.
- **Commands & Concepts:**
- Clone the repository.
- git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
- Check commit history: `git log`
- Switch to the older commit where the password was present: `git checkout <commit_hash>`
- Read the `README.md` file to find the password.

## Level 29 → Level 30

- **Goal:** Clone another repo where “no password is in production.”
- **Commands & Concepts:**
- Clone the repository.
- git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
- Check for other branches: `git branch -a`
- Switch to the development branch: `git checkout dev`
- Read the `README.md` file to grab the password.

## Level 30 → Level 31

- **Goal:** Clone a repo where the file is completely empty, and the commit history is useless.
- **Commands & Concepts:**
- git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
- Look for Git tags (a way of bookmarking specific commits): `git tag` (Outputs `secret`)
- Inspect the tag: `git show secret` to retrieve the hidden password.

## Level 31 → Level 32

- **Goal:** Push a file to the remote Git repository to get the flag.
- **Commands & Concepts:**
- Clone the repo.
- Look at the `README.md`, which asks you to push a file to the master branch.
- Create a file: `echo "May I come in?" > key.txt`
- Remove the `.gitignore` file blocking `.txt` uploads: `rm .gitignore`
- git config user.name “bandit”

git config user.email “bandit@example.com”

- Stage and commit the changes: `git add key.txt` then `git commit -m "added key"`
- Push the changes: `git push origin master`
- The server will reject the push but the server script hook will echo the password for level 32 to your terminal.

## Level 32 → Level 33

- **Goal:** Escape an “UPPERCASE shell” where every command is converted to uppercase (rendering `cat` and `ls` useless as `CAT` and `LS`).
- **Commands & Concepts:**
- Use bash positional parameters. `$0` represents the name/path of the executing shell. Since it contains no alphabetic characters, it is unaffected by uppercase translation.
- Type `$0` and hit enter. This breaks you out into a normal Bourne/Bash shell.
- Grab the final flag: `cat /etc/bandit_pass/bandit33`

## Level 33

- **End of Wargame:** The final text file (`README.txt`) congratulates the player for solving the OverTheWire Bandit wargame and completing the challenges available.
