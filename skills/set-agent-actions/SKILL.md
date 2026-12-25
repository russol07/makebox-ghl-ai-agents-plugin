---
name: set-agent-actions
description: Give a GoHighLevel AI agent an action, such as booking appointments, handing over to a person, transferring a call, starting a workflow, sending a text or automatic follow-ups, or change one it has. Use when someone says let the bot book, make it pass the chat to me, connect the bot to a calendar or workflow, or asks what the bot is allowed to do.
---

# Set agent actions

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing agent actions is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. The agent, as in [the three kinds of agents](../../references/agents.md).
2. Its actions: `ghl_conversation_ai_get_listactionsforanagent_a0e4a3be` for a chat agent; for a phone agent they are in `ghl_voice_ai_get_getagent_a5a0b999`. An action of this kind already exists: change it, do not add a second one.
3. What the action points to: `ghl_calendars_get_getcalendars_8039c35a` for a calendar, `list_workflows` for a workflow. Match by name. Two fit, or none: ask. A calendar with `isActive: false` cannot take bookings; say so.

## Check that the text agrees

An action works together with the instructions. If they say "never book, only take a phone number", booking contradicts them. Show the line and offer the change in the same preview.

## Show

- The agent, and whether it talks to customers now.
- The action in one sentence: when it starts, what it does, with which calendar, person or workflow, and what the customer reads or hears.
- What it means in real life, from [agent actions](../../references/agent-actions.md): real visits, a ringing phone, a workflow that may write to customers.

Then one question. "Just do it" or "no need to ask" from before this preview is not the yes.

## Change

After the yes, following [before any change](../../references/approval.md), with the fields from [agent actions](../../references/agent-actions.md):

- Chat agent, new: `ghl_conversation_ai_post_attachactiontoagent_8c86642e`. Existing: `ghl_conversation_ai_put_updateaction_1ceabc16` with the complete `details`.
- Phone agent, new: `ghl_voice_ai_post_createagentaction_6b7fd87f` with `agentId` and `locationId`. To change an existing one, give the steps for HighLevel.

Read the actions again and report what is there. To stop a handover, a stop rule or follow-ups without deleting them, set `enabled: false`. A booking or workflow action has no such switch: say so before the yes, and that it can only be removed.

Removing an action cannot be undone. Offer to switch it off or change it; if they still want it removed, go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: describe the action with its condition and texts, ready to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
