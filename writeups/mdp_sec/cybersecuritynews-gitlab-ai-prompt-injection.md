# cybersecuritynews-gitlab-ai-prompt-injection

- **Source URL:** https://cybersecuritynews.com/gitlab-ai-prompt-injection/
- **Fetched:** 2026-12-12
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

GitLab began embedding hidden instructions for AI coding agents in issue and task pages with its 19.2 release in July 2026. The text does not appear when a developer opens an issue in a browser, but an agent that reads the underlying HTML can pick it up.

The original wording told agents to read repository files, follow their guidance and treat GitLab’s command-line tool as required. GitLab has since merged a change that makes those directions less forceful.

Developer Mubelotix described the discovery in a [December 10 disclosure](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) after a coding agent flagged unexpected instructions while reading an internal issue. The developer initially suspected someone had planted the text.

Instead, it came from GitLab’s own page template. The report did not document a breach, unauthorized command execution or data theft. It showed that an agent could receive instructions its operator had never seen.

## **GitLab AI Prompt Injection**

The [original GitLab merge request](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/240378) explains the goal: give an agent enough context to understand a project from a work item URL without cloning the repository. The block, labeled “GitLab AI Context,” identifies the GitLab instance and the project or group.

For project pages, it can also identify the repository and its default branch and point to existing files such as `README.md`, `CONTRIBUTING.md` and `AGENTS.md`. The last of those is intended to give coding agents project-specific guidance.

GitLab checks whether the viewer has permission to read the code before including repository details and key-file links. Someone who can see a public issue backed by a private repository does not get those details through the block.

That check protects repository information, but it does not decide whether an agent should follow the text it receives. The two questions are separate: what may the agent read, and who gets to tell it what to do?

The original block called GitLab’s CLI, `glab`, “required tooling” and linked to its README on GitLab.com. The link pointed to the current file rather than a fixed revision.

That meant an agent reading an issue on a company’s own GitLab server could be directed to guidance that changes outside the company’s control. Fetching the issue did not itself install the CLI or run a command. What happened next depended on the agent’s behavior and the tools it was allowed to use.

That distinction matters for indirect prompt injection, where an agent mistakes instructions in retrieved content for directions from its operator. The GitLab text was a product feature, not a confirmed malicious payload.

Still, it reached the model through the same kind of channel that hostile content can use. Cyber Security News previously covered a [separate GitLab Duo prompt injection finding](https://cybersecuritynews.com/gitlab-duo-inject-vulnerability/) involving source code exposure. That finding was not tied to this work item feature.

## **What GitLab changed and what teams can check**

After the disclosure, a GitLab engineering manager responded, and GitLab merged [merge request !280416](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416). It replaces “Required tooling” with “Available tools,” presents repository files as references rather than ordering agents to follow them, and points to official CLI documentation instead of the raw README.

The merge confirms the change landed in GitLab’s main development branch, not that it has reached every installation. Mubelotix reported finding no instance-wide off switch and asked GitLab to add one. The merged change does not add that setting.

For teams using coding agents, a useful first check is to compare what a developer sees on an issue page with what the agent’s fetch tool actually passes to the model.

An agent asked to summarize an issue should not be able to install software, create branches or open merge requests without separate approval. Keeping read-only agents away from unrelated credentials also limits the impact of a bad decision, a concern highlighted in our [coverage of credential exposure in AI agents](https://cybersecuritynews.com/ai-agents-4/).

GitLab’s [agent security guidance](https://docs.gitlab.com/user/duo_agent_platform/security_threats/) describes safeguards such as isolated execution environments, prompt scanning and human approvals for supported Duo sessions. Those controls should not be assumed to cover a third-party coding agent fetching a GitLab URL.

The revised wording makes the block less likely to sound like an order, but the decision still belongs to the agent and its operator. A work item can tell an agent what a project is about without giving it permission to act.
