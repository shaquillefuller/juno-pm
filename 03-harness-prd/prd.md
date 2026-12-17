# AI PRD · Juno

## Problem & user

Product managers at RocketShip spend hours by hand reading scattered Slack threads, Jira issues, Zendesk tickets, Gong call notes, and the Notion roadmap to decide what to act on next. The loudest or most recent signal wins by default, and conflicting evidence is often missed. The user is the product manager who owns a team's roadmap. Juno does the cross-source reading, and the PM decides.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Read-only access to the last 14 days of #product-feedback and #escalations (Slack), Jira bugs and feature requests, Zendesk tickets, Gong call notes, and the Notion roadmap. HR, finance, and private DMs are excluded at the connector layer. Sources are pulled fresh at each request. An unreachable source halts the run and hands back to the PM. |
| 02 Tools | Five read tools (search_slack, get_jira_issues, get_tickets, get_call_notes, read_roadmap), one draft tool (draft_synthesis_report), one write tool (post_report_to_notion). No send tool exists. |
| 03 Loop | At most 5 tool turns per request. Stops and hands back to the PM when a source is unreachable, a theme has only one independent source, or sources conflict. Proposed targets: median under 30 seconds and p95 under 90 seconds end to end; cost under $0.25 per report, with a hard cap of $0.40 per request. |
| 04 Memory | Per team: the theme list and PM decisions on past themes persist for 90 days, rolling from the last time the theme or decision was written. Raw signals live only for the session. A PM override always beats the model's output. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | Every finding must cite a source ID that exists in this request's input, and every quote must match the source word for word. Any finding that fails moves to a "For PM review" section with the reason. Nothing is silently dropped. |

## 01 Context · Data Requirements

- **Required sources:**
  - Slack: #product-feedback and #escalations, messages from the last 14 days, via search_slack. Threads are read in full, not just the top message.
  - Jira: bugs and feature requests updated in the last 14 days, via get_jira_issues. Each issue's comments are included.
  - Zendesk: tickets created or updated in the last 14 days, via get_tickets. Each ticket keeps its ID, tags, and customer tier.
  - Gong: call notes from the last 14 days, via get_call_notes. Each note keeps its call ID and date.
  - Notion: the current roadmap page, via read_roadmap. Only the roadmap is read, not other Notion pages.
- **Deliberate exclusions:** HR, finance, and private DMs are excluded at the connector layer, not just at prompt level. The P
