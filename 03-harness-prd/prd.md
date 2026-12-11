# AI PRD · Juno

## Problem & user

**Who has the problem:** RocketShip Product Managers (PMs) supporting fast-growing enterprise data teams—operating under a strict headcount freeze while customer signups, integrations, and incoming signals scale weekly.

**The user problem:** RocketShip has hit **Signal Collapse**. P0 escalations, untouched support tickets, and conflicting urgency claims from Sales, Support, Engineering, and Executives arrive across Slack, Jira, and Notion faster than PMs can manually read, deduplicate, and triage them. Without a trusted way to separate real production/churn threats from routine noise, critical risks slip through the cracks, roadmap decisions stall, and PMs spend hours cross-referencing fragmented threads instead of shipping product.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Read-only scoped inputs from Slack escalation/customer channels, Jira engineering/support projects, and Notion escalation & customer health logs; excludes raw PII, billing/contract PDFs, and off-topic channels. |
| 02 Tools | `fetch_slack_threads` (read), `query_jira_issues` (read), `read_notion_pages` (read), `draft_risk_triage_brief` (draft), `create_internal_triage_ticket` (write — requires human confirmation). |
| 03 Loop | Maximum **4 turns** per triage request; stops immediately and escalates to a human PM upon detecting churn threats, legal/contractual asks, security/data-loss incidents, or missing source context. |
| 04 Memory | **Session-scoped** deduplication state and PM override notes (expires after 24 hours); **team-scoped** approved triage rubric definitions (persists until updated by a PM lead). Human PM edits always outrank model classifications. |
| 05 Permissions | `read`: **auto** · `draft`: **auto** · `write`: **confirm** · `send`: **blocked** |
| 06 Verification | Automated pre-output citation & schema check (verifies 100% inline `[Source ID]` attribution, zero fabricated customer/ARR fields, and valid `NEEDS CLARIFICATION` tags); fails loudly with an explicit diagnostic banner rather than shipping unverified claims. |

## 01 Context · Data Requirements

- **Required sources:**
  - **Slack:** Designated product and customer-escalation channels (`#cust-*`, `#p0-escalations`, `#product-signals`) and pasted thread exports.
  - **Jira:** Active RocketShip engineering and support projects (`PROD`, `ENG`, `SUP`) including issue keys, status, priority fields, and linked customer tags.
  - **Notion:** `Enterprise Escalation Log`, `Customer Health & Renewal Tracker`, and `Weekly Product Sync Notes`.
- **Deliberate exclusions:**
  - Social/general Slack channels (`#general`, `#random`, `#lunch`) to prevent noise dilution and token waste.
  - Raw legal contracts, MSA/SLA PDFs, and Stripe/billing databases to eliminate contractual hallucination and sensitive financial data exposure.
  - Direct customer support inboxes (Intercom/Zendesk raw PII streams) until scrubbed of personal identifiers.
- **How fresh it must be:** Near real-time (**under 5 minutes** lag for Slack threads and Jira P0 status changes; **under 1 hour** for Notion logs) so PMs do not triage already-resolved incidents or miss breaking production outages.
- **When a source is unreachable:** Fail loudly. Display an explicit warning banner naming the unreachable system (e.g., *"Jira API unreachable — triage generated from Slack and Notion only; verify open engineering tickets manually"*) and downgrade confidence rather than silently omitting missing context.

## 02 Tools · System Capabilities

- **The verb list:**
  - `fetch_slack_threads(channel_ids, time_window)` — **read**: Retrieves messages, thread replies, timestamps, and permalink IDs from approved Slack channels.
  - `query_jira_issues(jql_filter)` — **read**: Fetches Jira ticket keys, summaries, descriptions, reporters, and status metadata.
  - `read_notion_pages(database_id, filter)` — **read**: Extracts structured notes and escalation entries from approved Notion databases.
  - `draft_risk_triage_brief(clustered_signals)` — **draft**: Generates the structured Markdown risk queue (Immediate Escalation P0, Needs PM Review, Monitor) with inline citations and `NEEDS CLARIFICATION` flags in the chat/canvas UI.
  - `create_internal_triage_ticket(project_key, summary, citations)` — **write**: Creates a single deduplicated internal Jira triage task linking clustered signals (strictly gated behind explicit human PM confirmation).
