> Browse every command Songbird offers, without leaving Discord.

- **Category:** ℹ️ Bot
- **Works in:** servers and DMs
- **Visibility:** ephemeral — only you see the menu
- **Source of truth:** generated from the bot's live command registry

## Usage

```text
/help
/help query:<command or category>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `query` | string | no | Jump straight to a command or category |

The `query` field has autocomplete. Start typing and pick a command (`/chat`) or a category (`Tools`).

## The menu

The root page shows Songbird's banner, a row of links, and the command categories:

- **🤖 LLM** — Chat, Quick Chat, Summary
- **🛠️ Tools** — Translate, Wolfram Alpha, Convert, Search, Fix, Gif, File, Ping
- **ℹ️ Bot** — Help, Changelog, About, Support, Feedback
- **👤 Personal** — User Settings
- **⚙️ Settings** — Server Settings
- **🛡️ Moderation** — Blackwall
- **🎮 Games** — Games, Transmission

Pick a category to see one row per command with a short description. Pick a command to see its full details: description, usage, options, examples, and notes. Every page has a back button, and category pages have a select to jump to another category.

Each row carries an availability badge: **🏰** for the server app, **👤** for the personal app, and both when either install works.

## How it works

- The descriptions, option names, and usage lines are read from the registered slash commands at runtime, so they cannot fall out of sync with the bot.
- A small hand-written layer adds per-command emoji, examples, and tips.
- Bot-owner commands are deliberately hidden, even from the owner.
- Because the menu is generated from the current command list, new commands appear automatically (with a fallback emoji and no custom notes).
- `/help` only lists commands available to the current install; a personal-only command such as `/user-settings` may be missing when Songbird is only in a server.

## Examples

- `/help` — open the main menu
- `/help query:chat` — jump directly to the Chat page
- `/help query:tools` — open the Tools category
- `/help query:games` — open the Games category

## Tips

- Use the autocomplete: it accepts command names, slash-command labels, and category names.
- The ❌ button closes the menu.
- This wiki is the same reference with extra detail that would not fit in Discord.

## Related

- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Support](https://github.com/lexxieblack/songbird/wiki/Support)
- [Feedback](https://github.com/lexxieblack/songbird/wiki/Feedback)
- [Management](https://github.com/lexxieblack/songbird/wiki/Management) (owner only, not in this menu)
