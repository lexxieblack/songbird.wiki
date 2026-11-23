> Download your private conversation as a JSON file.

- **Category:** 🤖 AI
- **Works in:** servers and DMs
- **Visibility:** ephemeral — only you see the response
- **Cooldown:** 2 hours per user by default (`llm.export_cooldown_seconds`)

## Usage

```text
/export
```

No options.

## What you get

An ephemeral message with a file named `conversation_export.json`. The file contains an array of messages in chronological order:

```json
[
  {
    "role": "user",
    "content": "Hello",
    "created_at": "2026-01-01T12:00:00+00:00"
  },
  {
    "role": "model",
    "content": "Hey. What do you need?",
    "created_at": "2026-01-01T12:00:01+00:00"
  }
]
```

| Field | Meaning |
|---|---|
| `role` | `user` or `model` |
| `content` | The exact stored message |
| `created_at` | UTC timestamp |

## Behaviour and limits

- Only the **private** conversation is exported: `/chat` in any server plus DMs. The separate per-server @mention history is not included.
- If there is no history, the bot replies with "No conversation history found."
- The cooldown is per user. Asking again too soon returns the standard cooldown message with the remaining time.
- The cooldown duration is set by `llm.export_cooldown_seconds` (default `7200`).
- The download is ephemeral, but the file itself is only as private as your Discord client — anyone with access to your account can open it.

## Tips

- Export before using `Reset Conversation` in `/manage` if you want a backup.
- The JSON format is stable and easy to import into scripts or other tools.

## Related

- [Manage](https://github.com/lexxieblack/songbird/wiki/Manage)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
