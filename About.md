> Information about Songbird, plus the links you need to add her to your account or a server, read her source, or find the policies.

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
- The two install paths: add her to your account and she travels with you, or add her to a server and share the room. Conversations stay yours either way.
- Credit to the bot owner, if `bot.owner_id` is set, and the running version.
- A row of link buttons:

| Button | Destination |
|---|---|
| **Add App** | Discord install dialog for the bot's application ID; opens the account-or-server choice. Disabled when the bot is not public. |
| **Source** | `bot.source_code_url` |
| **Issues** | `bot.source_code_url` + `/issues` |
| **Privacy** | `bot.source_code_url` + `/blob/main/PRIVACY.md` |
| **Terms** | `bot.source_code_url` + `/blob/main/TERMS.md` |

Buttons are disabled when the matching URL is not configured. The Issues, Privacy, and Terms links are derived from the source URL, so a self-hosted instance points at its own repository.

When support links are configured, a second panel shows a short "keep her online" message and one button per tip link.

## Tips

- Use **Add App** to install Songbird on your account (personal commands such as `/user-settings`) or in another server.
- Use **Issues** to report a bug or request a feature for the hosted instance.
- The repository is the place to look if you want to self-host or contribute.

## Related

- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
- [Support](https://github.com/lexxieblack/songbird/wiki/Support)
- [Feedback](https://github.com/lexxieblack/songbird/wiki/Feedback)
