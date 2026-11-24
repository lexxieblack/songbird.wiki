> Ban a user or a whole server from using Songbird, and inspect the ban lists. These are maintenance commands for whoever hosts the bot.

- **Category:** 🔒 Management
- **Works in:** only the server set by `BOT__MANAGEMENT_GUILD_ID` (`BotSettings.management_guild_id`) — the commands are not registered in DMs or any other server
- **Requires:** the bot owner (`bot.owner_id`)
- **Scope:** guild commands, synced to that one server; global only when the setting is unset
- **Hidden from:** `/help` and the command list, by design

Not to be confused with [`/manage`](https://github.com/lexxieblack/songbird/wiki/Manage), which wipes or edits *your own* chat memory.

## Usage

```text
/ban-user       user_id:<id> [reason:<text>]
/unban-user     user_id:<id>
/list-user-bans
/ban-guild      guild_id:<id> [reason:<text>]
/unban-guild    guild_id:<id>
/list-guild-bans
```

| Command | Options | What it does |
|---|---|---|
| `/ban-user` | `user_id` (required), `reason` (optional) | Bans a user and deletes their stored data |
| `/unban-user` | `user_id` (required) | Removes a user ban |
| `/list-user-bans` | — | Lists every banned user |
| `/ban-guild` | `guild_id` (required), `reason` (optional) | Bans a server and deletes its stored conversation |
| `/unban-guild` | `guild_id` (required) | Removes a server ban |
| `/list-guild-bans` | — | Lists every banned server |

`user_id` and `guild_id` are Discord snowflakes, passed as text because they do not fit a 32-bit integer. Enable **Developer Mode** in Discord, then right-click a user or server and choose **Copy ID**.

## User bans

A user ban is per Discord account, so it follows the person into every server. It is not a Discord ban: they stay in the server, they just cannot use Songbird.

While a user is banned:

- Every slash command is refused with "You are not allowed to use this bot."
- DMs are ignored completely, with no reply at all.
- Their private conversation history is deleted, along with any text they saved through `Edit User Info`.
- Feedback they already sent stays in the feedback thread; a ban is not a retroactive wipe of Discord messages.

The ban applies immediately. Unbanning also applies immediately, but the deleted history and user info are gone for good.

## Guild bans

A guild ban removes Songbird from the server rather than blocking individual commands:

- She leaves on the next @mention there and on the next restart. If the server adds her again, the owner gets a DM with the guild name, owner and member count, and then she leaves.
- The per-server @mention conversation for that guild is deleted when the ban is created.
- User bans and guild bans are independent. Banning a guild does not ban its members, and a banned user can still be in a server that is not banned.

The `reason` is for your own records only; the target is never told.

## The lists

`/list-user-bans` and `/list-guild-bans` post a red embed with one line per entry: the ID, the reason if one was given, and when the ban was created (UTC). An empty list replies "No users are currently banned." or "No guilds are currently banned."

These replies are **not ephemeral**, so they post in whatever channel of the management server you run them in. Pick a private one.

## Errors

| Situation | Reply |
|---|---|
| The ID is not a number | "Invalid user ID." or "Invalid guild ID." |
| The target is already banned | "User already banned." or "Guild already banned." |
| The target is not in the ban list | "User not found in ban list." or "Guild not found in ban list." |
| Someone who is not the owner runs one | "This command is only available to the bot owner." |

## Notes

- Only the account in `bot.owner_id` passes the owner check. With no owner configured, nobody can run these commands.
- `BOT__MANAGEMENT_GUILD_ID` in `.env` (or `bot.management_guild_id`) fixes which server gets the six commands. Guild commands are registered there only, which is why they do not appear anywhere else and why they sync instantly instead of waiting for the global command sync. It is read at startup, so restart after changing it.
- Without that setting the commands are global, and only the owner can see or use them anyway.
- Both ban lists live in the `management` schema (`management.user_ban`, `management.guild_ban`), so they survive restarts and redeploys.
- Ban records live only in the database, so `/unban-user` or `/unban-guild` is the only way to lift one.

## Related

- [Manage](https://github.com/lexxieblack/songbird/wiki/Manage)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Export](https://github.com/lexxieblack/songbird/wiki/Export)
