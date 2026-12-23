---
name: fill-knowledge-gaps
description: Find the questions a TullyDesk Chat assistant (Tully) couldn't answer and add approved answers to its knowledge. Use when the user asks what Tully couldn't answer, how to improve its answers, or to teach Tully something.
---

# Fill knowledge gaps

1. Call `list_unanswered_questions` (default `days` 30, or the period the user asked for).
2. Group questions that ask the same thing, and count how often each came up. Put the most frequent first.
3. For each group, call `search_knowledge` to check whether the answer is already there in other words. If it is, say so: the knowledge may need clearer wording rather than a new answer.
4. Show the user the list: the question, how many times it was asked, and whether anything related exists.
5. Ask the user for the correct answers. You may suggest wording, but only from facts the user gives you or that are already in the knowledge. Never make up prices, policies, hours or contact details.
6. Only after the user approves an answer, call `add_knowledge_answer` with the visitor's question as `question` and the approved text as `answer` (and `website` if the business has several websites). Each answer counts as one knowledge source on the plan; mention this if they add many.
7. Confirm what was added. Tully uses new answers right away.
