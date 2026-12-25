---
name: write-agent-instructions
description: Write, improve or change the instructions (prompt) of an AI chat bot, SMS bot, phone agent or AI receptionist for a business. Use when someone asks to write a prompt or instructions for a bot, make a bot friendlier or stricter, teach it a new rule of behavior, or fix what it says, also when they only paste the old prompt or facts about the business, in any language.
---

# Write instructions for an agent

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and saving agent instructions is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Prepare

- **New text:** collect the business, the main goal, services and prices, hours, limits, and who takes over. Ask at most three short questions, and only for what blocks the text. Else write it now and leave gaps in square brackets.
- **Existing agent:** find it and read it in full, as in [the three kinds of agents](../../references/agents.md). For a chat agent look at `fullPrompt` first: if it is not empty, that is the text in use, and the change belongs there.

## Write

Follow [writing instructions](../../references/writing-instructions.md). Write in the language the agent will use with customers; explain in the person's language.

Changing an existing text: change only what was asked and what contradicts it. Look for the same fact in every part, also in the welcome message, so the old price or rule is not left somewhere.

## Show

- **New text:** the blocks with their headings, ready to copy. Then the open gaps as questions. Then two or three sample questions with the answers this text would give, marked as written by Claude.
- **Change:** each changed line, now and after. Say whether the agent talks to customers at this moment. If it does, say that the new text works at once, from its next answer; for a studio agent only after the version is put live, with its own yes. Read [changing an agent](../../references/changing-agents.md) before you ask: if a chat agent's `respondToImages` and `respondToAudio` are not in what you read, the preview also says that saving may switch off answers to pictures and voice messages, and asks how to set both.

Use [the window](../../references/window.md) if this app can; texts edited there come back in the chat and are used word for word.

## Save

Only for an existing agent and after a yes. Follow the same page and [before any change](../../references/approval.md): `ghl_conversation_ai_put_updateagent_c4a4a5c6`, `ghl_voice_ai_patch_patchagent_2dff8d91` or, for a studio version, `ghl_agent_studio_patch_updateagent_77b296ee`. Leave the mode alone. Read the agent back and say what is there now.

A text with an open gap may be saved only in an agent that is off, and only if the person wants that.

There is no agent yet: offer to create one that is switched off. Field names: [tools](../../references/tools.md). Not signed in: give the finished text to paste in HighLevel. Do not say that anything was saved.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
