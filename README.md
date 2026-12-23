# TullyDesk Chat for Claude

Connects Claude to your [TullyDesk Chat](https://chat.tullydesk.com) website chat and inbox, so you can ask about your chats, leads and reports, draft replies from your own knowledge, and teach your AI assistant new answers.

## What is included
- **MCP connector** `https://chat.tullydesk.com/mcp` (sign in with OAuth; works on every TullyDesk Chat plan, including Free).
- **Skills**
  - `chat-catch-up`: a recap of the chats that need a person and new leads.
  - `reply-from-knowledge`: draft replies from the business's own knowledge and rules, sent only after you approve each one.
  - `fill-knowledge-gaps`: find the questions Tully couldn't answer and add approved answers.
  - `weekly-chat-report`: chats, leads, AI answers and handoffs compared with the period before.

## Setup
1. Install the plugin.
2. When Claude asks to connect TullyDesk Chat, sign in and press Allow. Choose **All websites** or only the websites Claude should see, and tick **Read only** if Claude should not make changes.
3. Try: "Which chats need a person today?"

Full guide: https://chat.tullydesk.com/integrations/claude

## What Claude can and cannot do
Can read conversations, search messages, read contacts and their notes, see reports and live visitors, and look at and search the knowledge Tully answers from, together with each website's guidance and TullyDesk's house rules, so replies follow how each business works. Can send replies to visitors, close, reopen or assign chats, pause or resume Tully in a chat, add notes, save contacts and add knowledge answers. Every change asks first. Cannot delete anything, or change billing, the team, API keys or settings. Disconnect any time in Claude, or in TullyDesk Chat under API & developers, Connected to Claude.

## Accurate answers
Claude answers questions about the business only from its own knowledge (website pages, files and saved answers). When the knowledge doesn't cover a question, Claude says the team will check instead of guessing.

## Privacy
Claude only sees what the person who connected can see in TullyDesk Chat, and only the websites they chose. TullyDesk's privacy policy: https://chat.tullydesk.com/privacy

## Support
Help center: https://chat.tullydesk.com/help. Signed-in customers can also open a support ticket from the Help menu in their TullyDesk Chat account.

## License
MIT
