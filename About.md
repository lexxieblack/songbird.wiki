> Information about Songbird, plus the links you need to add her to another server or read her source.

- **Category:** ℹ️ Bot
- **Works in:** servers and DMs
- **Output:** an informational panel with link buttons

## Usage

```text
/about
```

No options.

## What it shows

- Songbird's avatar and configured short description.
- Credit to the bot owner, if `bot.owner_id` is set.
- A row of link buttons:

| Button | Destination |
|---|---|
| **Invite** | Discord OAuth invite for the bot's application ID (disabled when the bot is not public) |
| **Source** | `bot.source_code_url` |
| **Issues** | `bot.source_code_url` + `/issues` |
| **Privacy** | `bot.source_code_url` + `/blob/main/PRIVACY.md` |
| **Terms** | `bot.source_code_url` + `/blob/main/TERMS.md` |

Buttons are disabled when the matching URL is not configured. The Issues, Privacy, and Terms links are derived from the source URL, so a self-hosted instance points at its own repository.

## Tips

- Use **Invite** to add the same bot to another server (public bots only).
- Use **Issues** to report a bug or request a feature for the hosted instance.
- The repository is the place to look if you want to self-host or contribute.

## Related

- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
- [Feedback](https://github.com/lexxieblack/songbird/wiki/Feedback)
