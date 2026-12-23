---
name: reply-from-knowledge
description: Draft replies to TullyDesk Chat visitors using only the business's own knowledge and rules, and send them only after the user approves each one. Use when the user asks to answer, reply to or follow up with chats or visitors.
---

# Reply from knowledge

1. Find the chats to answer: the ones the user named, or `list_conversations` with `needs_person` true and `status` open.
2. For each chat, call `get_conversation`. Read its `reply_rules`:
   - `house_rules` apply to every business and come first.
   - `instructions` are this website's own guidance (tone, dos and don'ts).
   - `style` says how chat replies are written.
   - `knowledge` holds passages from the business's information that match the visitor's latest messages.
   - `when_not_known` is the message the website's assistant uses when it has no answer.
3. If the visitor asks something the passages don't cover, call `search_knowledge` with their question (and the chat's `website`).
4. Draft the reply:
   - State facts only from the knowledge passages. Never answer from general knowledge, and never guess prices, availability, dates, policies or contact details.
   - If the knowledge doesn't cover the question, say the team will check and get back to them, and tell the user what is missing.
   - Follow the house rules, the website's instructions and the style: short, friendly, plain text, in the visitor's language.
5. Show the user each draft with the visitor's question above it. Send nothing yet.
6. Only after the user approves a draft (they may edit it), call `send_reply` with that exact text. Send each approved reply once.
7. If the user agrees, add a note with `add_conversation_note`, or close a finished chat with `update_conversation` (`status` closed).
8. For questions the knowledge didn't cover, offer to add an answer to the knowledge (see the fill-knowledge-gaps skill).