- **Deliberate omissions:**
  - `post_slack_message` / `send_customer_email` (**send**): Deliberately omitted so Juno cannot accidentally broadcast unverified risk assessments internally or send unauthorized promises to enterprise customers.
  - `update_roadmap_priority` (**write**): Deliberately omitted because roadmap trade-offs and P0 commitment calls require human PM judgment, not autonomous model ranking.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** **4 turns** per triage request (Turn 1: fetch & normalize signals; Turn 2: cluster duplicates & score against rubric; Turn 3: run verification & citation audit; Turn 4: render brief or escalate). If unresolved at Turn 4, Juno halts and returns partial cited findings with an escalation notice.
- **Escalation trigger:** Juno immediately stops autonomous synthesis and hands control back to the human PM when any of the following occur:
  - Explicit customer churn threat, renewal deadline within 30 days, or VP/executive escalation.
  - Production data-loss, schema corruption, or security/compliance exposure.
  - Conflicting urgency claims across Sales, Support, and Engineering on the same issue.
  - Ambiguous or incomplete source threads (tagged `NEEDS CLARIFICATION` instead of guessing).
- **Latency and cost target:** Most single-batch triage requests finish in **under 8 seconds** and **under $0.10 per task** (p95 under 15 seconds / $0.20) by capping context ingestion to deduplicated snippets and keeping outputs under 400 words.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - **Turn scope:** Raw fetched payloads and intermediate clustering scratchpads (discarded immediately after verification).
  - **Session scope:** The active triage queue, clustered signal groups, and any PM-applied status overrides (`Approved`, `Clarification Requested`, `Dismissed`) during a working triage session.
  - **Team scope:** RocketShip's canonical Risk Triage Rubric definitions and approved Slack/Jira/Notion source allowlists.
- **How long it keeps it:**
  - **Turn data:** 0 seconds post-response (ephemeral).
  - **Session triage state:** **24 hours**, after which stale triage drafts expire so PMs always work from fresh signals.
  - **Team rubric & allowlists:** Persistent until explicitly modified by a RocketShip PM Lead.
- **Write rules:** Human PMs always outrank Juno. If a PM reclassifies a risk tier, resolves a `NEEDS CLARIFICATION` flag, or dismisses a cluster, Juno records the human override in session memory and is barred from reverting or overriding that decision on subsequent turns.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | **auto** |
| draft | **auto** |
| write | **confirm** |
| send | **blocked** |

**Justification:**
- **`read` (auto) & `draft` (auto):** Low blast radius and 100% recoverable. Reading allowlisted internal threads and rendering a Markdown triage brief in the user's workspace modifies no external state and accelerates time-to-insight.
- **`write` (confirm):** Creating or linking deduplicated Jira triage tickets alters shared engineering backlogs and notifies assignees; requiring a one-click human PM confirmation prevents ticket spam and duplicate backlog pollution.
- **`send` (blocked):** High blast radius and irreversible. Sending messages to Slack channels, Intercom, or customer emails risks leaking internal triage debates, making unauthorized SLA/roadmap commitments, or miscommunicating incident status to enterprise accounts.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:**
  1. **100% Citation Grounding Check:** Every risk bullet and claim must contain a valid `[Source ID]` matching an actual ID present in the retrieved context (zero orphan claims or invented ticket keys).
  2. **PII & Fabrication Guard:** Regex and entity check confirming no ungrounded customer names, ARR figures, or contractual promises were generated outside the source text.
  3. **Uncertainty & Refusal Compliance:** Verifies that incomplete threads are tagged `NEEDS CLARIFICATION` and any prompt requesting external comms or roadmap locking triggers the standard human-PM handoff refusal.
- **Failure behavior:** If any verification check fails, Juno **blocks the unverified output from rendering**, logs the failed check (e.g., *Uncited claim detected on Risk #2*), attempts **1 automated self-correction pass** to strip or ground the claim, and—if still failing—displays an explicit error notice (*"Verification failed: unable to ground all claims in provided sources. Showing verified citations only."*) alongside the raw source links so the PM is never misled silently.

## Out of scope

- **External Customer Communications (`send`):** Drafting or sending customer-facing emails, Slack replies, Intercom messages, or incident post-mortems.
- **Autonomous Roadmap Prioritization (`write`):** Assigning final quarterly roadmap rankings, locking delivery dates, or committing engineering capacity without human PM sign-off.
- **Legal, Contractual & Compliance Advice:** Interpreting enterprise MSAs, custom SLAs, regulatory obligations, or financial/ARR concessions.
- **Direct Code or Infrastructure Remediation:** Modifying data pipelines, schema rules, or production configurations inside RocketShip's platform.