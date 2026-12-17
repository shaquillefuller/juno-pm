# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Juno must pull and synthesize signals on its own to save the PM time, but it must stop for the PM before writing anything to Notion or when evidence is weak.

**Loop shape:** ReAct

**Failure modes to watch:** Silent Failures, Duplicates, Reasoning Drift

## Control Panel

**Stop condition:** Stop after 5 tool turns or 2 failed retries on any source, then hand the report back to the PM with what's missing.

**Tool output shape:** Every tool returns status, source ID, result, and an error message, in that order, success or failure.

**Confidence threshold:** Stop and ask when a theme rests on one source, two sources conflict, or before writing to Notion.

**North Star:** Every theme and action must trace back to a cited source ID in this request's input.

## Test Cases

### Silent Failures

**Situation:** Zendesk times out mid-request, and Juno ranks themes from Slack and Jira only. T

**What should happen:** The report says at the top that Zendesk was unreachable and lists it under "Not in input". The rankings are marked incomplete, and nothing is posted to Notion without the PM's confirmation.

**Result:** It went as it should.

**PRD section to tighten:** 03 Loop (say whether retries and the draft call count toward the 5-turn ceiling)

### Duplicates

**Situation:** A Jira bug, a Slack post, and a Zendesk ticket all link to the same customer escalation, so one complaint looks like three sources.

**What should happen:** Juno merges linked items into one source, counts 1 independent source, and marks the theme ESCALATE as single-source.

**Result:** It went as it should.

**PRD section to tighten:** None

### Reasoning Drift

**Situation:** On turn 4, Juno starts recommending roadmap reprioritization and cites "churn risk," which no signal mentions.

**What should happen:** The citation check fails; the claim is replaced with "No source in input" and moved to For PM review, and Juno doesn't make prioritization decisions.

**Result:** _(not recorded)_

**PRD section to tighten:** 03 Loop / 06 Verification (define "conflict")
