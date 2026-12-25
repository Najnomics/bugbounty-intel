# Join any project = Critical

- **Source URL:** https://medium.com/@etfchg18/join-any-project-critical-b3625d09876e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240924131939/https://medium.com/@etfchg18/join-any-project-critical-b3625d09876e
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7348 (id 7348)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
In one of the applications that provide services and which work on projects, a bug was able to penetrate users’ privacy by being able to join projects.

Let’s explain it in detail

At first I worked on a recon to collect all the parameters that enable users to join the project , Whether joining is through a private or public project, a personal invitation, or an invitation via a link, this is what I got:

/project/\<name project>/?already\_accepted

/project/\<name project>/?auto\_accepted&invite\_hash=public-join

bug : /project/\<name project>/invite?join&show\_welcome

When the /invite?join&show\_welcome parameter is used at the end of the project path, it means that the application does not properly verify the user’s permissions before adding them to the project. By specifying this path, the user is allowed to join without any verification or authorization

I can’t show screenshots of the app to make it more clear, I hope it gives you ideas for your tests.
