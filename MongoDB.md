# MongoDB

:warning: There's no support for mongoDB yet.

## Get your mongoDB URL

Get the URL you use to log your bot in to your mongoDB database. You need to add a new line to `process.env` as follows:

`MONGO=Your mongo connection URL`

## Use the correct file

Use the `bot.js` file that is in the `mongo` folder such as `node mongo/bot.js`. Keep the `process.env` and `config.json` files.