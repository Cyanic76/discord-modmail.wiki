# Features

- Ticket number,
- Anonymous reply,
- Block users,
- Put a thread on hold,
- 10-seconds timeout before deleting a thread's channel,
- Notify the author when pausing and unpausing a thread,
- Display the thread author's User ID,
- Logs (blocked, unblocked users, closed and opened tickets) ([Set your channel](https://github.com/Cyanic76/discord-modmail/blob/master/config.json#L3)).
- [**NEW**] Add multiple roles in a single array ([Learn more](https://github.com/Cyanic76/discord-modmail/wiki/Installation)).

## Beta

- [**BETA**] Show a thread's participants in "Ticket closed" logs.

## Coming soon

- [Learn more](https://github.com/Cyanic76/discord-modmail/wiki/Planned-features) about planned features.

## Commands

| Name | Ushttps://github.com/Cyanic76/discord-modmail/blob/master/config.json#L3age | Description |
|-|-|-|
|`areply`|`areply {content}`|Send an anonymous reply to the ticket author, like `Support Team > How can we help you today?`|
|`block`|`block`|Block a user from the modmail|
|`complete`|`complete`|Close and delete a thread|
|`continue`|`continue`|Unpause a thread|
|`id`|`id`|Get the thread author's user ID|
|`pause`|`pause`|Put a ticket on hold. User can not reply to the thread while it's paused|
|`reply`|`reply {content}`|Send a reply to the ticket author, like `Wumpus > How can I help you today?`|
|`unblock`|`unblock {user ID}`|Unblock a user from the modmail [(can be used from anywhere in your server if you have the required role)](https://github.com/Cyanic76/discord-modmail/commit/9a7dd8050db044c9a92d44a0513f68cb377b64d1)|