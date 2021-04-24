# How to host the bot using Heroku.com

### **THIS IS OLD AND DEPRECATED, FOLLOW THIS [HOSTING GUIDE](https://anidiots.guide/hosting) BY *An Idiot's Guide* INSTEAD.**

* Start by doing a branch of my project and change all needed variables such as **IP address** & **Server Port**.

* The "process.env.BOT_TOKEN" needs to be changed in the __Config Vars__ on [Heroku.com](https://heroku.com) to secure that no one gets your Discord bot's token and therefore can't hack your bot.

* You will need to make a file called **Procfile** and paste `worker: node bot.js` inside of it.

More Comming soon!