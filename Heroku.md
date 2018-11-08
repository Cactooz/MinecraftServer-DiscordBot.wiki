# How to host the bot using Heroku.com

* Start by doing a branch of my project and change all needed variables such as **IP adress** & **Server Port**.

* The "process.env.BOT_TOKEN" needs to be changed in the __Config Vars__ on [Heroku.com](https://heroku.com) to secure that noone gets your Discord bot's token and therefore can't hack your bot.

* You will need to make a file called **Procfile** and paste `worker: node bot.js` in side of it.

More Comming soon!