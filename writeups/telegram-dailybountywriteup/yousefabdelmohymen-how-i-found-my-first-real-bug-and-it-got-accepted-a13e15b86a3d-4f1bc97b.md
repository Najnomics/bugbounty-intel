# How I Found My First Real Bug — and It Got Accepted!

- **Source URL:** https://medium.com/@yousefabdelmohymen/how-i-found-my-first-real-bug-and-it-got-accepted-a13e15b86a3d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822040504/https://medium.com/@yousefabdelmohymen/how-i-found-my-first-real-bug-and-it-got-accepted-a13e15b86a3d
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9851 (id 9851)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found My First Real Bug — and It Got Accepted!

*The moment that changed my perspective on cybersecurity forever… cybersecurity actually makes money!*

I’ll never forget that moment.

It was 2:00 a.m. My eyes were watering from hours of staring at the source code of a company on HackerOne, and I was seconds away from shutting it down for the night. But then something caught my eye. There it was: sensitive credentials, exposed as plain text, quietly logged where no one should have seen them.

This wasn’t just a mistake. This was a security flaw — a real flaw.

And so, by chance, I stumbled across my first approved vulnerability report.

# My First Steps in Bug Hunting

Like many security enthusiasts, I didn’t officially start out as a bug bounty hunter. I was acting as a developer — to be honest i used AI agent to help me also — fascinated by how systems worked and occasionally wondering how they could break. The idea of finding security vulnerabilities seemed almost mystical — something only elite hackers with years of experience could do.

My entry into bug hunting was my dream. I was troubleshooting an issue with a monitoring system at work when I decided to dig deeper into the codebase. What started as routine debugging became an obsession with understanding every line of code and every log entry.

The turning point came when I realized that security vulnerabilities aren’t always complex exploits requiring advanced hacking techniques. Sometimes, they’re simple oversights hiding in plain sight.

# The Discovery That Changed Everything

I was deep into reviewing a server application’s logging mechanism when something unusual stood out. The system used multiple logging levels — from routine info messages to highly detailed trace logs meant for debugging.

While combing through the trace-level code, I found a function that dumped configuration data to help developers troubleshoot. It seemed harmless — until I followed the execution path more closely.

That’s when it hit me.

The logs weren’t just capturing settings — they were spilling **authentication credentials** in plain text. No masking, no redaction, nothing.

**Picture this:** It’s like a hotel keeping a log for safety, but instead of noting *“Guest checked in with valid ID,”* they write, *“Guest checked in with passport number 123456789 and credit card 4532–1234–5678–9012.”* Same purpose — completely different risk.

*That was my ‘I struck gold’ moment — everything changed after that*

The vulnerable code was essentially doing this:

```
// Pseudocode representation
log_message = "Authentication details: username='" + username + "' password='" + password + "'"
write_to_log_file(log_message)
```
Instead of:

```
// Secure approach
log_message = "Authentication details: username='" + username + "' password='***MASKED***'"
write_to_log_file(log_message)
```
The implications hit me immediately. Anyone with access to these log files — system administrators, backup operators, or even attackers who gained file system access — could extract authentication credentials and use them to access network devices.

# Understanding the Impact

This wasn’t just a theoretical vulnerability. The exposed credentials could enable:

- **Lateral movement**: Using the credentials to access other systems on the network
- **Device manipulation**: Modifying configurations on monitored network equipment
- **Data exfiltration**: Accessing sensitive information from network devices
- **Compliance violations**: Storing credentials in logs often violates security policies

The scariest part? This vulnerability only appeared when trace-level logging was enabled, which meant it might go unnoticed during normal operations but could be triggered during troubleshooting sessions.

# Crafting the Report

Writing my first vulnerability report was intimidating. I had read countless security advisories, but creating one from scratch felt like stepping into uncharted territory. I structured my report to include:

1. **Executive Summary**: A clear, non-technical explanation of the issue
2. **Technical Details**: Specific code locations and vulnerable functions
3. **Impact Assessment**: Real-world scenarios where this could be exploited
4. **Proof of Concept**: Step-by-step reproduction instructions
5. **Remediation Recommendations**: Both immediate fixes and long-term improvements

