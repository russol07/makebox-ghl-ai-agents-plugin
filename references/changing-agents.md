# Changing an agent

Follow [before any change](approval.md). Show the agent's name and kind, each field now and after, and say whether it talks to customers at this moment. A changed text in a working agent is used in the next answer. "No need to ask me" said before this preview is not the yes; the preview still comes first.

- **Conversation AI:** `ghl_conversation_ai_put_updateagent_c4a4a5c6` with `agentId` and in `body` only what changes, plus `autoPilotMaxMessages` as you read it, because the tool has its own default. Its default for `respondToImages` and `respondToAudio` is off. Send both as you read them. If the read does not show them, say before the yes that this save may switch off answers to pictures and voice messages, and ask how both should be set. Then send both as the person answered, and say that this cannot be checked from here. Do not send any other field. It is not certain that they stay, so after the change compare every field with what you read before. If one is different, say so at once and offer to put it back. Never add `mode` to a change of text. Send `channels` and `knowledgeBaseIds` as the complete list. If `fullPrompt` is in use, change the text there, and say so.
- **Voice AI:** `ghl_voice_ai_patch_patchagent_2dff8d91` with only the changed fields. `agentWorkingHours` is sent as the complete list.
- **Agent Studio:** `ghl_agent_studio_patch_updateagent_77b296ee` with the `versionId` of the draft or staging version. `nodes` and `edges` replace what is there: send all of them exactly as you read them, with only the approved text changed. If you cannot read them in full, do not send them; give the new text to paste in HighLevel. The change is live only after the version is promoted, which has its own yes.

**This is switching on, too.** On an agent with the mode `auto-pilot`, a new channel or `isPrimary: true` makes it write to customers it did not write to before. A phone number on a phone agent and promoting a studio version do the same. Follow [switch an agent on](../skills/switch-agent-mode/SKILL.md) with its own question.

Days are counted differently: Voice AI hours use 1 for Monday to 7 for Sunday, follow-up settings use 0 for Sunday, Conversation AI working hours use the names `mon` to `sun`.

After the change read the agent again and compare with what was approved. Keep the old text in the chat, so the person can go back.

Deleting an agent also removes its history and cannot be undone. For a chat agent offer to switch it off instead; a phone or studio agent is switched off in HighLevel. If they still want it deleted, go on with [more GoHighLevel tools](../skills/more-gohighlevel-tools/SKILL.md).
