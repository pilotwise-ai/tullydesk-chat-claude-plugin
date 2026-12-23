---
name: weekly-chat-report
description: "Summarize how a TullyDesk Chat account is doing over 7, 30 or 90 days compared with the period before, covering chats, leads, AI answers, handoffs and response times. Use when the user asks for a report, numbers, trends or how the chat is performing."
---

# Weekly chat report

1. Call `get_account` for the websites and plan, including AI reply usage this month.
2. Call `get_report` with `days` 7 (or 30 or 90 if the user asked). If the business has several websites and the user asks about one, pass its `website`.
3. Call `list_unanswered_questions` for the same period.
4. Write a short report:
   - A one-line headline with the biggest change against the period before.
   - **Numbers**: chats, leads, AI replies, chats handed to the team and response times, each with the change against the period before.
   - **Top pages** where chats start.
   - **Gaps**: the most common questions Tully couldn't answer.
   - **Usage**: AI replies used this month against the plan's limit, if close to it.
   - Two or three practical suggestions based only on these numbers.
5. Never invent numbers. If something isn't in the results, leave it out.

Do not change anything unless the user asks.
