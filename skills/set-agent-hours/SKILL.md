---
name: set-agent-hours
description: Set when a GoHighLevel AI agent may answer or follow up, such as working hours, days off, the message outside hours, pauses after a person writes, and the time zone. Use when someone says the bot should answer only at night, on weekdays or after hours, asks for bot working hours or a schedule, or wants follow-ups sent only in the daytime.
---

# Set hours and follow-up times

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing agent hours is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

Find the agent as in [the three kinds of agents](../../references/agents.md) and take the time zone from `get_location_summary`.

- **Conversation AI:** `ghl_conversation_ai_get_getagentworkinghours_bb9a2c6d`. No settings yet: the agent may answer at any time. Pauses are in the agent itself: `sleepEnabled`, `sleepOnManualMessage`, `sleepTime`.
- **Voice AI:** `agentWorkingHours` and `timezone` in the agent. An empty list means day and night.
- **Follow-ups:** the actions with `type: "advancedFollowup"` from `ghl_conversation_ai_get_listactionsforanagent_a0e4a3be`.

Clear up what the person means: "after hours" is the opposite of the opening times, so work out the slots and show them. A time that crosses midnight becomes two slots, one on each day.

## Show

A week table with now and after for each day. Below it: channels, whose time zone counts (the customer's or the business), what customers get outside the hours, and what stays as it was.

Say plainly what happens outside the hours, and show these settings too. For a chat agent:

- On the channels in the schedule it starts no new talk. Only the message for closed hours goes out, if it is on.
- With `continueConversations` on, it goes on with a talk that began during the hours, until the customer is quiet for the set time.
- On a channel that is not in the schedule it answers as always.

## Change

After the yes, following [before any change](../../references/approval.md) and [changing an agent](../../references/changing-agents.md):

- **Conversation AI, first time:** `ghl_conversation_ai_post_createagentworkinghours_70fb1bf9`. Every part is required, so show all of them in the preview. `continueConversations`, `offHoursAutoReply` and `followUp` get `enabled: false` unless the person asked for them and approved the text. If the tool refuses an empty `message` or a missing time, show the text or the time you would put there and ask again; it is stored but not used while `enabled` is false.
- **Conversation AI, settings exist:** `ghl_conversation_ai_put_updateagentworkinghours_4832986c`. It replaces everything. Send the complete object you read, all seven days, `continueConversations`, `offHoursAutoReply` with its notification settings, and `followUp`, with only the approved parts changed. Anything left out is lost.
- **Voice AI:** `ghl_voice_ai_patch_patchagent_2dff8d91` with the complete `agentWorkingHours` list and `timezone`.
- **Follow-ups:** `ghl_conversation_ai_patch_updatefollowupsettings_ac9fcbd5` with `actionIds` and `followupSettings`: `followUpHours: true`, `workingHours`, `timezoneToUse`. Send `dynamicChannelSwitching` as it was; if it is left out, it may switch on and write in another channel.
- **Pause after a person writes:** `sleepEnabled`, `sleepOnManualMessage`, `sleepTime` and `sleepTimeUnit` with `ghl_conversation_ai_put_updateagent_c4a4a5c6`, together with the three fields that [changing an agent](../../references/changing-agents.md) names.

Read the hours back and show the week as it is now. Hours do not switch an agent on or off; say so if its mode is off.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: prepare the week table to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
