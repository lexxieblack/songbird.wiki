> Check the bot's current gateway latency.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Output:** one short message

## Usage

```text
/ping
```

No options.

## What it shows

```text
🛰️ `84ms`
```

The number is the Discord gateway latency (heartbeat round-trip) in milliseconds, measured from the bot's websocket to Discord.

## Tips

- This measures the bot's connection to Discord, not the model or any API.
- A high number can mean network problems or a busy machine; it does not necessarily mean commands are slow.
- If commands themselves are slow, the cause is more likely a model call or an external API (Wolfram, currency rates).

## Related

- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
