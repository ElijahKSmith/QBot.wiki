#### Q: Why am I getting error code XXX when using commands?
A: Please see the list below for explanation on why certain error codes are occurring.
* 403: The API key in the config is either expired or invalid.
* 404: The summoner that the bot tried to look up was not found in the current region.
* 429: You have exceeded the rate limit for your API key (20/1s or 100/2m for personal keys) and must wait for it to refresh.
* All other 400 codes: The bot is performing an action improperly, if this persists create an [issue](https://github.com/ElijahKSmith/QBot/issues/new).
* 500 codes: There is currently an issue with the Riot API or your connection to the API, try again later.