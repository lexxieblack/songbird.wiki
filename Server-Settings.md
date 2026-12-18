> Configure Songbird for one server: passive AI replies, NetWatch moderation logs, and roles for new members.

- **Category:** ⚙️ Settings
- **Works in:** servers only
- **Requires:** server **Administrator** permission
- **App type:** server app only
- **Visibility:** ephemeral; only you see the panel

## Usage

```text
/server-settings
```

No options. The panel opens on **Overview** with a select for **Overview**, **AI**, **NetWatch**, and **Roles**.

Running it outside a server replies "This command can only be used in a server." Someone without Administrator gets "You do not have permission to use this command."

## Overview

The overview summarises the current configuration, including:

- Whether @mention and reply responses are on.
- The member, message, and voice log channels.
- How many ignored channels are configured.
- How many auto-roles are set and whether role keeping is on.

Blackwall is configured separately with `/blackwall`.

## AI

| Setting | What it does |
|---|---|
| **Mentions** | Respond when someone @mentions Songbird |
| **Replies** | Respond when someone replies to one of Songbird's messages, without needing an @mention |

These settings only affect passive guild chat. DMs and slash commands are unaffected.

## NetWatch

NetWatch posts moderation logs to the channels you choose.

| Log | Events |
|---|---|
| **Member log** | Joins, leaves, and bans. Leave and ban entries include the member's roles |
| **Message log** | Deleted and edited messages. Bot messages and webhooks are ignored |
| **Voice log** | Voice joins, leaves, and moves |

Each log is off until a channel is selected, so NetWatch is silent by default. Clearing the channel turns that log off. Logs are posted as embeds and are **not** stored in Songbird's database.

Log channels need **View Channel**, **Send Messages**, **Embed Links**, and **Attach Files**.

### Ignored channels

Each log can ignore up to **25** channels. Events from an ignored channel are not logged. For message logs, a thread inherits its parent channel's ignore entry.

Ignored voice channels are chosen from voice and stage channels; the other log selectors accept text channels and threads.

## Roles

### Auto-roles

Auto-roles are granted to humans who join the server **after** the configuration is saved. Up to **25** roles can be selected.

A role must sit below Songbird's highest role. Songbird cannot assign `@everyone`, managed roles, or roles above its own. The panel warns when a saved role can no longer be assigned:

```text
⚠️ Songbird cannot assign these roles: ...
```

Assigning roles requires **Manage Roles**:

```text
I need the Manage Roles permission to assign auto-roles. Grant it and try again.
```

### Keep roles

**Keep roles** stores a member's roles when they leave and restores them when they rejoin. Snapshots are kept for **30 days**.

Turning it off asks for confirmation, because it permanently deletes the stored snapshots for the server:

```text
### Turn off role keeping?
This permanently deletes 12 stored role snapshots for this server.
```

If the snapshots cannot be deleted, Role keeping is off but the panel says so; the setting itself still changes.

## Tips

- Set the log channels first; a log with no channel stays silent.
- Use ignored channels to keep noisy or private channels out of logs.
- Test auto-roles with a test account before relying on them.
- Both the role hierarchy and the bot's permissions matter; a correct selection still fails if the role sits too high.

## Related

- [Blackwall](https://github.com/lexxieblack/songbird/wiki/Blackwall)
- [Games](https://github.com/lexxieblack/songbird/wiki/Games)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
