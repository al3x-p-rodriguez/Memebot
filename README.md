# Discord Meme Bot

A lightweight Discord bot built with Python and `discord.py` that fetches and posts random memes on demand using the [Meme API](https://meme-api.com/).

## Features

* Responds to the `$meme` command in any channel the bot has access to.
* Fetches random memes dynamically from `https://meme-api.com/gimme`.
* Ignores its own messages to prevent infinite loops.

## Prerequisites

* **Python 3.8+**
* A **Discord Bot Token** from the [Discord Developer Portal](https://discord.com/developers/applications)
* **Message Content Intent** enabled in your bot's settings under *Bot > Privileged Gateway Intents*

## Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>

```

2. **Install the required dependencies:**
```bash
pip install discord.py requests

```



## Configuration

Open the main Python file and replace the placeholder string in `client.run(...)` with your own Discord bot token:

```python
client.run('YOUR_DISCORD_BOT_TOKEN')

```

> **Note:** Never commit your real bot token to a public repository. Consider loading it from an environment variable instead.

## Usage

Run the bot from your terminal:

```bash
python bot.py

```

*(Replace `bot.py` with your actual filename.)*

Once running, the terminal will print:

```text
Logged on as <YourBotName>!

```

### Commands

| Command | Description |
| --- | --- |
| `$meme` | Fetches a random meme image URL and posts it in the current channel. |

## Credits

* Powered by [discord.py](https://github.com/Rapptz/discord.py)
* Memes served via [Meme_Api](https://github.com/D3vd/Meme_Api)

```

<FollowUp label="Want me to update your script to load the token safely from a .env file?" query="Update my Discord meme bot script to load the bot token from a .env file using python-dotenv, and give me a matching .gitignore."/>

```
