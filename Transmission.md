> One five-letter word per UTC day, six guesses. The daily transmission is a private Wordle-style puzzle with a streak bonus.

- **Category:** 🎮 Games
- **Works in:** servers and DMs
- **Board:** private and ephemeral
- **Limit:** six guesses per UTC day (`games.daily_max_guesses`)
- **Reward:** `min(25 × streak, 250)` eddies, separate from the daily claim

## Usage

```text
/transmission
```

No options. The command opens today's board, or rebuilds it from the guesses already stored.

The same board also opens from the **Daily** button in `/games hub` and from the **Play** button on the public daily post.

## The board

The board has three parts:

- Rows of coloured squares, one row per submitted guess.
- The current guess in progress.
- A letter keyboard with **Enter**, **⌫**, and a delete button.

Type five letters with the keyboard, then press **Enter**. **⌫** removes the last letter. A dismissed board can be reopened with `/transmission` without losing progress.

## Colours

| Colour | Meaning |
|---|---|
| 🟩 Green | The right letter in the right place |
| 🟨 Yellow | The letter is in the word, but somewhere else |
| ⬜ Grey | The letter is not in the word |

Scoring is two-pass, so duplicate letters are handled correctly: a letter is only marked yellow if there is still an unmatched copy in the answer.

## Winning and streaks

- Solve the word within six guesses to keep your streak and earn the streak bonus.
- A miss reveals the answer and resets the streak.
- The streak bonus grows by 25 eddies per day, capped at 250.
- `/games claim` and the transmission bonus are separate; claim once, then play the puzzle.

## The daily post

Server admins can pick a channel in `/games settings`. Songbird posts one message there after each UTC reset with a **Play** button that opens a private board and a **How to play** button.

The answer served on a date is stored in PostgreSQL, so changing the answer list later never rewrites a day that has already been played.

## Stats and leaderboards

`/games stats` shows your current streak and total solved count. `/games leaderboard game:transmission` ranks players by streak and solved count, globally or within the server.

## Errors

| Situation | Reply |
|---|---|
| Already finished today | "Today's transmission is already finished." |
| Guess is not five letters | "Enter a five-letter word." |
| Guess is not in the allowed list | "That word is not in the allowed list." |
| Games disabled on the instance | "Games are currently disabled." |
| Daily leaderboard when disabled | "The daily transmission is currently disabled." |

## Configuration

| Key | Default | Meaning |
|---|---|---|
| `games.daily_max_guesses` | `6` | Guesses per day |
| `games.streak_bonus` | `25` | Eddies per day of streak |
| `games.streak_bonus_cap` | `250` | Maximum bonus |
| `games.answer_list` | `answers.txt` | Possible answers |
| `games.allowed_list` | `allowed.txt` | Accepted guesses |

## Tips

- The board is private, so it never spoils the channel.
- Play before the UTC reset; the puzzle changes at midnight UTC.
- If you dismiss the board, run `/transmission` again rather than guessing from memory.
- The daily post is optional, and turning it off does not disable the command.

## Related

- [Games](https://github.com/lexxieblack/songbird/wiki/Games)
- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
