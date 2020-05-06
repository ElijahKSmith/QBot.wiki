### Verification

These commands are for guild members to complete initial registration or re-register a different account.

#### Register

```
register [summoner]
```

Begin the verification process by binding the Summoner `summoner` to the Discord user who called this command. The account is bound so other users may not bind/verify it, but it is not verified so the user may not queue. Fails if the command is invoked outside of the guild, the user has DMs from the bot disabled, or the user already has a Summoner bound/verified. Only one Summoner may be bound per Discord user and a Summoner may be bound to only one Discord user.

#### Done

```
done
```

Confirm that the Summoner which was bound using `register` has been successfully verified using the third-party verification code given by the bot. Fails if used outside of DMs with the bot, the user has DMs from the bot disabled, or the user does not currently have a Summoner pending verification.

#### Stop

```
stop
```

Stops the verification process and removes the account binding from the user. Fails if used outside of DMs with the bot or the user does not currently have a Summoner pending verification.

#### Unbind

```
unbind
```

Unbinds the currently verified Summoner of the user. Fails if used in DMs, the user is not verified, or the user is currently in queue.

#### Refresh

```
refresh
```

Refreshes the information of the currently verified Summoner of the user. Fails if used in DMs, the user is not verified, or the user is currently in queue.

### Queue

These commands are only available to users who have already completed the initial verification process.

#### Q

```
q
```

Queues the user up for matchmaking using their currently verified Summoner and highest rank from ranked queues. Fails if used in DMs, the user is not verified, or is already in queue.

#### DQ

```
dq
```

Dequeues the user from matchmaking. Fails if used in DMs, the user is not verified, or is not in queue.

### Admin

These commands are only available to queue administrators. These commands control the queue itself as well as punishments for players. There are currently no available administrator commands.

### Owner

These commands are only available to the bot/guild owner. These commands are primarily used for promoting other users to administrators or debugging.

### Misc

Miscellaneous commands that have no grouping within the parameters of above groups.

#### Ping

```
ping
```

Returns the bot's ping to the Discord API.

#### Echo

```
echo [arg]
```

Returns whatever content that was present in `arg`.
