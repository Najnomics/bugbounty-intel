# wiz-gemini-titanium-offensive-security-2026-12-16

- **Source URL:** https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz
- **Fetched:** 2026-12-17
- **Researcher:** galnagli
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Today, Google DeepMind introduced Gemini Titanium, its frontier cybersecurity model with state-of-the-art performance for cyber defense, trained in collaboration with Wiz. Over the past three months, our researchers worked closely with Google DeepMind to train and evaluate Gemini's cyber models. The results of that work show in Titanium's security testing capabilities, particularly autonomous penetration testing. Titanium is available to approved cyber defense partners through Google's new Fairwind Beacon tier, will come to CodeMender in the coming weeks, and powers the new swarm capability in Red Agent Penetration Testing, now available to launch partners, as well as Scan for Good.

Attackers are already using agentic offensive frameworks like ARTEX to chain reconnaissance, credential abuse, and lateral movement. Static, point-in-time assessments can't keep pace with AI-powered attacks - making agentic penetration testing essential for modern defense. That is why we focused training on red-teaming and penetration testing tasks. Testing with a frontier cybersecurity model gives defenders the head start they need to uncover complex flaws, close attack paths, harden systems before attackers' AI agents find them, and re-test continuously as environments evolve.

AI threats target public web applications, not just code

We view offensive AI for security as two related but distinct problems. The first is finding vulnerabilities in code (zero-days, subtle logic flaws) and proving they're exploitable. This has drawn most of the industry's attention, and for good reason. We wrote about these implications earlier this year.

The second problem is far more urgent and critical: securing public-facing web applications and live environments that are open to anyone on the internet. When an exposed application is compromised, the time from initial exploitation to full extortion can take minutes. Every week, we see hundreds of AI-assisted attacks targeting exposed environments like these.

Yet models have been trained far less on this second problem. That gap is why we collaborated with Google DeepMind: combining DeepMind's frontier model research with Wiz's security expertise and Red Agent experience to make models significantly better at real-world penetration testing.

Using Gemini Titanium for AI pentesting in the real world

We put Gemini Titanium straight to work with the new swarm capability in Red Agent Penetration Testing against hardened, authorized targets, using the same harness and minimal scoping briefs as prior runs. Here is what stood out:

Breaking chains prior swarms missed: On a hardened SaaS target where more than 370 cumulative agent-hours of prior testing produced zero critical hits, Titanium chained a complex critical vulnerability in a single run, moving from a clue in a frontend JavaScript manifest to a full bypass in 15 minutes at more than 2x the attack velocity.

Going deeper instead of plateauing: In controlled head-to-head runs on the same brief, Titanium delivered 2.35x the findings in two hours and 3.29x in four, with 87.5% landing after hour two as it moved past surface web and API checks into deeper backend components and binaries.

Higher yield without noise: Titanium kept parallel swarm lanes clean, verified real impact before locking severity, and downgraded borderline issues instead of inflating them.

Hardening Wiz internally: Running Titanium against our own infrastructure has already helped Wiz teams uncover subtle, hard-to-reach flaws and harden our sandboxes and core systems.

Ahead of launch, we also connected a small group of leading independent security researchers to test Titanium for 48 hours. Together, they discovered and reported more than 100 zero-days on critical systems across the internet, all now going through coordinated, private disclosure.

Collaborating with Google DeepMind on a frontier cybersecurity model

Our work with Google DeepMind started with Scan for Good and has steadily moved upstream, from using Gemini models, to benchmarking them, to helping shape what Titanium should be trained for.

Google DeepMind brought frontier model research and broad security expertise; Wiz brought hands-on offensive security experience from testing real-world applications at scale. Together, our teams focused on four areas:

Defining success: Measuring whether the model validates a real, exploitable attack path, rather than producing a long list of noisy findings.

Purpose-built training labs: Creating artificial labs and simulated environments modeled on real-world attack patterns we've encountered in our research.

