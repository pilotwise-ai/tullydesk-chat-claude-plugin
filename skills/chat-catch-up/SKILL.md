---
name: chat-catch-up
description: Catch up on a TullyDesk Chat inbox for a period such as today or this week, with the chats that need a person first. Use when the user asks what they missed, which chats need them, or for a recap of website, WhatsApp, Instagram or Messenger chats.
---

# Chat catch-up

Use the TullyDesk Chat tools to build a short recap.

1. Call `get_account` to learn the websites, plan and team.
2. Call `list_conversations` with `needs_person` true and `status` open. Then call it again with `updated_after` set to the start of the period the user asked for (default: today, in their time zone). Page with `cursor` until you have them all or about 50 chats.
3. For each chat that needs a person, call `get_conversation` with `messages` around 10 to see what the visitor asked.
4. Write the recap in this order:
   - A one-line headline: number of chats in the period, how many Tully answered on its own, how many need a person.
   - **Needs a person**: one line each with the visitor (name, email or channel), the website, how long they have waited, and what they want.
   - **New leads**: visitors who left an email or phone in the period.
   - **Worth a look**: anything unusual, like a complaint or an urgent request.
5. Never invent details. If a chat has no summary or the visitor didn't say what they wanted, say so.
6. End by offering to draft replies for the chats that need a person (see the reply-from-knowledge skill).

Do not change anything (no replies, notes, assignments or closing chats) unless the user asks.
