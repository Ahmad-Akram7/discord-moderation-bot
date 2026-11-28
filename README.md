# Discord Moderation Bot

A small moderation bot built with Python and `discord.py`. It provides prefix commands for banning and kicking members, clearing messages, and filtering a configurable list of words.

This is a basic project suitable for learning and small-server experimentation. Review the permissions and moderation rules before deploying it to a live community.

## Features

- Ban a server member with an optional reason.
- Kick a server member with an optional reason.
- Delete a specified number of recent messages.
- Delete messages containing configured filter terms.
- Replace the filter-term list with the `!setbadwords` command.
- Display the custom command list with `!moderation_help`.

## Requirements

- Python 3.11 or newer.
- A Discord application and bot account.
- The `discord.py` and `python-dotenv` Python packages.

## Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/Ahmad-Akram7/discord-moderation-bot.git
   cd discord-moderation-bot
   ```

2. Install the dependencies:

   ```bash
   python -m pip install discord.py python-dotenv
   ```

3. Create a `.env` file in the project root:

   ```dotenv
   DISCORD_TOKEN=your_bot_token
   ```

   Keep this file private. Do not commit your bot token or share it in screenshots, logs, or issue reports.

4. In the Discord Developer Portal, enable the **Message Content Intent** and **Server Members Intent** for the bot. The code requests both intents.

5. Invite the bot to your server with only the permissions it needs: **Ban Members**, **Kick Members**, **Manage Messages**, and **View Channels / Send Messages**. Its role must be high enough in the server role hierarchy to moderate the intended members.

6. Start the bot:

   ```bash
   python main.py
   ```

## Commands

| Command | Purpose | Example |
|---|---|---|
| `!ban <member> [reason]` | Ban a member | `!ban @Member repeated spam` |
| `!kick <member> [reason]` | Kick a member | `!kick @Member rule violation` |
| `!clear <amount>` | Delete recent messages | `!clear 10` |
| `!setbadwords <word...>` | Replace the in-memory filter list | `!setbadwords term1 term2` |
| `!moderation_help` | Show the custom moderation command list | `!moderation_help` |

The bot also includes the default `discord.py` help command. The custom help command is named `!moderation_help`.

## Current behavior and limitations

- The initial filter list is defined in `main.py`.
- `!setbadwords` replaces the list in memory. Changes are lost when the process restarts.
- Filtering uses substring matching against message text. It is not a full word-boundary, language-aware, or context-aware moderation system.
- The current implementation does not persist moderation settings or maintain an audit database.
- The bot checks the invoking member's permission for the ban, kick, and clear commands. Configure Discord role permissions carefully and test with a non-administrator account.
- The project has not been independently security-audited and should not be treated as a complete trust-and-safety platform.

## Security

- Store `DISCORD_TOKEN` only in a local environment file or a secret manager.
- If a token is exposed, reset it in the Discord Developer Portal immediately.
- Avoid granting the Administrator permission when narrower permissions are sufficient.
- Test moderation behavior in a private server before enabling it in a production community.

## Contributing

Open an issue to describe a bug or proposed change. For code contributions, create a focused branch and submit a pull request with a clear description of the behavior changed and the tests performed.

## License

This repository includes an MIT license. See [LICENSE](LICENSE) for the full text.
