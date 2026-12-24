# Easy P4 Bug #2

- **Source URL:** https://medium.com/@cybershree/p4-bug-2-account-deletion-lacks-password-verification-a8633a00c9fc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502014208/https://medium.com/@cybershree/p4-bug-2-account-deletion-lacks-password-verification-a8633a00c9fc
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7596 (id 7596)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Easy P4 Bug #2: Account Deletion Lacks Password Verification

My name is Shridhar Rajaput, and as a security researcher, I often find myself navigating the intricate pathways of digital applications, always searching for vulnerabilities that could endanger user security. Recently, I stumbled upon a glaring oversight regarding account deletion — a discovery that raised significant concerns about user data protection.

# The Discovery

On a seemingly ordinary day, I was testing the account management features of an application. As I explored, I noticed the option for users to delete their accounts. Intrigued, I followed the prompts to see how the process was designed. Everything appeared straightforward — until I reached the final step.

To my shock, there was no password confirmation required before completing the account deletion process. It struck me as a severe oversight. In a world where account security is paramount, allowing a user to delete their account without confirming their identity posed a substantial risk.

# The Implications

This absence of a password confirmation step could lead to significant consequences:

1. **Accidental Deletion**: A user could inadvertently delete their account without realizing it, losing access to valuable data.
2. **Malicious Activity**: An attacker with access to the user’s device could easily delete their account, causing disruption and loss of information.
3. **Loss of Trust**: Users may feel uneasy knowing that their accounts could be deleted without proper verification, eroding their trust in the platform.

# The Experiment

Curious about the impact of this oversight, I decided to simulate a potential attack scenario. I documented my steps, highlighting the ease with which someone could exploit this vulnerability. Without any password confirmation, I could delete an account within seconds, leaving no trace of my actions.

# A Call to Action

Recognizing the urgency of addressing this issue, I crafted a detailed report outlining my findings. I emphasized the necessity for implementing a password confirmation step to safeguard users during the account deletion process. This simple addition could significantly enhance security and user confidence.

# Conclusion

As I submitted my report, I was eager to see how the team would respond. However, to my surprise, I discovered that this bug had been reported before me and marked as a duplicate. While I was disappointed, this experience served as a reminder of the importance of collaboration within the security community. Each discovery contributes to a collective understanding that helps protect users everywhere.

This journey into the realm of account management underscored the critical need for vigilant security practices. As researchers, we must continue to advocate for enhancements that prioritize user safety and trust in our digital environments.
