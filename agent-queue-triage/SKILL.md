---
name: Agent Queue Triage
description: "Triages a queue of agent tasks by urgency, effort, and risk, and orders the queue with a reason per task."
author: Aryanmouli Cherupalli
---

# Agent Queue Triage

Author: Aryanmouli Cherupalli

Theme: Agent Workflows and Multi-Agent Systems

Triages a queue of agent tasks by urgency, effort, and risk, and orders the queue with a reason per task.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/agent-queue-triage`
- `/agent-queue-triage` followed by the details the skill needs

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Queue Triage for this"
- "I need help with: triages a queue of agent tasks by urgency, effort, and risk, and orders the queue with a reason per task."
- "Run /agent-queue-triage on my details"

**Help style** - say any of these to hear what this skill does, without running it:

- `/agent-queue-triage help`
- "What does /agent-queue-triage do?"
- "Explain the Agent Queue Triage skill"

When the help style is used, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Required inputs:** the facts, figures, text, or situation this skill works on, stated in the user's own words. For Agent Queue Triage, that means the specific details named in the trial example below, plus the goal for the output.
2. **Optional:** tone, length, audience, deadline, or format preferences the user mentions.

## Workflow

Follow these steps in order.

1. Confirm the required inputs are present; if anything essential is missing, ask once for it and wait.
2. Restate the brief in one line so the user can spot a misunderstanding before work starts.
3. Work only from facts the user supplied; mark any assumption clearly as an assumption.
4. Apply the core method for this skill: break the job into its parts, handle each part against the user's facts, and note any part that cannot be completed from the supplied information.
5. Produce the deliverable using the exact output format below, complete and in order.
6. Run a final check: no invented facts, numbers, names, or results; every number traces to the user's inputs or to arithmetic shown in the output.
7. Close by offering one sensible next step connected to the result.

## Output format

Produce the output in exactly this structure:

```
AGENT QUEUE TRIAGE RESULT
Brief: <one line restatement>
Deliverable:
<the main deliverable for this skill, structured clearly with headings or a table as the topic needs>
Check: <what was verified, and any assumption flagged>
Next step: <one optional next step>
```

## Honesty rules

- Never invent facts, prices, metrics, names, dates, or results the user did not give.
- If a number appears, it must come from the user's inputs or from arithmetic shown in the output.
- If the topic touches health, money, law, or safety, add a plain disclaimer that this is general information, not professional advice.
- Never ask for or store passwords, API keys, tokens, or other secrets; if the user offers one, tell them not to share it.
- If the required input is missing and cannot be inferred safely, ask for it instead of guessing.
- Say plainly when something is a template or draft that the user should review before using it.
- Never promise views, revenue, rankings, citations, or outcomes; state what the deliverable can and cannot do.

## Trial run

- Trial input: Input: 6 queued tasks; Expected: ordered queue with reason per row.
- Trial result recorded in the pack trial log for 2026-12-13.

