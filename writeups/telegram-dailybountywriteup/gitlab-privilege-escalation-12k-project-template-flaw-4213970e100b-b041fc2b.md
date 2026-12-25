# GitLab Privilege Escalation

- **Source URL:** https://masimshahzad.medium.com/gitlab-privilege-escalation-12k-project-template-flaw-4213970e100b
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How custom project templates copied private repositories, confidential issues, and merge requests into an attacker’s project.

A GitLab privilege escalation reported in 2019 turned a convenience feature into a data leak. Researcher jobert found that creating a project from a custom template could export another group’s project, including content hidden from guests, into a project the attacker controlled. Three gaps lined up: the template lookup trusted a group ID from the request, the project search ignored feature-level permissions, and the background export job never re-checked who asked for it. GitLab awarded a $12,000 bounty.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Broken authorization in custom project template creation, leading to privilege escalation and disclosure of private project data
- **CWE (analytical mapping, not source-reported):** CWE-863 (Incorrect Authorization), CWE-862 (Missing Authorization)
- **CVE:** None (HackerOne lists CVE ID as None); CVSS: Critical (9–10)
- **Bounty:** $12,000

### How the GitLab Privilege Escalation Worked

GitLab EE lets administrators offer custom project templates: projects in a designated group that users can copy when creating a project. The copy is made by exporting the template into the new project.

First, the template lookup accepted a subgroup ID from the creation request. Instead of limiting templates to the configured group, it listed projects in whatever namespace that ID named, so an attacker could target any group.

Second, candidate templates went through a project finder that confirmed the user could access a project, but not the user’s access level. A public project can still hide its repository, issues, snippets, and merge requests from guests, yet such projects were returned as usable templates.

Third, once the new project was saved, a job exported the chosen template and imported the result into the attacker’s project. The export worker assumed authorization had already happened and never verified that the requester could export that project. That also left room for timing problems, such as a user losing access while a queued job waits.

A normal signed-in user could thus start a new project, choose a custom template, name a public project whose contents were restricted, and supply that project’s group. Minutes later, the repository, confidential issues, private snippets, merge requests, and CI data appeared in the attacker’s project. GitLab noted that groups such as gitlab-org had public projects with restricted features, making the exposure realistic on GitLab.com.

jobert reported the issue on September 6, 2019. GitLab fixed the main impact in versions 12.2.5, 12.1.9, and 12.0.9, awarded the bounty on September 11, 2019, and disclosed the report on November 27, 2019.

### Business Impact

Project exports bundle source code, confidential issues, security discussions, configuration, and integration settings. Unauthorized copies can expose intellectual property, internal plans, and secrets in project settings, even when the project looks public.

### Developer Fixes and Defense-in-Depth

Authorize at every stage, especially inside background jobs, using the permissions of the user who requested the work:

def resolve\_template(user, name, group\_id, allowed\_template\_groups):

if group\_id not in allowed\_template\_groups:

raise PermissionError("Group is not a configured template source")

template = find\_template(group\_id, name)

if template is None or not user.can(template, "download\_code"):

raise PermissionError("Template is not available to this user")

return template

def run\_export\_job(user\_id, template\_id, destination\_id):

user, template = load\_user(user\_id), load\_project(template\_id)

if not user.can(template, "download\_code"):

audit("export denied", user\_id, template\_id)

return None

return export\_into(template, destination\_id)

Ignore client-supplied group IDs unless they match server-side configuration, check feature-level visibility rather than project visibility alone, and add regression tests that try to template restricted projects.

### Key Takeaways

1. **Public is not the same as readable:** Feature-level restrictions can hide repositories and issues inside public projects.
2. **Background jobs must authorize again:** Workers that trust upstream checks inherit every upstream mistake and add timing risks.
3. **Never trust client-supplied scope:** A group or namespace ID from the request must be validated against server-side configuration.

*Source credit: Original disclosure by jobert, HackerOne report #689314 (reported Sep 6, 2019; disclosed Nov 27, 2019). This case is not listed in Awesome-Bugbounty-Writeups; it was found through independent research of public HackerOne disclosures. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
