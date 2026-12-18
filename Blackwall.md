> Turn a channel into a honeypot that catches unauthorised bots and prevents raiders from lingering. Anyone who posts there without permission is logged, warned, kicked, or banned.

- **Category:** 🛡️ Moderation
- **Works in:** servers only
- **Requires:** server **Administrator** permission
- **Scope:** one configuration per server, tied to a channel

## Usage

```text
/blackwall
```

No options. The panel configures the blackwall channel, its log channel, whitelisted roles, and the punishment. The channel is chosen in the panel, not taken from where you run the command.

## The panel

| Setting | What it does |
|---|---|
| **Blackwall Channel** | The honeypot channel. Setting a channel checks the bot's permissions first: View Channel, Send Messages, Ban Members, and Manage Messages. Clear it to disable the trap without losing the rest of the configuration. |
| **Log Channel** | Where triggers are reported. Requires View Channel and Send Messages. |
| **Whitelisted Roles** | Roles that may post in the blackwall without being punished. Leave empty to allow administrators only. |
| **Punishment** | What happens to a caught user: **Log**, **Warn**, **Kick**, or **Ban**. Default: **Ban**. |
| **Triggered N times** | The panel subtitle, counting recorded punishments for this server. |
| **Default Message** | Posts the configured warning into the blackwall channel. Disabled until a channel is set. |

If the blackwall or log channel is deleted, Songbird clears that setting automatically. Deleted whitelisted roles are removed from the list.

## Who is caught

When a non-bot member posts in the configured channel, Songbird checks:

1. Is the guild configured with a blackwall for this channel?
2. Is the author a server administrator? → exempt.
3. Does the author have a whitelisted role? → exempt.
4. Otherwise → trigger.

The triggering message is deleted after the punishment is attempted, which requires **Manage Messages**.

## Punishments

| Punishment | Effect |
|---|---|
| **Log** | Writes the trigger to the log channel and the audit log. No action against the user. |
| **Warn** | DMs the user a warning. A user and guild pair is warned at most once every 5 minutes. If DMs are closed, nothing is recorded. |
| **Kick** | Kicks the user with the reason "Blackwall honeypot - unauthorised bot detection". |
| **Ban** | Bans the user with the same reason and deletes their messages from the last day. |

A successful log, warn, kick, or ban increments the trigger count and writes an audit-log entry. A warn that is skipped by the cooldown or a closed DM does not.

The warning DM reads:

```text
**Warning from <server>**
You posted in a channel that is for catching unauthorised bots.
Continued violations may result in a permanent ban.
```

## The log

If a log channel is set, every trigger posts a panel containing:

- User mention, username, and avatar.
- Account age and server join time.
- Roles.
- The triggering message content, truncated to 1,500 characters.
- Attachment names.

The log is sent before the punishment, so it still appears if the punishment fails due to missing permissions.

## The default message

**Default Message** posts the configured warning into the blackwall channel:

```text
### [WARNING] UNAUTHORIZED DATA STREAM DETECTED.
*This channel is actively monitored by automated NetWatch protocols.*
⛔ Do not post messages in this channel ⛔
*Any messages in this node will trigger immediate automated containment actions against your account.*
```

The button is disabled until a blackwall channel is set. The warning image comes from `blackwall.warning_url`; the panel banner comes from `blackwall.image_url`.

## Setup tips

- Create the channel so it is visible and writable by `@everyone`; a honeypot nobody can post in catches nothing.
- Do **not** give it an obvious name like `#bot-honeypot`. Bots and raiders look for traps.
- Whitelist staff roles that might legitimately post there.
- Give the bot **Manage Messages** so it can remove the trigger, and **Kick Members** / **Ban Members** for the matching punishments.
- Test with the **Log** punishment first, then switch to **Ban** once you are happy.
- Remove the channel setting to disable the blackwall without deleting the log channel, roles, and punishment.

## Notes

- Only one blackwall channel per server.
- Administrators always bypass the trap, whitelist or not.
- The bot does not punish itself or other bots.
- The configuration lives in the public `blackwall` table, and punishments are recorded in the public `audit_log` table, so both survive restarts.
- The panel expires after five minutes; run `/blackwall` again to reopen it.

## Related

- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
