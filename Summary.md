> Turn a wall of text into a short summary.

- **Category:** 🤖 AI
- **Works in:** servers and DMs
- **History:** none — the text and summary are not stored
- **Output:** truncated to Discord's 2,000-character message limit

## Usage

```text
/summary text:<the text to summarise>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `text` | string | no* | The text to summarise |

\* The option is marked optional in Discord, but the command needs text to do anything. Running it without text produces no reply.

## How it works

- The text is sent to the model with the dedicated summary prompt (`llm.summary_system_prompt`), which asks for a concise, neutral summary with no added opinion.
- It is a single model call: nothing is read from or written to a conversation.
- The summary is capped at 2,000 characters; longer model output is truncated.
- The model has Google Search grounding available, so it may use search for context.
- Songbird does **not** fetch the contents of a URL itself. If you paste a link, the summary is based on the text you provide plus whatever the model can find through search.

## Examples

- `/summary text:Paste a long article or meeting transcript here...`
- `/summary text:Three engineers walk into a server room. The first says...`

## Tips

- Summarise a specific section rather than a whole article if you want a tighter result.
- For questions about the text, use `/quickchat` instead.
- If you need the summary kept for later, copy it into a note — there is no history for this command.

## Related

- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
