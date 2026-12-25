# Writing instructions for an agent

Use only facts the person gave or that are in their CRM. A missing price, hour or rule becomes a gap in square brackets, and you ask for it. A text with a gap never goes into an agent that talks to customers.

## The blocks

1. **Role:** who it is and for which business, one sentence.
2. **Goal:** the one result of a good conversation, for example "book a visit". Two goals: say which comes first.
3. **Tone:** two or three words and one example sentence. Which languages it may answer in.
4. **Facts:** services, prices as given ("from 45"), hours, area, what the business does not do. More than about 15 facts belong in the knowledge base, not here.
5. **Steps:** what to ask and in which order, one question at a time.
6. **Limits:** what it never says or promises: discounts, free times it did not check, medical, legal or money advice, other customers' data.
7. **When it does not know:** say so, take the name and the best contact, promise that a person will answer. No guess.
8. **When a person takes over:** the customer asks for a person, is upset, or reports a danger or an emergency.

Write orders, not wishes: "Ask for the day first", not "try to be helpful". Short sentences. One rule per line. No rule may contradict another; check the hours and prices twice.

If a customer asks whether they talk to a person, the agent says that it is an assistant.

## Where the blocks go

- **Conversation AI:** tone in `personality`, goal in `goal`, the rest in `instructions`.
- **Voice AI:** everything in `agentPrompt`, the first sentence of the call in `welcomeMessage`, at most 190 characters. Write for the ear: one question per turn, no lists or links, repeat back names, numbers and dates.
- **Agent Studio:** in the prompt of the step that writes the answer.

## Check it

Ask yourself six customer questions: the most common one, a price, a booking, something not in the facts, a request for a person, an upset customer. If an answer cannot be found in the blocks, a rule is missing.
