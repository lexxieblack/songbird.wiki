> Turn the current channel into a honeypot that catches unauthorised bots and prevents raiders from lingering. Anyone who posts there without permission is logged, warned, kicked, or banned.

- **Category:** 🛡️ Moderation
- **Works in:** servers only
- **Requires:** server **Administrator** permission
- **Scope:** one configuration per server, tied to a channel

## Usage

```text
/blackwall
```

Run it in the channel you want to use as the honeypot. No options — the panel configures the current channel, its log channel, allowed roles, and the punishment.

## The panel

| Setting | What it does |
|---|---|
| **Channel** | Sets the current channel as the blackwall, or removes it. Setting a channel checks the bot's permissions first: View Channel, Send Messages, and Ban Members. |
| **Log Channel** | Sets the current channel as the log destination, or removes it. Requires View Channel and Send Messages. |
| **Allowed Roles** | Roles that may post in the blackwall without being punished. Leave empty to allow administrators only. |
| **Punishment** | What happens to a caught user: **Log**, **Warn**, **Kick**, or **Ban**. Default: **Ban**. |
| **Trigger Count** | Number of successful punishments since the blackwall was created. |
| **Default Message** | Posts the configured warning message into the blackwall channel. Disabled until a channel is set. |

## Who is caught

When a non-bot member posts in the configured channel, Songbird checks:

1. Is the guild configured with a blackwall for this channel?
2. Is the author a server administrator? → exempt.
3. Does the author have a whitelisted role? → exempt.
4. Otherwise → trigger.

The triggering message is deleted after the punishment is applied (requires **Manage Messages**).

## Punishments

| Punishment | Effect |
|---|---|
| **Log** | Only writes to the log channel. Does not count toward the trigger count. |
| **Warn** | DMs the user a warning. A user/guild pair is warned at most once every 5 minutes. If DMs are closed, no warning is counted. |
| **Kick** | Kicks the user with the reason "Blackwall honeypot - unauthorised bot detection". |
| **Ban** | Bans the user with the same reason and deletes their messages from the last day. |

Successful warn, kick, and ban punishments increment the trigger count and write an audit-log entry.

## The log

If a log channel is set, every trigger posts a panel containing:

- User mention, username, and avatar
- Account age and server join time
- Roles
- The triggering message content
- Attachment names

The log is sent before the punishment, so it still appears if the punishment fails due to missing permissions.

## Setup tips

- Create the channel so it is visible and writable by `@everyone`; a honeypot nobody can post in catches nothing.
- Do **not** give it an obvious name like `#bot-honeypot`. Bots and raiders look for traps.
- Whitelist staff roles that might legitimately post there.
- Give the bot **Manage Messages** so it can remove the trigger, and **Kick Members** / **Ban Members** for the matching punishments.
- Test with the **Log** punishment first, then switch to **Ban** once you are happy.
- Remove the channel setting to disable the blackwall without deleting the configuration; the log channel and roles are kept.

## Notes

- Only one blackwall channel per server.
- Administrators always bypass the trap, whitelist or not.
- The bot does not punish itself or other bots.
- The blackwall config lives in the `management` database schema; punishment and trigger count survive restarts.

## Related

- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