I spent hours refining the language, making sure it was professional yet accessible, technical yet clear.

# The Waiting Game

After submitting the report, the waiting began. Days felt like weeks. I kept second-guessing myself — was this really a vulnerability? Had I missed something obvious? Was my analysis correct?

The response came faster than expected. The security team confirmed the vulnerability, assigned it a CVE identifier, and began working on a fix. They appreciated the detailed analysis and clear remediation suggestions.

# Validation and Recognition

Seeing my vulnerability report accepted and acted upon was surreal. It validated not just the technical finding, but my approach to security research. The company implemented the suggested fix and even acknowledged the thoroughness of the report.

More importantly, they explained how this discovery helped them identify similar issues in other parts of their codebase — a reminder that one good vulnerability report can have far-reaching security improvements.

# **Lessons I Learned**

## 1. Start Where You Are

You don’t need to be a penetration testing expert to find meaningful vulnerabilities. My very small background from my university as a developer and AI agent actually helped me understand the codebase better than someone approaching it purely from an attacking perspective.

**Key takeaway**: Your existing skills and knowledge are valuable assets in security research.

## 2. Read the Code, Don’t Just Run Tools

While automated scanning tools are useful, they often miss logic flaws and design issues that are only apparent when reading the actual code. My vulnerability was found through manual code review, not automated testing.

**Key takeaway**: Combine automated tools with manual analysis for the best results.

## 3. Think Like a Defender and Attacker

Understanding both perspectives helped me articulate the impact clearly. I could explain not just how the vulnerability worked, but why it mattered from a business and security standpoint.

**Key takeaway**: Good vulnerability reports tell a complete story from discovery to impact to resolution.

## 4. Documentation is Crucial

The time I spent documenting my findings, creating clear reproduction steps, and suggesting specific fixes made the difference between a report that gets ignored and one that gets acted upon quickly.

**Key takeaway**: A well-documented vulnerability report is more likely to be accepted and fixed promptly.

## 5. Context Matters

Understanding the application’s purpose and architecture helped me identify why this particular vulnerability was significant. It wasn’t just about credentials in logs — it was about the specific type of credentials and their potential for network-wide compromise.

**Key takeaway**: Learn the business context and technical architecture of your targets.

# The Bigger Picture

This experience taught me that cybersecurity isn’t just about sophisticated attacks and complex exploits. Sometimes, the most dangerous vulnerabilities are simple oversights in everyday code — the kind that anyone can find if they know where to look and what questions to ask.

It also reinforced the importance of secure coding practices. A simple check for sensitive data before logging could have prevented this entire vulnerability. Security isn’t just about firewalls and encryption; it’s about thoughtful development practices at every level.

# Advice for Aspiring Bug Hunters

If you’re starting your bug hunting journey, here’s what I wish someone had told me:

**Start small and local**: Don’t aim for the most complex targets initially. Look for issues in software you already understand or use regularly.

**Read the documentation**: Understanding how something is supposed to work makes it easier to spot when it’s working incorrectly.

**Focus on data flow**: Follow how sensitive information moves through the system. Where does it come from? Where does it go? Where might it leak?

**Learn to write clearly**: Technical communication skills are just as important as technical analysis skills.

**Be patient and persistent**: Not every anomaly is a vulnerability, but every vulnerability starts as an anomaly that someone noticed and investigated.

**Respect the process**: Follow responsible disclosure practices and respect the organizations you’re helping to secure.

# Looking Forward

That first accepted vulnerability report opened doors I didn’t even know existed. It led to more security research opportunities, deeper understanding of software architecture, and eventually a career pivot toward cybersecurity.

But more than career benefits, it gave me confidence that security research is something anyone can learn. You don’t need a computer science PhD or years of hacking experience. You need curiosity, patience, and the willingness to dig deeper when something doesn’t look quite right.

# At The End Remember

The best time to start looking for vulnerabilities was yesterday. The second-best time is now.
