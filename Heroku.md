# How to host the bot using Heroku.com

* Start by doing a branch of my project and change the **Bot Token**, **IP adress**, **Server Port** & **messages** in the **bot.js** file.

* The "process.env.BOT_TOKEN" needs to be changed in the __Config Vars__ on [Heroku.com](https://heroku.com) to secure that noone gets your Discord bot's token and therefore can hack your bot.

* You will need to make a file called **Procfile** and paste **worker: node bot.js** in side of it

More Comming soon!