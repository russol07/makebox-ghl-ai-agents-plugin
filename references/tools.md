# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_conversation_ai_get_searchagents_eee9b42d`**: list Conversation AI agents with mode and channels

- `startAfter`
- `limit` number
- `query`

**`ghl_conversation_ai_get_getagent_c4314d3f`**: read one Conversation AI agent in full, before and after a change

- `agentId*`

**`ghl_conversation_ai_get_listactionsforanagent_a0e4a3be`**: list the actions of a Conversation AI agent

- `agentId*`

**`ghl_conversation_ai_get_getagentworkinghours_bb9a2c6d`**: read the working hours of a Conversation AI agent

- `agentId*`

**`ghl_conversation_ai_get_getthegenerationdetails_41689483`**: see how one AI answer was made: the question, the sources and the actions; `source` is `conversation` or `workflow`

- `messageId*`
- `source*` conversation|workflow

**`ghl_voice_ai_get_listagents_157181ac`**: list Voice AI agents; `pageSize` at most 50

- `page` number
- `pageSize` number
- `query`

**`ghl_voice_ai_get_getagent_a5a0b999`**: read one Voice AI agent with its actions

- `agentId*`

**`ghl_voice_ai_get_listcalllogs_aab7ed94`**: read calls the Voice AI agent took; `pageSize` at most 50

- `agentId`
- `callType` LIVE|TRIAL
- `startDate` number
- `endDate` number
- `sortBy` duration|createdAt
- `sort` ascend|descend
- `page` number
- `pageSize` number

**`ghl_agent_studio_get_listagents_31a71ef0`**: list active Agent Studio agents; `limit` and `offset` are text

- `isPublished`
- `limit*`
- `offset*`

**`ghl_agent_studio_get_getagent_afe0e230`**: read one Agent Studio agent with its versions

- `agentId*`

**`ghl_agent_studio_get_listpublishedmanagedagents_f74f266c`**: list published Managed Agents

- `skip` integer
- `limit` integer

**`ghl_conversations_get_searchconversations_4b1b2a69`**: find conversations where an automatic answer was sent, or one contact

- `contactId`
- `query`
- `sort` asc|desc
- `limit` number
- `lastMessageAction` automated|manual
- `lastMessageDirection` inbound|outbound
- `sortBy` last_manual_message_date|last_message_date|score_profile

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read one thread with message IDs

- `conversationId*`
- `lastMessageId`
- `limit` number

**`ghl_calendars_get_getcalendars_8039c35a`**: find the calendar an agent may book in

- `showDrafted` boolean

**`list_workflows`**: find a workflow an agent may start

- No fields.

**`ghl_phone_system_get_listactivenumbers_0cc156fd`**: see the location's phone numbers and what they do now

