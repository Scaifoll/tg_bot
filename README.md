# Telegram name filter

An aiogram bot that checks the **display name** of new members and message authors against a local, case-insensitive substring list. Matches trigger a ban. Try this in an isolated test group first.

## Setup

Use Python 3.12. Copy [.env.example](.env.example) to `.env`, add your bot token and set `ADMIN_IDS` to a comma-separated list of numeric Telegram IDs. Only these accounts can edit the filter.

```sh
python -m pip install -r requirements.txt
python bot.py
```

Give the bot permission to ban members. The first run creates an empty `banned_nicks.json`. Every group using the same process shares the list. Keep the file out of Git.

| Command | Effect |
| --- | --- |
| `/add example` | Add a substring |
| `/change example sample` | Replace a substring |
| `/del sample` | Remove it |
| `/list` | Inspect current rules |

[Source](bot.py) · [Example configuration](.env.example)
