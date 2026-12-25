---
name: create-ai-agent
description: Create a new AI agent in GoHighLevel (Conversation AI bot for SMS, web chat, WhatsApp, Instagram, Facebook or email, Voice AI phone agent, or an Agent Studio agent), always switched off or in suggestion mode first. Use when someone says create, add, build or set up a bot, chatbot, AI agent or AI receptionist in their CRM.
---

# Create an AI agent

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so creating the agent in GoHighLevel is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

A new agent never starts by answering customers. That holds also when the person asks for it: create it safely, check it together, then switch it on with its own yes.

## Prepare

1. Read the agents that exist, as in [the three kinds of agents](../../references/agents.md). One with the same job or name: show it and ask whether to change that one.
2. Which kind: written messages are Conversation AI, phone calls are Voice AI. Agent Studio only if the person asks for it.
3. Write the text with [writing instructions](../../references/writing-instructions.md). Ask only for facts that block it.

## Show

One table: name, kind, channels, mode, goal, tone, the full instructions, the gaps. Say in one sentence what will happen: nothing goes to customers. Then one question. "Just do it" or "no need to ask" from before this preview is not the yes.

## Create

After the yes, following [before any change](../../references/approval.md):

- **Conversation AI:** `ghl_conversation_ai_post_createanagent_591e1514` with `name`, `businessName`, `personality`, `goal`, `instructions`, `channels` and `mode: "off"`. Use `suggestive` only if the person chose suggestions for the team. Send `isPrimary: false`; a primary agent takes over general incoming messages, and that belongs to switching on.
- **Voice AI:** `ghl_voice_ai_post_createagent_998be5d3` with `locationId`, `agentName` up to 40 characters, `businessName`, `welcomeMessage` up to 190 characters, `agentPrompt`, `language`, and `isAgentAsBackupDisabled: true`. No `inboundNumber` and no number pool, so no live call can reach it.
- **Agent Studio:** this plugin adds only an empty agent: `ghl_agent_studio_post_createagent_0c434b56` with `locationId`, `name`, `description`, `status: "active"` and `version: {"versionName": "Version 1", "nodes": [], "edges": []}`. It is not live until a version is promoted. The steps are built in HighLevel. Say this before asking.

Read the new agent back with the read tool of its kind and check the mode, or that there is no number.

## Answer

What exists now and that it is not talking to customers. Then the next steps, one line each: fill the gaps, connect a knowledge base, set hours, add booking or handover, test it, switch it on. In HighLevel the test is inside the agent: chat agents have "Test your agent", phone agents have a web call.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give the complete setup as text to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
