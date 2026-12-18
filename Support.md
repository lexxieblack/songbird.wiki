> Songbird is free to use. If you want to help cover the API, database, and hosting costs, `/support` shows the tip links.

- **Category:** ℹ️ Bot
- **Works in:** servers and DMs
- **Output:** an informational panel with link buttons

## Usage

```text
/support
```

No options.

## What it shows

- Songbird's support banner, when the instance has one configured.
- A short message: "**Songbird is free to use.** Tips cover the API, the database, and hosting. Nothing is locked behind a payment."
- One button per configured support link.

When no links are configured, the panel says:

```text
No donation links are configured right now.
```

## Notes

- Tipping is optional, and no feature is locked behind a payment.
- Support links are set by whoever hosts the instance (`bot.support_links`, up to five links). A self-hosted instance may show different links or none.
- The link row also appears in `/help` and `/about` when support links are configured.

## Related

- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
