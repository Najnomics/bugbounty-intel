# Over The Wire — bandit level 10–20

- **Source URL:** https://medium.com/@sangpalisha/over-the-wire-bandit-level-10-20-3e0ad7d5bd83?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905123044/https://medium.com/@sangpalisha/over-the-wire-bandit-level-10-20-3e0ad7d5bd83
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9984 (id 9984)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Over The Wire — bandit level 10–20

Levels 10 to 20 of Bandit were a bit more challenging, but also a lot more fun. Here’s how I worked through them, with easy explanations anyone can understand.

**Level 10–11:** The password for the next level is stored in the file **data.txt**, which contains base64 encoded data

```
Username: bandit10
Password: FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
```
```
bandit10@bandit:~$ cat data.txt | base64 -d
The password is dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
```
We are needed to decode the data which is base64 encoded. Hence we used ‘base64 -d’ command, where ‘-d’ flag stands for decode.

**Level 11–12:** The password for the next level is stored in the file **data.txt**, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

```
Username: bandit11
Password: dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
```
`bandit10@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'`
ROT13 is a simple substitution cipher. Each letter is replaced by a letter 13 places after it in the alphabet. After 13 more, we are back at where we started.

Here ‘tr’ stands for translate, ‘A-Za-z’ we are setting all the small and block letters as the input. ‘N-ZA-Mn-za-m’ this is a. output character set which shifts each letter by 13 positions. So its more like encoder=decoder.

**Level 12–13:** The password for the next level is stored in the file **data.txt**, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv (read the manpages!)

```
Username: bandit12
Password: 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
```
```
bandit12@bandit:~$ ls
data.txt
bandit12@bandit:~$ head data.txt
```
We see that the data is in the hex dump form i.e. text form of binary data. We will have to convert this hex dump data into binary to further decompress it to get the password.

```
bandit12@bandit:~$ mkdir /tmp/random_dir
bandit12@bandit:~$ cd /tmp/random_dir
bandit12@bandit:/tmp/random_dir$ cp ~/data.txt .
bandit12@bandit:/tmp/random_dir$ ls
data.txt
bandit12@bandit:/tmp/random_dir$ mv data.txt data
bandit12@bandit:/tmp/random_dir$ ls
data
```
As we don’t have permission to write files in the home directory, we created a temporary working directory where we can manipulate files. For copying the file data.txt, we used ‘cp’ command. Then, we needed to remove the .txt as it is misleading as we already know that it’s not a plain text file, but contains hex dump. Tools like tar, might refuse to process a .txt file as it requires a binary file. This gives clarity during processing. Now we have a data file with no extension.

```
bandit12@bandit:/tmp/random_dir$ xxd -r data > binary
bandit12@bandit:/tmp/random_dir$ ls
binary  data
bandit12@bandit:/tmp/random_dir$ file binary
binary: gzip compressed data, was "data2.bin"
```
xxd is a tool used to create a hex dump of a binary file. Here we are using ‘xxd -r’ where it converts reverse, hex to binary raw format. To check the file type of this newly created file, we are using ‘file binary’, we find that the file was compressed using gzip.

```
bandit12@bandit:/tmp/random_dir$ mv binary binary.gz
bandit12@bandit:/tmp/random_dir$ gunzip binary.gz
bandit12@bandit:/tmp/random_dir$ ls
binary  data
```
If we know that the file is compressed using gzip, the extension of the file must be .gz in order to decompress it. Hence we now have a file ‘binary.gz’.

We will now use ‘gunzip’ to decompress the file.

```
bandit12@bandit:/tmp/random_dir$ file binary
binary: bzip2 compressed data, block size = 900k
```
Here once again we check the file type, and this times its bzip2-compressed. To decompress this file we will need to rename binary.out to binary.gz for the decompression.

```
bandit12@bandit:/tmp/random_dir$ bunzip2 binary
bunzip2: Can't guess original name for binary -- using binary.out
bandit12@bandit:/tmp/random_dir$ ls
binary.out  data
```
We used ‘bunzip2' to decompress the bzip2-compressed file. The output we got is ‘binary.out’.

```
bandit12@bandit:/tmp/random_dir$ file binary.out
binary.out: gzip compressed data, was "data4.bin"
bandit12@bandit:/tmp/random_dir$ mv binary.out binary.gz
bandit12@bandit:/tmp/random_dir$ gunzip binary.gz
bandit12@bandit:/tmp/random_dir$ ls
binary  data
```
Here we again checked the file type and it was found to be a gzip-compressed file. Hence we followed the same procedure once again.

```
bandit12@bandit:/tmp/random_dir$ file binary
binary: POSIX tar archive (GNU)
```
The file type is now a tar archive.

