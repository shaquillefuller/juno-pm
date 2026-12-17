# AI PRD · Juno

## Problem & user

Product managers at RocketShip lose hours each week reading scattered Slack threads, Jira issues, Zendesk tickets, Gong call notes, and the Notion roadmap to decide what to act on next. Under Signal Collapse, the loudest or most recent signal wins by default, the same complaint gets counted several times, and conflicting evidence is missed. The user is the product manager who owns a team's roadmap. Juno's Signal Synthesis pillar does the cross-source reading: it groups signals into themes, ranks them by independent sources, recommends one cited next action per theme, and flags weak or conflicting findings. The PM makes every prioritization decision.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Read-only, last 14 days: Slack #product-feedback and #escalations, Jira bugs and feature requests, Zendesk tickets, Gong call notes, plus the current Notion roadmap page. HR, finance, and private DMs are excluded at the connector layer. Pulled fresh on every request. An unreachable source produces a partial report labeled INCOMPLETE, never a silent gap. |
| 02 Tools | Read: search_slack, get_jira_issues, get_tickets, get_call_notes, read_roadmap. Draft: draft_synthesis_report. Write: post_report_to_notion. No send tool exists, and no tool edits roadmap priority. |
| 03 Loop | At most 5 tool turns per request, and at most 2 retries per source. Stops and hands back to the PM on an unreachable source, a single-source theme, conflicting sources, or the turn limit. Median under 30 s, p95 under 90 s, under $0.25 per report with a $0.40 hard cap. |
| 04 Memory | Team scope: the theme list and PM decisions on past themes, kept 90 days rolling. Session scope: raw signals, discarded at session end. A PM override is final and outranks the model. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | Every finding cites a source ID present in this request's input, quotes match the source word for word, and theme counts use deduplicated independent sources. Failures move to "For PM review" with a reason, and nothing is silently dropped. |

## 01 Context · Data Requirements

- **Required sources:**
  - Slack: #product-feedback and #escalations, last 14 days, via search_slack. Full threads, not just top-level messages. Source ID = message permalink.
  - Jira: bugs and feature requests updated in the last 14 days, via get_jira_issues, including comments and issue links. Source ID = issue key.
  - Zendesk: tickets created or updated in the last 14 days, via get_tickets, with ID, tags, customer account, and tier. Source ID = ticket ID.
  - Gong: sales call notes from the last 14 days, via get_call_notes, with call ID, date, and account. Source ID = call ID.
  - Notion: the current roadmap page only, via read_roadmap. It is used to say whether a theme is already planned, never as a signal that counts toward a theme.
- **Deliberate exclusions:** HR, finance, private DMs, and every other Slack channel and Notion page are excluded at the connector layer, not just in the prompt. They hold sensitive or off-topic data that would add noise and privacy risk without improving product themes. Signals older than 14 days are excluded so that stale issues don't outrank current ones.
- **How fresh it must be:** Every source is pulled live at the start of each request, with no cache. A change in any source shows up in the next report the PM runs.
- **When a source is unreachable:** Juno retries twice and then stops calling that source. It still drafts a report from the reachable sources, but the report's first line reads "INCOMPLETE: [source] unreachable", the source is listed under "Not in input", and every ranking is labeled provisional. post_report_to_notion stays locked until the PM confirms they accept the incomplete report. If Slack and Jira are both unreachable, Juno writes no report and hands back to the PM.

## 02 Tools · System Capabilities

- **The verb list:**
  - search_slack(channel, since) — READ
  - get_jira_issues(type, since) — READ
  - get_tickets(since) — READ
  - get_call_notes(since) — READ
  - read_roadmap() — READ
  - draft_synthesis_report(themes, findings, review_items, not_in_input) — DRAFT
  - post_report_to_notion(report_id) — WRITE (requires PM confirmation)
  - Every tool returns, in this order: status, source ID, result, error message.
- **Deliberate omissions:**
  - No reply_to_customer() or post_to_slack(). Anything a customer or a wide channel reads is SEND, and an unverified claim there can't be taken back.
  - No update_jira_priority() or edit_roadmap(). Prioritization belongs to the PM, so Juno recommends and never reorders work.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 5 tool turns per request, and at most 2 retries per source. On turn 5, Juno returns its best draft labeled "turn limit reached", never a silent truncation.
- **Escalation trigger:** Juno stops and hands back to the PM when (a) a source fails after 2 retries, (b) a theme rests on only one independent source, (c) two sources conflict on the same theme, (d) a finding fails verification, or (e) the turn limit is reached. Cases (b) through (d) are marked ESCALATE in "For PM review" with the reason. Juno never breaks a tie between conflicting sources itself.
- **Latency and cost target:** Median under 30 seconds and p95 under 90 seconds from request to draft. Under $0.25 per report, with a hard stop at $0.40 per request. At roughly 20 reports per PM per week, that is about $5 per PM per week.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Team: the theme list (name, source IDs, first-seen and last-seen dates) and the PM's decision on each theme (accepted, deferred, rejected, plus a note).
  - Session: raw signal text and tool results, discarded when the session ends.
  - User: nothing persists per user.
- **How long it keeps it:** Theme list and PM decisions are kept 90 days, rolling from the last time the theme or decision was written. Raw signals are kept only for the session.
- **Write rules:** A PM's decision or correction is written as the final state and outranks the model. The model's original output is kept beside it for audit, marked superseded. Juno never overwrites a PM decision. It may only note that new evidence exists for a theme the PM already decided.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification:** Read is auto because its blast radius is wasted tokens, limited to approved channels and objects. Draft is auto because a report sitting unpublished harms no one. Write needs confirmation because a report posted to Notion becomes what the team treats as fact and can shape roadmap decisions. The PM must review ESCALATE items before it goes out, and Juno can revert a post but can't undo decisions already made from it. Send is blocked because messages to customers, partners, or wide channels are external, irreversible, and could carry an unverified claim. That is never auto, however good the evals look.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Before draft_synthesis_report returns, every finding must (1) cite at least one source ID returned by a tool in this request, (2) quote no more than 15 words, matching the source word for word, and (3) count only independent sources. Items that share a customer account and a linked escalation, or that link to each other (Jira link, ticket reference, Slack permalink), are merged and count as one source. A theme is ranked by its count of independent sources. The bar is 100% of shipped findings passing all three checks.
- **Failure behavior:** A finding that fails is replaced with "No source in input" and moved to "For PM review" with the failed check named. A theme with only one independent source after merging is marked ESCALATE as single-source. Juno never invents a better-sounding citation to pass the check, never silently drops a finding, and never turns a failed finding into a prioritization recommendation.

## Out of scope

- Any SEND action: messages or emails to customers, partners, press, investors, vendors, or any Slack channel. Blocked.
- Changing priority in Jira, editing the Notion roadmap, or making the final prioritization decision. No such tool exists, and the PM owns these.
- Reading sources outside the list in 01 Context, including HR, finance, private DMs, other channels, and data older than 14 days.
- Confidence percentages or predicted metrics (churn, revenue) not stated in a source.
- Posting to Notion without PM confirmation.
