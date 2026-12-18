> Ban a user or a whole server from using Songbird, inspect the ban lists, and change the bot's presence. These are maintenance commands for whoever hosts the bot.

- **Category:** 🔒 Management
- **Works in:** only the server set by `BOT__MANAGEMENT_GUILD_ID` (`bot.management_guild_id`) — the commands are not registered in DMs or any other server
- **Requires:** the bot owner (`bot.owner_id`)
- **Scope:** guild commands, synced to that one server; global only when the setting is unset
- **Hidden from:** `/help` and the command list, by design
- **Visibility:** every reply is ephemeral

Not to be confused with [`/user-settings`](https://github.com/lexxieblack/songbird/wiki/User-Settings), which manages *your own* data, or [`/server-settings`](https://github.com/lexxieblack/songbird/wiki/Server-Settings), which configures one server.

## Usage

```text
/ban-user       user_id:<id> [reason:<text>]
/unban-user     user_id:<id>
/list-user-bans
/ban-guild      guild_id:<id> [reason:<text>]
/unban-guild    guild_id:<id>
/list-guild-bans
/bot-settings
```

| Command | Options | What it does |
|---|---|---|
| `/ban-user` | `user_id` (required), `reason` (optional) | Bans a user and erases their stored data |
| `/unban-user` | `user_id` (required) | Removes a user ban |
| `/list-user-bans` | — | Lists every banned user |
| `/ban-guild` | `guild_id` (required), `reason` (optional) | Bans a server, deletes its conversation history, and leaves it |
| `/unban-guild` | `guild_id` (required) | Removes a server ban |
| `/list-guild-bans` | — | Lists every banned server |
| `/bot-settings` | — | Opens the presence panel for status and status message |

`user_id` and `guild_id` are Discord snowflakes, passed as text because they do not fit a 32-bit integer. Enable **Developer Mode** in Discord, then right-click a user or server and choose **Copy ID**.

## User bans

A user ban is per Discord account, so it follows the person into every server. It is not a Discord ban: they stay in the server, they just cannot use Songbird.

While a user is banned:

- Every slash command is refused with "You are not allowed to use this bot."
- DMs are ignored completely, with no reply at all.
- Their stored data is erased: settings, memories, shared conversation, authored messages, feedback link, wallet, ledger, game stats, daily transmission plays and streak, and stored role snapshots. Any live game they are in is abandoned and the other seats are refunded.
- Feedback they already sent stays in the Discord forum thread; the bot's link to it is deleted.
- Moderation records and the ban record itself stay.

The ban applies immediately. Unbanning also applies immediately, but the erased data is gone for good.

`/ban-user` replies with, for example:

```text
User **123456789012345678** banned. Reason: abuse
```

## Guild bans

A guild ban removes Songbird from the server rather than blocking individual commands:

- If the server is cached, she leaves immediately.
- The per-server conversation for that guild is deleted when the ban is created.
- If the server adds her again, the owner gets a DM with the guild name, owner, and member count, and then she leaves.
- She is also left out of the next guild sync after a restart.
- User bans and guild bans are independent. Banning a guild does not ban its members, and a banned user can still be in a server that is not banned.

The `reason` is for your own records and the audit log; the target is never told.

## The lists

`/list-user-bans` and `/list-guild-bans` reply ephemerally with a red embed, one line per entry:

```text
• **123456789012345678** — abuse (banned 2026-12-13 14:05 UTC)
```

The list shows up to 30 entries, then `... and 12 more`. An empty list replies "No users are currently banned." or "No guilds are currently banned."

## Bot settings

`/bot-settings` opens an ephemeral presence panel:

| Control | What it does |
|---|---|
| **Status** | **Online**, **Idle / Away**, **Do Not Disturb**, or **Invisible** |
| **Edit status message** | The custom activity text, up to 128 characters; leave it empty to remove it |

Changes apply to the live connection immediately and are stored in the database, so they survive restarts. `bot.status` and `bot.activity` in the config only seed the table on first startup; after that, the panel owns them.

## Errors

| Situation | Reply |
|---|---|
| The ID is not a number | "Invalid user ID." or "Invalid guild ID." |
| The target is already banned | "User already banned." or "Guild already banned." |
| The target is not in the ban list | "User not found in ban list." or "Guild not found in ban list." |
| Someone who is not the owner runs one | "This command is only available to the bot owner." |

## Notes

- Only the account in `bot.owner_id` passes the owner check. With no owner configured, nobody can run these commands.
- `BOT__MANAGEMENT_GUILD_ID` in `.env` (or `bot.management_guild_id`) fixes which server gets the commands. Guild commands are registered there only, which is why they do not appear anywhere else and why they sync instantly instead of waiting for the global command sync. It is read at startup, so restart after changing it.
- Without that setting the commands are global, and only the owner can see or use them anyway.
- Ban records, audit entries, blackwall configuration, and bot settings live in the public schema (`user_ban`, `guild_ban`, `audit_log`, `blackwall`, `bot_settings`), so they survive restarts and redeploys.
- Ban records live only in the database, so `/unban-user` or `/unban-guild` is the only way to lift one.
- The panel and every reply expire or disappear with the ephemeral message; there is no public trace in the management server.

## Related

- [User Settings](https://github.com/lexxieblack/songbird/wiki/User-Settings)
- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