```
bandit12@bandit:/tmp/random_dir$ tar -xf binary
bandit12@bandit:/tmp/random_dir$ ls
binary  data  data5.bin
```
Hence, we are using tar tool. We use tar with ‘-x’ to extract the contents of a tar archive and ‘-f’ specifies the filename, which is ‘binary’ in our case.

```
bandit12@bandit:/tmp/random_dir$ rm binary data
bandit12@bandit:/tmp/random_dir$ file data5.bin
data5.bin: POSIX tar archive (GNU)
bandit12@bandit:/tmp/random_dir$ tar -xf data5.bin
bandit12@bandit:/tmp/random_dir$ ls
data5.bin  data6.bin
bandit12@bandit:/tmp/random_dir$ rm data5.bin
bandit12@bandit:/tmp/random_dir$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/random_dir$ bunzip2 data6.bin
bunzip2: Can't guess original name for data6.bin -- using data6.bin.out
bandit12@bandit:/tmp/random_dir$ ls
data6.bin.outbandit12@bandit:/tmp/random_dir$ file data6.bin.out
data6.bin.out: POSIX tar archive (GNU)
bandit12@bandit:/tmp/random_dir$ tar -xf data6.bin.out
bandit12@bandit:/tmp/random_dir$ ls
data6.bin.out  data8.binbandit12@bandit:/tmp/random_dir$ rm data6.bin.out
bandit12@bandit:/tmp/random_dir$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin"
bandit12@bandit:/tmp/random_dir$ mv data8.bin data8.gz
bandit12@bandit:/tmp/random_dir$ gunzip data8.gz
bandit12@bandit:/tmp/random_dir$ ls
data8bandit12@bandit:/tmp/random_dir$ file data8
data8: ASCII text
bandit12@bandit:/tmp/random_dir$ cat data8
The password is FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
```
We repeat the same steps to uncover the compression level and finally we get the password.

**Level 13–14:** The password for the next level is stored in **/etc/bandit\_pass/bandit14 and can only be read by user bandit14**. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. **Note: localhost** is a hostname that refers to the machine you are working on

```
Username: bandit13
Password: FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
```
```
bandit13@bandit:~$ ls
sshkey.private
bandit13@bandit:~$ ssh -i sshkey.private -p 2220 bandit14@localhost
```
‘ssh’ is used to securely connect to a remote system. ‘-i- flag specifies a private key, which is sshkey.private in our case. If we have a private key, we can login without requiring the password. Flag ‘-p’ specifies the port number which is 220. The user logs in using ‘bandit14’ on the same machine as we are using localhost which species the current system the user is using.

```
bandit14@bandit:~$
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
```
Here, as seen, we have successfully logged into ‘bandit14’ without any password.

**Level 14–15:** The password for the next level can be retrieved by submitting the password of the current level to **port 30000 on localhost**.

```
Username: bandit14
Password: MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
```
```
bandit14@bandit:~$ netcat localhost 30000
MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
Correct!
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
```
Netcat (or nc) is a network utility tool which is used to establish TCP o UDP connection between client-server. It is also referred as the “Swiss Army Knife” of networking because it is used as a single tool, it is lightweight and perform multiple tasks.

We know that a service is running on port 30000 on localhost. Hence we tried to connect it using netcat tool. Now entering the current level password can give the next level password.

**Level 15–16:** The password for the next level can be retrieved by submitting the password of the current level to **port 30001 on localhost** using SSL/TLS encryption.

```
Username: bandit15
Password: 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
```
```
bandit15@bandit:~$ openssl s_client -connect localhost:30001
CONNECTED(00000003)
depth=0 CN = localhost
.
.
.
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
Correct!
kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```
Let’s understand what is SSL/TLS (Secure Sockets Layer/Transport Layer Security). It is a protocol which is used for establishing encrypted communication sessions between the client and the server so no one can intercept or modify the data in transit. Netcat tool does not support SSL/TLS encryption. So which tool are we using here? — openssl

Let’s break down this command,

openssl: it’s a command-line toolkit for SSL/TLS and cryptography

s\_client: this is a SSL/TLS client, its like netcat but secured

-connect localhost:30001: it connects to the specifies location using SSL/TLS

**Level 16–17:** The credentials for the next level can be retrieved by submitting the password of the current level to **a port on localhost in the range 31000 to 32000**. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