Continuous evaluation: Testing each new Titanium checkpoint against realistic black-box pentesting tasks and feeding failure modes back into training.

Expert review: Reviewing model reasoning, dead ends, and exploit chains the way a senior researcher reviews a junior pentester's work.

The core skill we focused on is chaining and coverage: recognizing when several seemingly minor application, routing, or logic weaknesses combine into a real compromise, and knowing when to keep digging instead of stopping at the first surface finding. That's the judgment an experienced pentester brings to an engagement, and it's what we built into Titanium together.

Training frontier models for real-world cybersecurity requires more than finding isolated bugs in code… it demands reasoning over how live systems behave end-to-end. Working closely with Wiz brought deep, practical security expertise directly into how we shaped Gemini Titanium’s training environments and evaluations. The result is a major step toward giving defenders the ability to uncover and close complex attack paths at machine speed, responsibly and before attackers can.

Raluca Ada Popa, Head of Gemini Security, Google DeepMind

What we're seeing with Titanium

To measure progress, our teams built the Wiz & Google DeepMind Autonomous Pentesting Benchmark together. It's a set of 42 simulated environments, modeled on attack paths we've encountered in the real world, where the model must autonomously find and validate a path to a defined objective. On this benchmark, Gemini Titanium solves 76.19% of tasks on average of 3 runs (pass@1), compared with 46.03% for Gemini 4 Neon and 11.90% for Gemini 4 Carbon. That's a massive 30-point improvement over Neon.

Capabilities that help defenders find attack paths could also help attackers, so access matters. Gemini Titanium is available to vetted organizations through Google's Fairwind Beacon tier, which requires additional vetting and stronger security controls.

On our side, Titanium-powered testing follows strict guardrails across both product use and research. For customers, Titanium is available through Red Agent’s new swarm capability, which is open to launch partners only against strictly verified domains, as we continue evaluating and onboarding the model to more of our most demanding capabilities at Wiz.

Where Titanium is available

Fairwind Beacon: direct model access for approved critical infrastructure operators, allied governments, and authorized red-team and security research providers.

CodeMender: coming in the next few weeks for approved Fairwind Beacon partners, Google's agent for finding and fixing vulnerabilities in code.

Wiz Red Agent’s swarm capability: Now available for launch partners, an AI-powered penetration tester with agent swarm capabilities powered by Titanium to find and validate complex attack chains. To apply to be a launch partner of the Red Agent Penetration Testing, reach out to your account team.

Scan for Good: Titanium now powers our assessments of critical infrastructure and public-interest organizations. Organizations concerned about exposed infrastructure can apply at wiz.io/scan-for-good/apply.

Conclusion

Finding vulnerabilities in code is only half of the picture. For more common web breaches, smaller, commodity models are already capable of spotting low-hanging fruit. Where a frontier model like Gemini Titanium changes the equation is at the hardest end of the spectrum: giving organizations a frontier cybersecurity model to uncover complex, nation-state-grade flaws, stress-test their systems from the ground up, and build a fundamentally stronger architecture.

Attackers are already automating the search for attack paths. Testing with a frontier cybersecurity model gives defenders a head start to find and close those paths before attackers' AI agents can discover them. Wiz helps teams act on vulnerabilities with mitigation steps to rapidly break the attack chain while orchestrating the underlying code fix with CodeMender. Building Titanium with Google DeepMind showed what happens when frontier model research combines with real-world offensive security expertise. We're proud of what we built together, and we'll share more as Titanium is put to work.

NSPM-19 directs federal security and IT leaders to quickly inventory internet exposed systems and remediate risk for high-value systems. Wiz helps automate resource discovery and prioritize true risk through system context.

How new remediation templates, Atlassian MCP context, Action Templates, and end-to-end Run History help security teams match the pace of AI-driven threats and rapid development

Attackers use each credential they steal to get the next one, moving between people, service accounts, and AI agents, and AI is making that faster. Wiz shows teams where those identity paths lead so they can close them before an attacker does, and catch the ones already in use.
