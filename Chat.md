> Talk with Songbird. She remembers the conversation, knows your display name, can look things up, and can save durable facts about you.

- **Category:** 🤖 LLM
- **Works in:** servers and DMs
- **History:** saved per user in the private conversation
- **Model:** Google Gemini (`llm.model`, configurable) with a fallback model
- **Privacy:** `/chat` replies are private by default in servers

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
- Web search is on by default for `/chat` and can be turned off in `/user-settings` → **AI**. Links in your message can be read as URL context.
- In DMs, @mention conversations, and replies, a referenced message is included as context. `/chat` itself only sends the text you pass.
- Songbird saves both your message and her reply. If the model returns an empty answer, nothing is saved and no reply is posted.
- Conversation history is trimmed to `db.retention_count` (default: **200**), always keeping a user and model pair together.
- If the model call fails, she answers with an in-character error rather than a stack trace.

### Private replies

In servers, `/chat` replies are **ephemeral by default**, so only you see the answer. Until you have seen it, `/chat` adds a one-time hint explaining where to change it. Turn **Private replies** off in `/user-settings` → **AI** to post answers publicly.

The setting needs a personal install. In servers where the server restricts external apps, replies stay private regardless.

### Memory

Songbird can save durable facts about you, such as your preferred name, timezone, or a correction you make. Memory is used only in user-scope chat: `/chat` and DMs.

- A user can hold up to **25 memories**, each up to **300 characters**.
- Memory is on by default and can be turned off in `/user-settings` → **AI**. Turning it off keeps stored facts but stops new saves.
- When a reply saves a memory, it carries a brain button that opens that memory for editing.
- Manage, add, or forget every memory in `/user-settings` → **AI** → **Manage memories**.
- Memory uses the primary model. The fallback model cannot save memories.

### Passive guild chat

In a server, Songbird also answers without a slash command when someone:

- @mentions her, if **Mentions** is on in `/server-settings` → **AI**;
- replies to one of her messages, if **Replies** is on in `/server-settings` → **AI**.

Passive replies use a separate **per-server** conversation, shared by everyone in that server. DMs are answered as your private conversation. Bans and the blackwall are enforced before a reply is generated.

### Where the conversation lives

| Place | Conversation used | Reset by `/user-settings`? | Included in export? |
|---|---|---|---|
| `/chat` anywhere | Your private conversation | Yes | Yes |
| DMs to the bot | Your private conversation | Yes | Yes |
| @mention or reply in a server | A separate **per-server** conversation | No | Yes, your messages and their replies |

`/chat` in a server and DMs both write to the same private history. Server conversations are shared by the channel's members and are not reset by the personal reset action.

## Examples

- `/chat message:How do I get started with Python?`
- `/chat message:Summarise what we decided about the deployment earlier.`
- DM the bot with a normal message — no command needed.
- Reply to a link in a channel and mention Songbird to ask about it.

## Tips

- Use `/quickchat` for one-off questions; it does not save anything.
- Use `/user-settings` → **Data** to reset the conversation, delete the last message, export it, or erase everything.
- Use `/user-settings` → **AI** to change reply visibility, web search, and memory.
- The ❌ button on a reply deletes that reply for everyone.

## Related

- [User Settings](https://github.com/lexxieblack/songbird/wiki/User-Settings)
- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
