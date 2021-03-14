# How to install discord-modmail

## 1.
[Clone this repo](https://github.com/Cyanic76/discord-modmail/archive/master.zip).

## 2.
[Download and install node](https://nodejs.org/en/download/) and npm.

## 3.
Run the following commands:
- `npm install discord.js`
- `npm install quick.db`

## 4.
Copy the [modmail code](https://github.com/Cyanic76/discord-modmail/blob/master/bot.js#L13) into your bot's main file.

Set custom values for the [config.json](https://github.com/Cyanic76/discord-modmail/blob/master/config.json) file so your bot knows where to send logs, create threads and everything.

If you are facing issues with quick.db or better-sqlite3, see #14.

## 5.
Start your bot with `node bot.js` (replace `bot` by the main bot file name, if it's different from `bot`).