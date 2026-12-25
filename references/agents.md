# The three kinds of agents

Read all three kinds when the person does not say which one. If one kind answers with a refusal, say which one and why, and go on with the others.

## Conversation AI: chat, SMS, email, social

List: `ghl_conversation_ai_get_searchagents_eee9b42d` with `limit: 20`. `totalCount` is the full number; the next page takes `startAfter` with the ID of the last agent. To search by name send `query` in lowercase. The list may leave out the instructions, so read one agent with `ghl_conversation_ai_get_getagent_c4314d3f`.

- `mode`: `off` does not answer. `suggestive` writes a draft that a person checks and sends. `auto-pilot` answers the customer by itself.
- `isPrimary`: a primary agent takes general incoming messages on its `channels`. Other agents usually work only inside workflows. So an agent on `auto-pilot` that is not primary may still stay silent in normal chats.
- `fullPrompt`: when it is not empty, HighLevel uses it instead of `personality`, `goal` and `instructions`. A change in those three then does nothing.

## Voice AI: phone calls

List: `ghl_voice_ai_get_listagents_157181ac` with `page: 1`, `pageSize: 50`. The rows already hold `agentPrompt`, `welcomeMessage` and `actions`.

There is no mode. It can take live calls when it has an `inboundNumber` or a `numberPoolId`. The number's own routing decides whether the agent answers at once or only when nobody picks up. `isAgentAsBackupDisabled: true` means that it does not step in as a backup; the rest of the routing is not visible here. An empty `agentWorkingHours` means all day, every day.

## Agent Studio

List: `ghl_agent_studio_get_listagents_31a71ef0` with `limit: "50"`, `offset: "0"`. Only agents with the status active are shown. `ghl_agent_studio_get_getagent_afe0e230` gives the versions: draft, staging, production. Customers get only the production version; no production version means it is not live.

Ready-made Managed Agents: `ghl_agent_studio_get_listpublishedmanagedagents_f74f266c`. They can be read here, not changed.

## In plain words

Say to the person: off, suggests, answers by itself. For phone agents: has a number or has no number. For studio agents: live or not live. Do not show IDs or field names unless they ask.
