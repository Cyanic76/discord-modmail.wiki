# Get the modmail up and running.

Clone the repository:
- `git clone https://github.com/Cyanic76/discord-modmail.git`

Then unzip the code where you want to and run the following command to install the required NPM modules:
- `cd discord-modmail && npm install`

Once you're done, don't start the bot yet and set custom values in the [config.json](https://github.com/Cyanic76/discord-modmail/blob/master/config.json) so your bot knows where to send logs, create threads, what permissions to set up and everything.

**The mod role object in the config file is a String.** You have to add the role in the following format: `"ID"`.

Paste your bot's token in the [config.json](https://github.com/Cyanic76/discord-modmail/blob/master/config.json) file as well.

Finally, start your bot with `npm start`.
