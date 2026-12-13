# Web LLM Attacks

- **Source URL:** https://systemweakness.com/web-llm-attacks-how-hackers-turn-chatbots-into-backdoors-c2ce79fea071?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261209084433/https://systemweakness.com/web-llm-attacks-how-hackers-turn-chatbots-into-backdoors-c2ce79fea071
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10656 (id 10656)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 🌐 Web LLM Attacks: How Hackers Turn Chatbots into Backdoors

*“It’s just a chatbot, what could go wrong?” That’s what one CTO told me during a pentest. By the end of the engagement, their shiny AI-powered web app was* generating SQLi payloads against itself

*.*

Welcome to the world of **Web LLM Attacks**, where the front-facing chatbot isn’t just customer support — it’s the **attack surface**.

## 1️⃣ The New Attack Surface: Chatbot Meets Web App

In 2025, web apps increasingly embed **LLMs directly into workflows**:

- **Banking portals** with AI assistants (“Ask me about your transactions”)
- **E-commerce stores** with AI shopping guides
- **Developer platforms** with AI query builders
- **Customer support bots** integrated with CRM and ticketing APIs

The moment you hook an LLM into **backend APIs, databases, or internal knowledge bases**, you’ve created a **new injection point**.

And unlike SQL or XSS, this isn’t just about escaping syntax. This is about **convincing an AI model to betray the system it lives in**.

## 2️⃣ Common Web LLM Attack Vectors

Let’s walk through the **main categories of Web LLM exploitation**.
