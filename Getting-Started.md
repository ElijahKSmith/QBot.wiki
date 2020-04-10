This bot is currently only available if you self-host it, meaning that there is no public bot that you can invite to your server and you must make your own. Worry not, follow these instructions and you will have your very own bot!
 1. [Install Python](https://www.python.org/downloads/). Python 3.5.3 or higher is the required, 3.6.9 or higher is recommended. Windows and macOS users can use the installer available directly on the downloads page, but GNU/Linux users should refer to their appropriate package managers for installation.
 - If you're using Python for something other than this bot, it is recommended that you create a [virtual environment](https://docs.python.org/3/library/venv.html) inside of the project folder instead of using the global environment to prevent conflict with any other projects.
2. Install the required libraries using `python3 -m pip install -U discord.py requests`.
3. [Create and invite your Discord bot](https://discordpy.readthedocs.io/en/latest/discord.html). Replace the `your-token-here` text with your bot token in the config on the "bot-token" line.
4. Head over to the [Riot Developer Portal](https://developer.riotgames.com/), log in, and go to your dashboard. Select "Register Product" and fill out the registration form to create a personal API key. Once you have your API key, replace the `your-api-key-here` text with your API token in the config on the "riot-api-key" line.
5. Set your region and prefix in the remaining fields of the config if you want them to be different than the defaults.
- Currently supported regions: `['br', 'eun', 'euw', 'jp', 'kr', 'lan', 'las', 'na', 'oce', 'tr', 'ru']`
6. Run the bot with `python3 main.py`. If you see Brand's champion selection quote in the console, you're good to go!

If you have any issues with the bot after following these instructions then please [join the Discord server](https://discord.gg/g6nr4yu) for support! Please do not use the GitHub issue system for support queries.