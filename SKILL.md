---
name: Message Agent Identity Verification Planner
description: "Plans identity checks before a message-first agent acts on sensitive requests: code words, callbacks, and refusal scripts."
author: Aryanmouli Cherupalli
---

# Message Agent Identity Verification Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Plans identity checks before a message-first agent acts on sensitive requests: code words, callbacks, and refusal scripts.

## How to trigger this skill

**Command style**

- `/message-agent-identity-verification-planner`
- `/message-agent-identity-verification-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Message Agent Identity Verification Planner for this"
- "Plans identity checks before a message-first agent acts on sensitive requests: code words, callbacks, and refusal scripts."
- "Run /message-agent-identity-verification-planner on my details"

**Help style** - hear what this skill does without running it:

- `/message-agent-identity-verification-planner help`
- "What does /message-agent-identity-verification-planner do?"
- "Explain the Message Agent Identity Verification Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sensitive actions the agent can take
2. who may request them
3. channels requests arrive on

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Tier actions by sensitivity.
2. Assign a check per tier: code word, callback, app confirm.
3. Write refusal script for failed checks.
4. Plan code-word rotation and lockout after failures.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MESSAGE AGENT IDENTITY VERIFICATION PLANNER RESULT
Sensitivity tiers: <...>
Check per tier: <...>
Refusal script: <...>
Rotation and lockout: <...>
```

## Honesty rules

- Never store code words in plain chat history; tell the user to keep them offline.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent can share documents and approve payments under $100. Only I may request. WhatsApp channel.

Output:

```
MESSAGE AGENT IDENTITY VERIFICATION PLANNER RESULT
Sensitivity tiers: Tier 1 read-only: none. Tier 2 share documents: code word. Tier 3 payments: app confirm plus callback
Check per tier: Payments need in-app confirm, never code word alone
Refusal script: Script: I cannot do that from this chat. Please confirm in the app
Rotation and lockout: Rotate code word monthly; 3 failed checks lock sensitive actions for 24 hours
```
