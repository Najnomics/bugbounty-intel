# Advent of Cyber 2024 [ Day 24 ] Writeup with Answers | TryHackMe Walkthrough

- **Source URL:** https://medium.com/infosecmatrix/advent-of-cyber-2024-day-24-writeup-with-answers-tryhackme-walkthrough-18393b422649?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250531020707/https://medium.com/infosecmatrix/advent-of-cyber-2024-day-24-writeup-with-answers-tryhackme-walkthrough-18393b422649
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8276 (id 8276)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Advent of Cyber 2024 \[ Day 24 \] Writeup with Answers | TryHackMe Walkthrough

## **You can’t hurt SOC-mas, Mayor Malware!**

2 min readDec 24, 2024

Access this Article for Free using the Friend Link in the Comments. If you Liked the post, please [clap](http://cyberw1ng.medium.com/) and share your thoughts on the Comments .


# Task 30 — Communication protocols Day 24: You can’t hurt SOC-mas, Mayor Malware!

## 1. What is the Flag?

1. Start the Machine, open a Terminal, and navigate to 
`cd ~/Desktop/MQTTSIM/challenge/`
2. Type `./challenge.sh` and open wireshark.
3. Click any in Interface and apply `mqtt` filter.
4. Click on the Subscribe request and note down the topic value.
5. Now Type the below command with the Topic value which turns on the Lights.
`mosquitto_pub -h localhost -t “some_topic” -m "on”`

`THM{Ligh75on-day54ved}`
A YouTube Channel for Cybersecurity Lab’s Poc and Write-ups
