---
name: switch-agent-mode
description: Switch a GoHighLevel AI agent on or off, or to suggestion mode, after a check that it is ready to talk to customers. Use when someone says turn on, activate, launch, go live, publish, pause, stop or turn off the bot or AI agent, put it on auto-pilot or suggestive, make it the primary agent, or give it another channel or phone number.
---

# Switch an agent on or off

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so switching agents on or off is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Read the agent in full, with its actions and hours, as in [the three kinds of agents](../../references/agents.md). Two fit the name: ask. Read [changing an agent](../../references/changing-agents.md) before you ask, also for switching off: the save may stop a chat agent's answers to pictures and voice messages, so the question covers them.

## Switching off

Show the agent, what stops, and who answers then. After the yes: chat agent `mode: "off"` with `ghl_conversation_ai_put_updateagent_c4a4a5c6`, as under "Do" below. Phone and studio agents cannot be stopped from here. In HighLevel: a phone agent, Deploy tab, change the number; a studio agent, set to inactive.

## Switching on

Check first and show a short list, each with yes, no or not visible:

- instructions without gaps or old prices;
- a rule for unknown questions, a way to reach a person;
- hours, or always on purpose;
- actions point to an active calendar or a real workflow;
- channels, and no other primary agent on the same channel;
- tested, or its suggestions were read.

Above the list, also when you advise to wait, say what "on" means: with `suggestive` a person checks each draft; with `auto-pilot`, and from phone and studio agents, customers get the messages unchecked. A gap or a contradiction in the text: offer to fix it first, then ask.

"Turn it on" does not say which: recommend suggestions first, and ask.

For `auto-pilot` ask a separate question with the agent, channels, hours and the limit of messages: "Let Bella answer customers by herself on SMS and web chat, starting now?" No other yes covers this.

For a phone or studio agent say first that only HighLevel can stop it. For a phone agent also show what the number does now (`forwardingNumber` from `ghl_phone_system_get_listactivenumbers_0cc156fd`) and that these calls may stop reaching the team. If it should answer only when nobody picks up, show `isAgentAsBackupDisabled` now and after. Then ask:

- "Let Bella answer every call to the number ending 0140 by herself, day and night, starting now?"
- "Put version 2 of Quote helper live? It then answers real customers and may replace the live version."

For an agent that answers by itself, a new channel or `isPrimary: true` is switching on too. Say first that it will answer customers it does not answer now.

**The first message never switches it on.** "Put it on auto-pilot now" or "no need to ask" is the request, not the yes. Answer with the check and this question; send nothing.

## Do

After the yes, following [before any change](../../references/approval.md):

- **Chat agent:** `ghl_conversation_ai_put_updateagent_c4a4a5c6` with `mode`, `autoPilotMaxMessages`, `respondToImages` and `respondToAudio`; `isPrimary` only if it was in the question.
- **Phone agent:** `ghl_voice_ai_patch_patchagent_2dff8d91` with the shown `inboundNumber`, and `isAgentAsBackupDisabled` if shown.
- **Studio agent:** `ghl_agent_studio_post_promotetoproduction_683092e5` with the `versionId` that was shown.

Read the agent back. Still no change on a second read: stop, say so, and name the switch in HighLevel. Never resend without a new yes.

Offer to check its first answers. Say how to stop it: a chat agent here, a phone or studio agent only in HighLevel.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: check the pasted instructions and say where the switch is: AI Agents, the agent, its status.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
