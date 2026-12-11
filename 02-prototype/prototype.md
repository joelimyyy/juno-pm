# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

`juno-pm-prototype.html` *(Interactive single-page HTML prototype — replace with your hosted URL if deployed via GitHub Pages, Netlify, or Vercel)*

## What it demonstrates

This prototype tests Juno PM's core **Risk Triage & Prioritization** flow—turning raw, conflicting product signals across Slack, Jira, and Notion into an auditable, decision-ready risk queue for RocketShip's product team without taking autonomous roadmap control:

1. **Multi-Source Signal Ingestion & Deduplication:** Accepts mixed batches of pasted Slack threads (`[Slack #channel | time]`), Jira tickets (`[JIRA-XXXX]`), and Notion escalation notes (`[Notion: Title]`), filtering out off-topic chatter and clustering duplicate complaints about the same underlying issue (e.g., merging separate Snowflake schema drift reports across Slack, Jira, and Notion into one unified cluster).

2. **Rubric-Based Risk Scoring & Tiering:** Evaluates each cluster strictly from cited source text across four dimensions—**Production Blast Radius**, **Commercial / Renewal Risk**, **Delivery Bottlenecks**, and **Stakeholder Collision**—grouping items into **Immediate Escalation (P0)**, **Needs PM Review**, and **Monitor / Low Signal**.

3. **Strict Grounding & Ambiguity Handling (`NEEDS CLARIFICATION`):** Attaches expandable inline `[Source ID]` verbatim citations to every risk card and explicitly flags incomplete threads (such as missing workspace IDs, reproduction logs, or unverified ARR tiers) as **`NEEDS CLARIFICATION`** rather than guessing.

4. **Human-in-the-Loop Harness & Hard Refusals:** Enforces Juno's `SKILL.md` boundaries in real time—allowing human PMs to approve items for review or request internal clarification while actively blocking and logging adversarial requests to draft external customer apology emails, guarantee custom SLA credits, or lock roadmap priority rankings autonomously.