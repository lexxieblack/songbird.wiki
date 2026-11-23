> Talk with Songbird. She remembers the conversation, knows your display name, and can pull in current information from the web.

- **Category:** 🤖 AI
- **Works in:** servers and DMs
- **History:** saved per user in the private conversation
- **Model:** Google Gemini (`llm.model`, configurable) with a fallback model

## Usage

```text
/chat message:<your message>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `message` | string | yes | The message to send to Songbird |

## How it works

- Every `/chat` call loads your private conversation from PostgreSQL and sends the newest messages back to the model as context. The window is `llm.message_count` (default: **30**).
- Your display name, username, the server name, and the channel name are included in the system prompt, so she can refer to where you are.
- The model has **Google Search grounding** enabled, which is why she can sometimes answer questions about recent events.
- In DMs and @mention conversations, replying to a message includes the referenced message as context. `/chat` itself only sends the text you pass, so quote the message in the option if you need it there.
- Songbird saves both your message and her reply. If the model returns an empty answer, nothing is saved and no reply is posted.
- If the model call fails, she answers with an in-character error rather than a stack trace.

### Where the conversation lives

| Place | Conversation used | Managed by `/manage` and `/export`? |
|---|---|---|
| `/chat` anywhere | Your private conversation | Yes |
| DMs to the bot | Your private conversation | Yes |
| @mention in a server | A separate **per-server** conversation, shared by everyone in that server | No |

`/chat` in a server and DMs both write to the same private history. @mentions are a different history used by the server; there is currently no command to reset or export a server conversation.

## Examples

- `/chat message:How do I get started with Python?`
- `/chat message:Summarise what we decided about the deployment earlier.`
- DM the bot with a normal message — no command needed.
- Reply to a link in a channel and mention Songbird to ask about it.

## Tips

- Use `/quickchat` for one-off questions; it does not save anything.
- Use `/manage` to reset the conversation, delete the last message, or tell the AI something about you.
- Use `/export` to download the private conversation as JSON.
- The ❌ button on a reply deletes that reply for everyone.

## Related

- [Manage](https://github.com/lexxieblack/songbird/wiki/Manage)
- [Export](https://github.com/lexxieblack/songbird/wiki/Export)
- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
