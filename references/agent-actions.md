# Agent actions

An action is something the agent does besides talking. Every action needs a clear condition: "when the customer picks a time", not "when needed".

## Conversation AI

`type` and the fields of `details`:

- `appointmentBooking`: `calendarId`, `onlySendLink`, `triggerWorkflow`, `sleepAfterBooking`, `transferBot` (all four true or false). With `onlySendLink: true` the others must be false. `rescheduleEnabled` and `cancelEnabled` let customers move or cancel a visit.
- `humanHandOver`: `enabled`, `handoverType` (`contactRequest`, `lackOfInformation`, `failedToResolveIssue`, `custom`), `triggerCondition`, `finalMessage`, `reactivateEnabled`; `examples` for `contactRequest` and `custom`; `createTask`, `skipAssignToUser`, `assignToUserId`. With `reactivateEnabled: true` also `sleepTime` and `sleepTimeUnit`.
- `stopBot`: `enabled`, `stopBotDetectionType` (`Goodbye` or `Custom`), `stopBotTriggerCondition`, at least two `stopBotExamples`, `finalMessage`, `reactivateEnabled`.
- `triggerWorkflow`: `workflowIds`, `triggerCondition`.
- `advancedFollowup`: `enabled`, `scenarioId` (`contactStoppedReplying`, `contactIsBusy`, `contactRequested`), `followupSequence` with `id`, `followupTime`, `followupTimeUnit` for each step, at most 60 minutes, 24 hours or 180 days. `aiEnabledMessage: false` with `customMessage` sends your own words.

The action `name` has 3 to 50 characters. Sharing data with an outside address (`customApi`) is set up in HighLevel, not here.

## Voice AI

`actionType` and `actionParameters`:

- `APPOINTMENT_BOOKING`: `calendarId`, `daysOfOfferingDates`, `slotsPerDay`, `hoursBetweenSlots`.
- `CALL_TRANSFER`: `triggerPrompt`, `transferToType: "number"`, `transferToValue` with + and country code, `triggerMessage`.
- `SMS`: `triggerPrompt`, `triggerMessage`, `messageBody`.
- `WORKFLOW_TRIGGER`: `triggerPrompt`, `triggerMessage`, `workflowId`.
- `KNOWLEDGE_BASE`: `triggerPrompt`, `knowledgeBaseId`.

## What the person should know before the yes

A booking action puts real visits in the calendar. A workflow may send messages or change data. A transfer rings a real phone. A follow-up writes to customers who stopped answering.