```
Username: bandit16
Password: kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```
```
bandit16@bandit:~$ nmap -sV -T4 -p 31000-32000 localhost
Starting Nmap 7.40 ( https://nmap.org ) at 2021-03-07 09:04 CET
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00030s latency).
Not shown: 996 closed ports
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
cat /etc/bandit_pass/bandit16
echo "kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx" | openssl s_client -connect localhost:31790 -quiet
-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAvmOkuifmMg6HL2YPIOjon6iWfbp7c3jx34YkYWqUH57SUdyJ
imZzeyGC0gtZPGujUSxiJSWI/oTqexh+cAMTSMlOJf7+BrJObArnxd9Y7YT2bRPQ
Ja6Lzb558YW3FZl87ORiO+rW4LCDCNd2lUvLE/GL2GWyuKN0K5iCd5TbtJzEkQTu
DSt2mcNn4rhAL+JFr56o4T6z8WWAW18BR6yGrMq7Q/kALHYW3OekePQAzL0VUYbW
JGTi65CxbCnzc/w4+mqQyvmzpWtMAzJTzAzQxNbkR2MBGySxDLrjg0LWN6sK7wNX
x0YVztz/zbIkPjfkU1jHS+9EbVNj+D1XFOJuaQIDAQABAoIBABagpxpM1aoLWfvD
KHcj10nqcoBc4oE11aFYQwik7xfW+24pRNuDE6SFthOar69jp5RlLwD1NhPx3iBl
J9nOM8OJ0VToum43UOS8YxF8WwhXriYGnc1sskbwpXOUDc9uX4+UESzH22P29ovd
d8WErY0gPxun8pbJLmxkAtWNhpMvfe0050vk9TL5wqbu9AlbssgTcCXkMQnPw9nC
YNN6DDP2lbcBrvgT9YCNL6C+ZKufD52yOQ9qOkwFTEQpjtF4uNtJom+asvlpmS8A
vLY9r60wYSvmZhNqBUrj7lyCtXMIu1kkd4w7F77k+DjHoAXyxcUp1DGL51sOmama
+TOWWgECgYEA8JtPxP0GRJ+IQkX262jM3dEIkza8ky5moIwUqYdsx0NxHgRRhORT
8c8hAuRBb2G82so8vUHk/fur85OEfc9TncnCY2crpoqsghifKLxrLgtT+qDpfZnx
SatLdt8GfQ85yA7hnWWJ2MxF3NaeSDm75Lsm+tBbAiyc9P2jGRNtMSkCgYEAypHd
HCctNi/FwjulhttFx/rHYKhLidZDFYeiE/v45bN4yFm8x7R/b0iE7KaszX+Exdvt
SghaTdcG0Knyw1bpJVyusavPzpaJMjdJ6tcFhVAbAjm7enCIvGCSx+X3l5SiWg0A
R57hJglezIiVjv3aGwHwvlZvtszK6zV6oXFAu0ECgYAbjo46T4hyP5tJi93V5HDi
Ttiek7xRVxUl+iU7rWkGAXFpMLFteQEsRr7PJ/lemmEY5eTDAFMLy9FL2m9oQWCg
R8VdwSk8r9FGLS+9aKcV5PI/WEKlwgXinB3OhYimtiG2Cg5JCqIZFHxD6MjEGOiu
L8ktHMPvodBwNsSBULpG0QKBgBAplTfC1HOnWiMGOU3KPwYWt0O6CdTkmJOmL8Ni
blh9elyZ9FsGxsgtRBXRsqXuz7wtsQAgLHxbdLq/ZJQ7YfzOKU4ZxEnabvXnvWkU
YOdjHdSOoKvDQNWu6ucyLRAWFuISeXw9a/9p7ftpxm0TSgyvmfLF2MIAEwyzRqaM
77pBAoGAMmjmIJdjp+Ez8duyn3ieo36yrttF5NSsJLAbxFpdlc1gvtGCWW+9Cq0b
dxviW8+TFVEBl1O4f7HVm6EpTscdDxU+bCXWkfjuRb7Dy9GOtt9JPsX8MBTakzh3
vBgsyi/sN3RqRBcGU40fOoZyfAMT8s1m/uYv52O6IgeuZ/ujbjY=
-----END RSA PRIVATE KEY-----
bandit16@bandit:~$ mkdir /tmp/random_sshkey
bandit16@bandit:~$ cd /tmp/random_sshkey
bandit16@bandit:/tmp/random_sshkey$ touch private.key
bandit16@bandit:/tmp/random_sshkey$ vim private.key
chmod 400 private.key
ssh -i private.key -p 2220 bandit17@localhost
cat /etc/bandit_pass/bandit17
EReVavePLFHtFlFsjn3hyzMlvSuSAcRD
```
We are asked to find the active service which is listening on a port from a range of port. Let’s breakdown this command first, nmap -sV -T4 -p 31000–32000 localhost.

nmap: it’s a network discovery and security auditing tool

-sV: this is used to detect the versions of the services running, esp. it is used to know if SSL is running

-T4: this speeds up the scan (T4 for aggressive scan)

-p : this specifies the range of port numbers

