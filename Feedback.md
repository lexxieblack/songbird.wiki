> Send a private message to Songbird's owner — bugs, ideas, or anything else that does not belong in a public channel.

- **Category:** ℹ️ Bot
- **Works in:** servers and DMs
- **Opens:** a modal
- **Limit:** 4,000 characters
- **Confirmation:** ephemeral

## Usage

```text
/feedback
```

No options. The modal asks for a single message.

## Where it goes

- Feedback is delivered to the configured feedback **forum channel** (`bot.feedback_channel_id`).
- The first time you send feedback, Songbird creates a forum thread named **Feedback from *username***. Later feedback from the same user is posted into the same thread, so the conversation stays together.
- Each thread starts with a line mentioning you; the feedback messages themselves are sent with mentions suppressed.

If feedback is not configured on the instance, the command replies "Feedback is disabled."

## What makes good feedback

- **Bugs:** what you did, what you expected, what actually happened. Include the command and any error text.
- **Feature requests:** the problem you are trying to solve, not just the feature name.
- **Abuse or safety concerns:** server name, user IDs, and timestamps help.

## Notes

- Feedback is tied to your Discord account so follow-up can continue in the same thread.
- The bot answers ephemerally: "Feedback sent successfully!" or an error if the thread could not be created or written to.
- The feedback channel must be a **forum** channel. If an operator points it at a text channel, the command reports that the feedback channel is not set up properly.

## Tips

- For public, trackable bugs, the GitHub issues page is often better than a one-off message.
- Do not include passwords, tokens, or other secrets in feedback.

## Related

- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Issues](https://github.com/lexxieblack/songbird/issues)
