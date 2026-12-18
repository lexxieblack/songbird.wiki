> Your personal Songbird settings: reply visibility, web search, memory, and the controls for your stored data.

- **Category:** 👤 Personal
- **Works in:** servers and DMs
- **Requires:** a personal install (the server app cannot open it)
- **Visibility:** ephemeral; only you see the panel
- **Affects:** your account only

## Usage

```text
/user-settings
```

No options. The panel opens on **Overview** with a select for **Overview**, **AI**, and **Data**.

If Songbird is not added to your account, the command is not available. The in-Discord hint explains how to add the personal app; in servers where the server restricts external apps, replies are forced private.

## Overview

The overview shows your current AI toggles and how many memories are stored, for example:

```text
AI
Private replies: On · Web search: On · Memory: On

Memories
3 of 25 stored
```

Pick a category from the select to change a setting.

## AI

| Setting | Default | What it does |
|---|---|---|
| **Private replies** | On | Only you can see `/chat` replies in servers. Turn it off to post replies publicly. |
| **Web search** | On | Lets `/chat` use Google Search for current information. |
| **Memory** | On | Lets Songbird save durable facts about you. Turning it off keeps stored memories but stops new saves. |

Public `/chat` replies can still reference your private conversation history, which is why replies are private by default.

### Memory

Songbird saves facts when they matter, such as your preferred name, timezone, or a correction you make. Memory is used only in user-scope chat: `/chat` and DMs.

- A user can hold up to **25 memories**, each up to **300 characters**.
- The **Manage memories** button opens the editor, five memories per page.
- Each memory can be **Edit**ed or **Forget**ten.
- **Add memory** opens a modal for a fact you want saved.
- **Forget all** deletes every memory after a confirmation.
- The brain button on a reply where a memory was saved opens that memory for editing. Only the person it belongs to can use it.

Memory uses the primary model. The fallback model cannot save memories, so recall and saves pause when Songbird is on the fallback.

## Data

Every action here edits the database only. Discord messages stay where they are.

| Action | What it does |
|---|---|
| **Reset conversation** | Deletes every message in your shared DM and `/chat` history, then reports the count |
| **Delete last message** | Removes the newest message from the shared conversation, whether yours or Songbird's |
| **Export data** | Downloads your conversation, server messages, and memories as JSON |
| **Erase everything** | Deletes all of your stored data after a confirmation |

### Export data

The export is an ephemeral message with a file named `songbird_data_export.json`. It contains:

- Your shared DM and `/chat` conversation.
- Your messages in server conversations and the replies they received.
- Every memory stored about you.

Export is limited to once every **2 hours** per user by default (`llm.export_cooldown_seconds`). Asking again too soon returns the standard cooldown message with the remaining time.

### Erase everything

Erase deletes your settings, memories, shared conversation, authored messages, feedback link, wallet, ledger, game stats, daily transmission plays and streak, and stored role snapshots. Any live game you are in is abandoned and the other seats are refunded first. Discord messages, moderation records, and ban records stay.

This cannot be undone. Export first if you might want a copy.

## Retention

Conversation history is trimmed to **200 messages** by default (`db.retention_count`). Trimming always keeps a user and model pair together.

## Tips

- Reset before starting a new topic if old context keeps leaking into answers.
- Use **Add memory** for stable facts you want Songbird to keep, rather than repeating them in chat.
- A memory toggle hides nothing: turning memory off stops new saves, and the stored facts remain until you delete them.
- The panel's buttons only work for the person who opened it, and the panel expires after five minutes.

## Related

- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