Now we know that port 31790 is using SSL and hence that could be our target port to find the password.

Now as we have seen the open\_ssl command in the previous task, we will use the same command. I have used the extra flag here, ‘-quiet’ which is used to suppress certificate spam so only the actual server response is displayed. Input is pipped using ‘echo’ command.

Now instead of password, we are provided with a private RSA SSH key. That means, our next step is to login using SSH key-based authentication. Therefore, we are saving the private key in a file and changing it’s permission to read-only (chmod 400).

Why chmod 400 is required?

Private keys are highly sensitive and if someone has access to it they can impersonate and gain unauthorized acccess to servers. SSH is meant for secured connection and hence it can refuse to use any key that is readable by the world.

**Level 17–18:** There are 2 files in the homedirectory: **passwords.old and passwords.new**. The password for the next level is in **passwords.new** and is the only line that has been changed between **passwords.old and passwords.new**

```
Username: bandit17
Password: EReVavePLFHtFlFsjn3hyzMlvSuSAcRD
```
```
bandit17@bandit:~$ diff passwords.old passwords.new
42c42
< C6XNBdYOkgt5ARXESMKWWOUwBeaIQZ0Y
>x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
```
There are 2 files as shown with old and new passwords. The password for the next level is the only line that has changed between the two. So to determine, we will use ‘diff’ command which compares two files line-by-line and shows the differences.

Let’s understand the output,

42c42: line 42 in both the files differ from each other, ‘c’ = change

\< line: represents the lines that have been removed, what was in passwords.old

\> line: represents the lines that have been added in its place, what was in passwords.new

**Level 18–19:** The password for the next level is stored in a file **readme** in the home directory. Unfortunately, someone has modified **.bashrc** to log you out when you log in with SSH.

```
Username: bandit18
Password: x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
```
As someone has modified .bashrc, we will use some other alternative shell.

`cat /etc/shells`
Here we are listed with other available shells.

```
$ ssh bandit18@bandit.labs.overthewire.org -p 2220 -t "/bin/sh"
This is a OverTheWire game server. More information on http://www.overthewire.org/wargames
bandit18@bandit.labs.overthewire.org's password: 
x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
```
Here, we have managed to login using the ‘sh’ shell.

-t: forces a pseudo-terminal

```
$ ls
readme$ cat readme
cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8
```
**Level 19–20:** To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit\_pass), after you have used the setuid binary.

```
Username: bandit19
Password: cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8
```
```
bandit19@bandit:~$ ls
bandit20-dobandit19@bandit:~$ ls -l
total 8
-rwsr-x--- 1 bandit20 bandit19 bandit20-do
```
rws for the owner (bandit20): the file is setuid-enabled.

Owner is bandit20, but we (bandit19) can execute it.

SUID but (s in rws): it means, when executed, the file runs the privileges of the file’s owner, i.e. bandit20

```
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do id
```
./bandit20-do : to learn how the binary works and see usage instructions. It then told us to use ‘id’ as an argument.

Our real user ID (uid) is still bandit19. But our effective user ID (euid) is bandit20, which means any command you run inside the binary runs with bandit20’s permissions.

```
bandit19@bandit:~$ id
uid=11019(bandit19) gid=11019(bandit19) groups=11019(bandit19)bandit19@bandit:~$ ./bandit20-do id
uid=11019(bandit19) gid=11019(bandit19) euid=11020(bandit20) groups=11019(bandit19)
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
```
**Level 20–21:** There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).

```
Username: bandit20
Password: 0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
```
```
bandit20@bandit:~$ ls
bandit20@bandit:~$ suconnect
bandit20@bandit:~$ echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | netcat -lp 1234 &
[1] 14333
bandit20@bandit:~$ jobs
[1]+  Running                 echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | netcat -lp 1234 &
bandit20@bandit:~$ ls
suconnectbandit20@bandit:~$ ./suconnect 1234
Read: EeoULMCra2q0dSkYj561DX7s1CpBuOBt
Password matches, sending next password
gE269g2h3mw3pwgrj0Ha9Uoqen1c9DGr
[1]+  Done                    echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | netcat -lp 1234
```
This is the special setuid binary, owned by bandit21.

echo “…” : outputs the current password

netcat -lp 1234 : Listens on port 1234 and sends password when someone connects

& : Runs in the background, so you can run other commands

./suconnect 1234 : The binary connects to **localhost:1234**. It reads one line from the connection (the password). It compares that to the actual password for bandit20. If the password is correct, it prints the password for the next level.

And that’s it for levels 10 through 20! If you’ve made it this far, you’re definitely getting the hang of it — let’s keep going.

*Feel free to connect with me on LinkedIn — I’d love to hear about your progress too!*
