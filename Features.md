# discord-modmail features

This Discord.Js modmail has the following features.

- Ticket __number__,
- Normal __and anonymous__ reply,
- __Block & unblock__ users,
- Put a thread __on hold__,
- __10-seconds__ timeout before deleting channel after ending a thread.
- __Notify the thread author__ when pausing, unpausing and closing a ticket.
- Get the __User ID__
- __Multiple moderator roles!__ If you have more than 1 role (like Mod and Support teams), you can now add all of them in an Array. Learn more [here](https://github.com/Cyanic76/discord-modmail/wiki/Installation).
- __Logs!__ Your bot can now send the following logs to a [specific channel](https://github.com/Cyanic76/discord-modmail/blob/master/config.json#L3).
    - Blocked users
    - Closed tickets
    - Opened tickets
    - Unblocked users

*When blocking or unblocking a user, they will NOT receive any message from the bot.*

## Commands

| Name | Usage | Description |
|-|-|-|
|`areply`|`areply {content}`|Send an anonymous reply to the ticket author, like `Support Team > How can we help you today?`|
|`block`|`block`|Block a user from the modmail|
|`complete`|`complete`|Close and delete a thread|
|`continue`|`continue`|Unpause a thread|
|`id`|`id`|Get the thread author's user ID|
|`pause`|`pause`|Put a ticket on hold. User can not reply to the thread while it's paused|
|`reply`|`reply {content}`|Send a reply to the ticket author, like `Wumpus > How can I help you today?`|
|`unblock`|`unblock {user ID}`|Unblock a user from the modmail [(can be used from anywhere in your server if you have the required role)](https://github.com/Cyanic76/discord-modmail/commit/9a7dd8050db044c9a92d44a0513f68cb377b64d1)|