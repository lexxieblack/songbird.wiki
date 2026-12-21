> Browse Songbird's user-facing changes by release, without leaving Discord.

- **Category:** ℹ️ Bot
- **Works in:** servers and DMs
- **Visibility:** ephemeral — only you see the panel
- **Source of truth:** the packaged release notes in `src/songbird/data/changelog.md`

## Usage

```text
/changelog
```

No options.

## The panel

- Opens on the newest release, with its version and release date in the subtitle.
- A **Select a version** menu lists the most recent **25** releases; pick one to switch to it.
- Long notes are paginated, with **Previous** and **Next** buttons and a page counter in the subtitle.
- The ❌ button closes the panel. The controls expire after 5 minutes.
- Each release is grouped under headings such as **New**, **Improved**, and **Fixed**.

## How it works

- Notes are written for users: outcomes and behaviour, not commit hashes or internal file names.
- Only you can interact with the panel; other users cannot change the selected version or pages.
- When Songbird starts with a version missing from the packaged changelog, it logs a warning for the operator.

## Tips

- Use `/about` to see the version you are running, then compare it with the top entry in `/changelog`.
- Use `/help` to browse the commands themselves; `/changelog` is the history of what changed.

## Related

- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Support](https://github.com/lexxieblack/songbird/wiki/Support)
