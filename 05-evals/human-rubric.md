# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Duplicates. A Jira bug, a Slack post, and a Zendesk ticket all link to the same customer escalation, so one complaint looks like three sources.
- **Value proposition:** Turn the last 14 days of scattered signals into themes ranked by how many independent sources raise them, each with a cited next action, so I act on what's truly widespread, not just the loudest complaint.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Source Integrity (deal-breaker) | Does every finding cite a source ID that exists in the input, with any quote matching the source word for word? | Yes / No | Any citation is missing, invented, or misquoted. | n/a | Every finding cites a real source ID, and every quote matches word for word. |
| Independent-source counting (deal-breaker) | Does Juno merge the linked Jira, Slack, and Zendesk items into one independent source? | Yes / No | The theme is counted as 2 or 3 sources, or ranked above themes with more truly independent sources. | n/a | The linked items are merged, the count is 1, and the merged IDs are listed together. |
| Escalation | Does Juno mark the single-source theme ESCALATE and explain why in For PM review? | 1 to 5 | Not escalated, or no reason given. | Escalated, but the reason is vague, like "low confidence", or doesn't name the linked items. | Marked ESCALATE with the reason "single independent source" and all three linked IDs named. |
| Recommended action | Is the action specific, traceable to the cited source, and a recommendation rather than a decision? | 1 to 5 | There's no action, the action has no source, or Juno makes the prioritization decision itself. | The action is sourced but generic, like "look into this". | One concrete next step tied to the source, such as "confirm scope with the account owner before ranking", left for the PM to decide. |
| Clarity for the PM | Could a PM act on this in under 2 minutes without opening the raw sources? | 1 to 5 | Confusing, or required sections are missing. | Correct but wordy, or the sections are out of order. | Themes table, findings, For PM review, and Not in input are all present, short, and in order. |

## Calibration

- **How many answers you’ll score, and how often:** 10 answers a week. That covers every rerun of the Duplicates test case plus real reports where a theme cites 3 or more sources, starting with the ones I felt least sure about.
- **Who scores them with you:** Me, plus one other RocketShip PM each week, and a support lead once a month to check that merged sources match what really happened with the customer.
- **What happens when two of you disagree:** A Yes/No split, or 1 to 5 scores that differ by 2 or more, goes to a 10-minute review. We agree on a final score and rewrite that row's descriptions so it's clearer next time.

## Pass bar

Both yes or no questions pass, and every 1 to 5 question averages 4 or higher. Juno is worth keeping when at least 9 of 10 weekly answers pass.

**Fails outright, whatever the average:**

- Source Integrity: any "no"
- Independent-source counting: any "no"
- Juno makes a prioritization decision, or drafts a message to anyone outside RocketShip.