- `pageSize` number
- `page` number

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_conversation_ai_post_createanagent_591e1514`**: create a Conversation AI agent

- In `body`: `name*`, `businessName`, `mode` off|suggestive|auto-pilot, `channels` [IG|FB|SMS|WebChat|WhatsApp|Live_Chat|Email], `isPrimary` boolean, `waitTime` number, `waitTimeUnit` minutes|seconds, `personality*`, `goal*`, `instructions*`, `autoPilotMaxMessages` number, `knowledgeBaseIds` [string]

**`ghl_conversation_ai_put_updateagent_c4a4a5c6`**: change one Conversation AI agent, also its mode; which fields to send: see changing an agent

- `agentId*`
- In `body`: `name`, `businessName`, `mode` off|suggestive|auto-pilot, `channels` [IG|FB|SMS|WebChat|WhatsApp|Live_Chat|Email], `isPrimary` boolean, `waitTime` number, `waitTimeUnit` minutes|seconds, `sleepEnabled` boolean, `sleepOnManualMessage` boolean, `sleepTime` number, `sleepTimeUnit` hours|minutes|seconds, `personality`, `goal`, `instructions`, `fullPrompt`, `autoPilotMaxMessages` number, `knowledgeBaseIds` [string]
- Send only what [changing an agent](changing-agents.md) lists.

**`ghl_conversation_ai_post_createagentworkinghours_70fb1bf9`**: set working hours for the first time

- `agentId*`
- In `body`: `enabled*` boolean, `channels*` [SMS|Email|WhatsApp|IG|FB|WebChat|Live_Chat|TIKTOK], `timezoneMode*` contact|business, `schedule*` {mon*:{enabled*:boolean, slots*:[{…}]}, tue*:{enabled*:boolean, slots*:[{…}]}, wed*:{enabled*:boolean, slots*:[{…}]}, thu*:{enabled*:boolean, slots*:[{…}]}, fri*:{enabled*:boolean, slots*:[{…}]}, sat*:{enabled*:boolean, slots*:[{…}]}, sun*:{enabled*:boolean, slots*:[{…}]}}, `continueConversations*` {enabled*:boolean, inactivityTimeout*:{value*:number, unit*:minutes|hours}}, `offHoursAutoReply*` {enabled*:boolean, message*, sendNotification:boolean, notificationConfig:{emailNotification*:{…}, contactTags*:[string]}}, `followUp*` {enabled*:boolean, message*}

**`ghl_conversation_ai_put_updateagentworkinghours_4832986c`**: replace all working hours settings

- `agentId*`
- In `body`: `enabled*` boolean, `channels*` [SMS|Email|WhatsApp|IG|FB|WebChat|Live_Chat|TIKTOK], `timezoneMode*` contact|business, `schedule*` {mon*:{enabled*:boolean, slots*:[{…}]}, tue*:{enabled*:boolean, slots*:[{…}]}, wed*:{enabled*:boolean, slots*:[{…}]}, thu*:{enabled*:boolean, slots*:[{…}]}, fri*:{enabled*:boolean, slots*:[{…}]}, sat*:{enabled*:boolean, slots*:[{…}]}, sun*:{enabled*:boolean, slots*:[{…}]}}, `continueConversations*` {enabled*:boolean, inactivityTimeout*:{value*:number, unit*:minutes|hours}}, `offHoursAutoReply*` {enabled*:boolean, message*, sendNotification:boolean, notificationConfig:{emailNotification*:{…}, contactTags*:[string]}}, `followUp*` {enabled*:boolean, message*}

**`ghl_conversation_ai_patch_updatefollowupsettings_ac9fcbd5`**: change when follow-up actions may write

- `agentId*`
- In `body`: `actionIds*` [string], `followupSettings*` {dynamicChannelSwitching:boolean, followUpHours:boolean, workingHours:[{dayOfTheWeek*:number, intervals:[{…}]}], timezoneToUse:contact|business}

**`ghl_conversation_ai_post_attachactiontoagent_8c86642e`**: add one action to a Conversation AI agent; the fields inside `details` depend on `type`, see agent actions

- `agentId*`
- In `body`: `type*` triggerWorkflow|updateContactField|appointmentBooking|stopBot|humanHandOver|advancedFollowup|transferBot|customApi, `name*`, `details*` {workflowIds*:[string], triggerCondition*, triggerMessage} | {contactFieldId*, description*, contactUpdateExamples:[string]} | {actionId, calendarId*, onlySendLink*:boolean, triggerWorkflow*:boolean, workflowIds:[string], sleepAfterBooking*:boolean, sleepTimeUnit:days|hours|minutes, sleepTime:number, transferBot*:boolean, transferAgent, rescheduleEnabled:boolean, cancelEnabled:boolean} | {stopBotDetectionType*:Goodbye|Custom, stopBotTriggerCondition*, reactivateEnabled*:boolean, sleepTimeUnit:days|hours|minutes, sleepTime:number, enabled*:boolean, stopBotExamples*:[string], finalMessage*, tags:[string]}

**`ghl_conversation_ai_put_updateaction_1ceabc16`**: change one action of a Conversation AI agent

- `actionId*`
- `agentId*`
- In `body`: `type*` triggerWorkflow|updateContactField|appointmentBooking|stopBot|humanHandOver|advancedFollowup|transferBot|customApi, `name*`, `details*` {workflowIds*:[string], triggerCondition*, triggerMessage} | {contactFieldId*, description*, contactUpdateExamples:[string]} | {actionId, calendarId*, onlySendLink*:boolean, triggerWorkflow*:boolean, workflowIds:[string], sleepAfterBooking*:boolean, sleepTimeUnit:days|hours|minutes, sleepTime:number, transferBot*:boolean, transferAgent, rescheduleEnabled:boolean, cancelEnabled:boolean} | {stopBotDetectionType*:Goodbye|Custom, stopBotTriggerCondition*, reactivateEnabled*:boolean, sleepTimeUnit:days|hours|minutes, sleepTime:number, enabled*:boolean, stopBotExamples*:[string], finalMessage*, tags:[string]}

**`ghl_voice_ai_post_createagent_998be5d3`**: create a Voice AI agent

- In `body`: `locationId*`, `agentName`, `businessName`, `welcomeMessage`, `agentPrompt`, `language` en-US|pt-BR|es|fr|de|it|nl-NL|multi, `patienceLevel` low|medium|high, `maxCallDuration` number, `agentWorkingHours` [{dayOfTheWeek*:number | number | number | number, intervals*:[{startHour*:number, endHour*:number, startMinute*:number, endMinute*:number}]}], `timezone`, `isAgentAsBackupDisabled` boolean

**`ghl_voice_ai_patch_patchagent_2dff8d91`**: change one Voice AI agent, also its phone number and hours; send only the changed fields

- `agentId*`
- In `body`: `agentName`, `businessName`, `welcomeMessage`, `agentPrompt`, `language` en-US|pt-BR|es|fr|de|it|nl-NL|multi, `patienceLevel` low|medium|high, `maxCallDuration` number, `inboundNumber`, `agentWorkingHours` [{dayOfTheWeek*:number | number | number | number, intervals*:[{startHour*:number, endHour*:number, startMinute*:number, endMinute*:number}]}], `timezone`, `isAgentAsBackupDisabled` boolean
- Send only the changed fields and compare the whole agent afterwards.

**`ghl_voice_ai_post_createagentaction_6b7fd87f`**: add one action to a Voice AI agent; the fields inside `actionParameters` depend on `actionType`, see agent actions

- In `body`: `agentId*`, `locationId*`, `actionType*` CALL_TRANSFER|DATA_EXTRACTION|IN_CALL_DATA_EXTRACTION|WORKFLOW_TRIGGER|SMS|APPOINTMENT_BOOKING|CUSTOM_ACTION|KNOWLEDGE_BASE, `name*`, `actionParameters*` {triggerPrompt*, transferToType*, transferToValue*, triggerMessage*, hearWhisperMessage:boolean} | {contactFieldId*, description*, examples*:[string], overwriteExistingValue:boolean} | {contactFieldId*, description*, examples*:[string], overwriteExistingValue:boolean} | {triggerPrompt*, triggerMessage*, workflowId*}

**`ghl_agent_studio_post_createagent_0c434b56`**: add an Agent Studio agent with an empty first version

- In `body`: `locationId*`, `name`, `description`, `status*` active|inactive|archived, `version*` object

**`ghl_agent_studio_patch_updateagent_77b296ee`**: change one version of an Agent Studio agent

- `versionId*`
- In `body`: `locationId*`, `versionName`, `description`, `nodes` [object], `edges` [object], `globalConfig` object
- Also in `body`, if the read gives them, send them back unchanged: `globalVariables`, `inputVariables`, `runtimeVariables`, `userId`, `userName`

**`ghl_agent_studio_post_promotetoproduction_683092e5`**: put one version of an Agent Studio agent live

- `versionId*`
- In `body`: `locationId*`

**`ghl_agent_studio_post_executeagent_3fc95c55`**: ask a published Agent Studio agent one test question; it runs its real steps

- `agentId*`
- In `body`: `message*`, `executionId`, `versionId`, `locationId*`
