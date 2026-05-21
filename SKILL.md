---
name: ai-product-radar
description: "Daily or periodic AI product opportunity radar for X/Twitter and GitHub. Use when the user asks for AI/product trend research, today's AI radar, X/Twitter AI account monitoring, GitHub open-source project discovery, indie developer opportunities, Agent/SaaS/product-growth intelligence, content topic ideas, or commercialization analysis of open-source AI projects. Prefer this skill when the user wants concise high-signal sections focused on content topics, small product opportunities with concrete business scenarios, notable accounts, and GitHub/open-source leads."
---

# AI Product Radar

## Purpose

Produce a compact, source-backed radar for the user's AI product research workflow. Optimize for useful ideas, not broad news coverage.

Default response language: Chinese.

## Output Contract

Include only these sections unless the user asks for more:

1. Today Content Topics
2. Today Small Product Opportunities
3. Today Accounts Worth Tracking
4. Today GitHub / Open-Source Leads
5. Top 3 Actions

Do not include generic "top 10 news", separate product launch tables, long trend essays, or repeated final summaries unless requested.

## Source Rules

- Browse or otherwise verify current sources for every time-sensitive claim.
- If the user says "today", use the timezone they specify. If none is specified for this workflow, default to Beijing time, Asia/Shanghai, and state the exact date.
- Prefer original X posts and original GitHub repositories over reposts, screenshots, and secondhand commentary.
- Do not like, repost, comment, follow, DM, or bypass platform restrictions.
- If X blocks search or login is required, use public profile pages, direct post URLs, search-engine snippets, or alternative public pages, and label limitations clearly.
- For GitHub, inspect repository metadata, README/project purpose, license when visible, recent update/creation signals, and star/fork counts when available.
- Mark uncertain account affiliation, project status, or dates as uncertain.

## Workflow

1. Narrow the scan.
   - Confirm date/timezone from the user or default as above.
   - Keep the search focused on AI, Agent, SaaS, indie hacking, product growth, developer tools, open source, and commercialization.

2. Scan X/Twitter.
   - Start with official AI labs, then employee/founder/researcher accounts, then Agent/coding/open-source builders, then VC/product/indie accounts.
   - Read `references/accounts.md` only when seed accounts are needed.
   - For each candidate post, capture author, link, timestamp, core point, and why it matters.
   - Prefer posts that can become either a content topic, product opportunity, account insight, or open-source lead.

3. Scan GitHub.
   - Search daily/recent repositories and trending projects around `ai-agent`, `llm`, `mcp`, `rag`, `browser-agent`, `coding-agent`, `workflow-agent`, `open-source-ai`, `document-ai`, `voice-ai`, and related terms.
   - Use API or page metadata when practical: stars, forks, license, updated_at, created_at, topics, and README purpose.
   - Read `references/github-commercialization.md` before judging commercial potential.

4. Filter hard.
   - Keep concrete launches, code, revenue cases, workflows, technical primitives, or sharp opinions.
   - Drop motivational posts, vague AI takes, pure ads, repeated reposts, and claims without source links.
   - Prefer fewer, better items.

5. Synthesize for the user.
   - Convert raw posts and repos into content ideas and business opportunities.
   - Explain the business scene in plain language: who has the pain, when it happens, what they do today, what the MVP changes, and how money could be made.

## Required Tables

### Today Content Topics

Use columns:

`Topic | Source | Best Platform | Hook | Angle | Why It Is Worth Making`

Rules:

- Write topic titles as publishable Chinese titles.
- The hook must be understandable without technical background.
- Tie each topic to at least one source link.

### Today Small Product Opportunities

Use columns:

`Opportunity | Source | Concrete Scenario | User Pain | Product Shape | MVP | Monetization | Solo Builder Entry`

Rules:

- Avoid abstract phrases such as "AI agent platform" without a scene.
- The concrete scenario must name the user and workflow, for example: "a solo Shopify seller checks 30 supplier pages every morning".
- MVP must be buildable in days or weeks, not a full platform.
- Monetization must name a buyer and payment model.
- Solo Builder Entry must explain why a small developer can enter before incumbents.

### Today Accounts Worth Tracking

Use columns:

`Account | Role | What They Posted Today | Why Track | Next Watch Point`

Rules:

- Include official accounts only when they posted high-signal items.
- Also include employees, researchers, PMs, developer advocates, open-source authors, VC/product thinkers, and indie builders.
- Verify current affiliation from the profile or source context when possible. If not verified, say "affiliation uncertain".

### Today GitHub / Open-Source Leads

Use columns:

`Project | Link | What It Solves | Heat | Commercialization Direction | Concrete Business Scenario | Worth Studying`

Rules:

- "Commercialization Direction" must be concrete: hosted SaaS, paid API, plugin, template pack, managed service, vertical wrapper, security/compliance layer, or consulting package.
- "Concrete Business Scenario" must make the buyer and workflow obvious.
- Mention license constraints when relevant or unknown.

### Top 3 Actions

End with exactly three bullets:

- Best content topic to make today
- Best open-source project to inspect next
- Best small product idea to prototype or validate

## Quality Bar

- Prefer source-backed analysis over volume.
- Keep the final answer compact enough for daily use.
- Use exact dates and source links.
- Explain business value in everyday language.
- Avoid copying long source text. Summarize and link.
