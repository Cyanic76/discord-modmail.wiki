# Errors you can encounter

I just wrote this because users who report issues on Discord are not helping anyone and don't seem to have any GitHub account. Users would usually look at the GitHub Issues to find if their problem has already been solved or to report a new one.

Use `CTRL+F` shortcut to find what you are looking for, or the "Find in page" feature if you're using [Chrome](https://support.google.com/chrome/answer/95440?co=GENIE.Platform%3DAndroid) or [Firefox](https://support.mozilla.org/en-US/kb/how-use-find-page-firefox-android) on Android.

- [Node or npm-related](https://github.com/Cyanic76/discord-modmail/wiki/Errors#node-or-npm-related): Can't install node or a package.
- [Bot-related](https://github.com/Cyanic76/discord-modmail/wiki/Errors#bot-related-problems)
- [Other](https://github.com/Cyanic76/discord-modmail/wiki/Errors#other)
- [User-generated problems](https://github.com/Cyanic76/discord-modmail/wiki/Errors#user-generated-problem): Token errors, discord.js out of date.

## Node or npm related

### Could not locate binding files

Be sure to try starting your bot between every command, in case a solution works.

Open command prompt **with admin rights**, no VS Code or PowerShell, run `npm init`, `npm rebuild quick.db`, `npm rebuild better-sqlite3`. 

In case `quick.db` is having a problem, reinstall it by running `npm uninstall quick.db` and `npm install quick.db`.

Related:
[1](https://support.glitch.com/t/error-could-not-locate-the-bindings-file-using-quick-db/19643/14)
[2](https://duckduckgo.com/?q=npm+quick.db+could+not+locate+binding+files)

### Node can't find Python

Related:
[1](https://github.com/nodejs/node-gyp#installation)
[2](https://duckduckgo.com/?q=Node-gyp+should+be+able+to+find+and+use+Python)
[3](https://stackoverflow.com/questions/41758429/cant-find-python-executable-with-node-gyp-rebuild-when-installing-with-npm)

### `better-sqlite3` or `quick.db` can't be installed

Try **one** of the following:
- Remove `better-sqlite3` and `quick.db` folders from `node_modules` then run `npm install`.
- Run `npm rebuild`.
- Remove the entire `node_modules` folder and run `npm install`.
- Update your node and npm versions.
- Reinstall npm and node.
If nothing works, make sure you ran these commands as admin or root. Else, check the related websites and issues below.

If one command doesn't work, try the next one.

Related:
[1](https://github.com/JoshuaWise/better-sqlite3/blob/master/docs/troubleshooting.md)
[2](https://github.com/lorencerri/quick.db/issues/200)
[3](https://github.com/JoshuaWise/better-sqlite3/issues/397)
[4](https://stackoverflow.com/questions/65859924/cant-get-better-sqlite3-installed-on-my-raspberry-pi)
[5](https://github.com/nodejs/node-gyp#installation)
[#12](https://github.com/Cyanic76/discord-modmail/issues/12)
[#14](https://github.com/Cyanic76/discord-modmail/issues/14)
[#18](https://github.com/Cyanic76/discord-modmail/issues/18)

## Bot-related problems

### A new ticket is created on every single DM

[Glitch](https://glitch.com) users are not affected by this issue.

For users who host their bot on GitHub and Heroku, this error is not recoverable: the `json.sqlite` file is in the **cache**. Your bot's cache gets cleared on every bot restart. *I'll add a JS file that uses mongoDB later.*

Replit users seems to be also affected by this issue. Learn more [here](https://replit.com/talk/ask/Db-has-error/45701) and [there](https://replit.com/talk/ask/quickdb-data-lose-and-JSON-files/111777)

### Bot doesn't delete or create channels

Give Administrator permission to your bot.

Related: [#4](https://github.com/Cyanic76/discord-modmail/issues/4)

## Other

### Can't find replit.js or bot.js

If you're using **REPLIT**, [click here](https://github.com/Cyanic76/discord-modmail/wiki/Repl.it-users).

If not, delete the `replit.js` file.

### Can't read property '...' of null

Click on the related links:

Related:
[#9](https://github.com/Cyanic76/discord-modmail/issues/9)
[#13](https://github.com/Cyanic76/discord-modmail/issues/13)
[#15](https://github.com/Cyanic76/discord-modmail/issues/15)
[#18](https://github.com/Cyanic76/discord-modmail/issues/18) and
[this](https://duckduckgo.com/?t=ffab&q=can%27t+read+property+send+of+undefined+discord.js)

## User-generated problem

### Privileged intent provided is not enabled

Related:
[d.js #5123](https://github.com/discordjs/discord.js/issues/5123)
[#40](https://github.com/Cyanic76/discord-modmail/issues/40)

### Invalid token

Discord's API says your token is invalid and your bot can not start?

Make sure of the following:

- You must put the token in the [process.env](https://github.com/Cyanic76/discord-modmail/blob/master/process.env) file right after `TOKEN=` and in the same line (1).
- The token Discord has given you is the **Bot** token, not the Application token.

You may try to do the following:

- Regenerate the **Bot** token.
- Find the process.env (it has a key symbol on glitch) file and paste the token on the **SAME LINE** as `TOKEN=`. For example: `TOKEN=My super secret token`.
- Find the bot.js file (you can't miss it unless you're blind) and replace `client.login(process.env.TOKEN)` by `client.login("Your token here")` (don't forget to **REPLACE** `Your token here` by your bot's token and **don't delete the double quotes**.
- [Repl.it users click here](https://github.com/Cyanic76/discord-modmail/wiki/Repl.it-users#set-the-token)
- [Create a new Application with a new bot](https://discordapp.com/developers/applications).

Related: [#8](https://github.com/Cyanic76/discord-modmail/issues/8)

### MessageEmbed is not a constructor

The required version for discord.js is [13.1.0](https://github.com/Cyanic76/discord-modmail/blob/master/package.json). You can't run the bot on discord.js 11.x releases.

Related: [#7](https://github.com/Cyanic76/discord-modmail/issues/7)

## Still can't find your issue?

Feel free to [open a new issue](https://github.com/Cyanic76/discord-modmail/issues/new) and report the problem.
