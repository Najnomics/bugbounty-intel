# When Permissions Don’t Match Reality

- **Source URL:** https://medium.com/@TakiasSec/when-permissions-dont-match-reality-a-business-logic-flaw-in-cloud-data-science-platforms-4f3d0a68fab0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905202113/https://medium.com/@TakiasSec/when-permissions-dont-match-reality-a-business-logic-flaw-in-cloud-data-science-platforms-4f3d0a68fab0
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9991 (id 9991)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# When Permissions Don’t Match Reality: A Business Logic Flaw in Cloud Data Science Platforms

In today’s cloud-driven world, role-based access control (RBAC) is the backbone of secure and efficient collaboration. It ensures that team members get the right access — no more, no less — tailored to their responsibilities. But what happens when the permissions promised by documentation don’t line up with what users actually experience?

During a recent security and usability assessment of a widely used cloud-based data science platform, I uncovered a subtle yet impactful business logic flaw involving the **developer** role. This discovery highlights how misaligned permissions can silently sabotage teamwork and productivity.

## The Promise: What the Developer Role Should Allow

According to the official documentation, users assigned the developer role in a project should be able to:

- View detailed project information and settings.
- Create, modify, and delete resources within the project.
- Launch the integrated development environment (IDE) to write and run code.
- Execute code cells interactively.
- Access information about their assigned access rights.

These capabilities are fundamental for developers to collaborate effectively, experiment, and contribute code within shared projects.

## The Reality: What Actually Happens

To test these permissions, two accounts were set up:

- **Account 1:** Created a new project.
- **Account 2:** Was assigned the developer role on this project.

When logged in as Account 2, several critical functionalities were unexpectedly blocked:

- **Editing the project name** was impossible.
- **Modifying general project settings** was disallowed.
- **Adding or managing labels** could not be performed.
- **Launching the IDE** was not permitted.
- **Executing code cells** within the project was blocked.

The developer role holder could only view basic project information and resources — a clear mismatch with the documented privileges.

## Why This Matters: Impact on Collaboration and Trust

While this issue does not constitute a direct security vulnerability, its impact on daily workflows is significant. Developers are effectively prevented from doing essential work, leading to confusion and wasted effort trying to perform tasks they expect to be able to do.

This mismatch between documented and actual behavior undermines trust in the platform’s documentation and reliability. In collaborative environments, such inconsistencies can slow down development cycles and cause frustration among users.

## Recommendations for Platform Providers

- **Ensure Alignment Between Documentation and Implementation:** Review and update role permissions so that they match the officially documented capabilities.
- **Clarify Intentions in Documentation:** If certain restrictions are deliberate, documentation should be updated to reflect the actual permissions granted.
- **Enhance User Feedback:** The platform should clearly notify users when an action is blocked due to insufficient permissions to avoid confusion.
- **Implement Rigorous Testing:** Automated tests should validate that role permissions behave consistently with expectations across updates.

## Final Thoughts

Role-based access control is more than just a security measure — it’s a foundation for seamless teamwork. This experience serves as a reminder that even non-security issues like business logic flaws can erode user trust and efficiency if left unchecked.

As cloud platforms grow increasingly complex, developers and security researchers alike should pay attention to how roles and permissions are enforced — because sometimes, the devil is in the details.

**Thanks for reading! Follow me for more bug bounty stories, and feel free to drop a comment if you’ve found something similar.**

**Feel free to reach out if you want tips on bug hunting or to discuss this writeup! ❤️**

#BugBounty #businesslogic #WebSecurity #EthicalHacking #Writeup
