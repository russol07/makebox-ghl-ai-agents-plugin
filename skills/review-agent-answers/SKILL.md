---
name: review-agent-answers
description: Check how a GoHighLevel AI agent really answers customers, find wrong, invented or unhelpful answers and their cause, or test an agent with sample questions before launch. Use when someone asks is the bot answering right, why did the bot say that, to review, test or audit bot conversations, also when they only paste a bot chat.
---

# Review agent answers

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the agent's real conversations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Real answers

1. The agent in full, as in [the three kinds of agents](../../references/agents.md): its text is the measure.
2. The conversations. One customer named: `ghl_conversations_get_searchconversations_4b1b2a69` with `query`. Else the latest ones with `lastMessageAction: "automated"`, `lastMessageDirection: "outbound"`, `sortBy: "last_message_date"`, `sort: "desc"`, `limit: 20`. Automated also covers workflows and campaigns. Then the latest with `lastMessageDirection: "inbound"` and no `lastMessageAction`: there the agent may not have answered.
3. Each thread: `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 30`.
4. For up to ten answers that look doubtful: `ghl_conversation_ai_get_getthegenerationdetails_41689483` with `messageId` and `source: "conversation"`. `input` is the question, `responseMessage` the answer, `faqs` and `website` the sources it used, `actionLogs` what it did, `agentId` which agent it was. If one is refused, the message may come from a person or a workflow; leave it out.

A phone agent: `ghl_voice_ai_get_listcalllogs_aab7ed94` with `agentId`, `callType: "LIVE"`, `page: 1`, `pageSize: 20`, and read `transcript` and `summary`. A missing transcript: say so, invent nothing.

## Judge each answer

- **Wrong:** contradicts the instructions or the source.
- **Invented:** a price, time or promise that is in no source, when you can see all sources. `faqs` and `website` never show files or rich text. So if the agent has a knowledge base, say "I found no source for it", not "invented", and name where to look.
- **Missed:** did not answer, or did not pass to a person when asked.
- **Fine.**

Quote the question and the answer in a few words, and the line that proves it. Find the cause: a missing fact, two facts that contradict, an old text, or a missing rule. If the cause is not visible, say so.

## Answer

How many answers you read from how many conversations, and how many were wrong, invented or missed. Then the problems, the worst first: customer's first name, date, question, answer, cause, the exact line to add or change. A customer who got a wrong answer is worth a message; offer the text, do not send it.

Fixes go through writing instructions with their own yes. A few conversations do not prove that the agent is good; say how many you saw.

## Test before launch

Take ten questions customers would ask, from the six kinds in [writing instructions](../../references/writing-instructions.md). Answer them strictly from the agent's text and mark this clearly: written by Claude, not by the agent. The real test is in HighLevel, inside the agent.

A published studio agent can be asked for real with `ghl_agent_studio_post_executeagent_3fc95c55`. It runs its real steps, so show the question and what the steps may do, and wait for a yes as in [before any change](../../references/approval.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: review the pasted chat against the pasted instructions or facts.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
