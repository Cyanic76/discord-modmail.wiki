# Get the modmail up and running.

First of all, [download the code](https://github.com/Cyanic76/discord-modmail/archive/master.zip), [node and npm](https://nodejs.org/en/download).

Then unzip the code where you want to and run the following command:
- `npm install`

Once you're done, don't start the bot yet and set custom values in the [config.json](https://github.com/Cyanic76/discord-modmail/blob/master/config.json) so your bot knows where to send logs, create threads, what permissions to set up and everything.

**The mod role object in the config file is an Array.** You have to add roles in the following format: `["ID", "ID"]`.

Paste your bot's token in the [process.env](https://github.com/Cyanic76/discord-modmail/blob/master/process.env) file.

**IF YOU'RE A REPL.IT USER, [CLICK HERE](https://github.com/Cyanic76/discord-modmail/wiki/Repl.it-users)!**

If you're hosting the bot on Glitch or by yourself, feel free to remove the `replit.js` file.

Finally, start your bot with `node bot.js` (replace `bot` by the main bot file name, if it's different from `bot`).