> Control the memory behind `/chat`: wipe it, remove the last message, or teach Songbird something about you.

- **Category:** 🤖 AI
- **Works in:** servers and DMs
- **Affects:** your **private** conversation only
- **Buttons:** only the person who ran the command can use them

## Usage

```text
/manage
```

No options. The command opens a management panel with three actions.

## The panel

### Reset Conversation

Deletes your entire private conversation history after a confirmation prompt. The success panel reports how many messages were deleted.

### Delete Last Message

Removes the newest stored message in your private conversation — it may be your message or Songbird's reply. Useful when a single exchange went wrong and you do not want to lose everything else.

### Edit User Info

Opens a modal where you can store up to **1,000 characters** of information about yourself. That text is appended to the system prompt as:

> Information provided by the user: *your text*

It is saved until you change it. The modal pre-fills your existing text if you already saved something.

## What it does not touch

- The **per-server conversation** used by @mentions. That history is separate and has no management command.
- The AI's own persona or system prompt.
- Any data in other servers.

## Tips

- Reset before starting a new topic if old context keeps leaking into answers.
- `Edit User Info` is the supported way to give Songbird stable facts (preferred name, timezone, preferences).
- Deletions are permanent — there is no undo.
- Export the history first with `/export` if you might want it later.

## Related

- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Export](https://github.com/lexxieblack/songbird/wiki/Export)
