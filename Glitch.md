# How to host the bot using Glitch.com

### **THIS IS OLD AND DEPRECATED, FOLLOW THIS [HOSTING GUIDE](https://anidiots.guide/hosting) BY *An Idiot's Guide* INSTEAD.**

* First of all make an account on [Glitch](glitch.com), using GitHub.
* Then click on **New Project** and then on **hello-express** (simple node app).
* Go up to the right of your screen and click on the profile icon. Disable the option **Refresh App on Changes**.
* Remove the files: **public/client.js**, **public/style.css**, **views/index.html** (and README.md).
* Now remove everything inside of both **package.json** and **server.js**.
* And add the code code from my **[package.json](https://github.com/TheCactusMonkey/MinecraftServer-DiscordBot/blob/master/package.json)** into the **package.json** on Glitch.com
* Then put this code into **server.js**:
```
const http = require('http');
const express = require('express');
const app = express();

app.get("/", (request, response) => {
 console.log(Date.now() + " Just got pinged!");
 response.sendStatus(200);
});

app.listen(process.env.PORT);
setInterval(() => {
 http.get(`http://${process.env.PROJECT_DOMAIN}.glitch.me/`);
}, 280000);
```
* After that is done, make a new file called **watch.json** and paste the following code inside of the file.
```
{
"install": {
 "include": [
   "^package\\.json$",
   "^\\.env$"
 ]
},
"restart": {
 "exclude": [
   "^public/",
   "^dist/"
 ],
 "include": [
   "\\.js$",
   "\\.json"
 ]
},
"throttle": 600000
}
```
*This does so the bot will only be updated once per 10 minutes, due to that if your Discord Bot gets pinged 1000+ times per hour then it will change it's token. It should also keep your bot online and force it to not sleep after 5 minutes of inactivity, but this is quite sketchy and may not work all the time.*

* Now, make a new file called **bot.js** and add everything from the **[bot.js](https://github.com/TheCactusMonkey/MinecraftServer-DiscordBot/blob/master/bot.js)** file in this repository.

### That should be it, now you just need to configure your **Discord bot token**, **Minecraft server IP**, **Minecraft server port** (and messages if you feel to do that).

## If you want to be extra safe then follow these last steps.

* Go into your **.env** file. That looks like this ![.env file](https://i.imgur.com/fwED4kn.png?1) and remove everything inside of it.
* Then add this into that file instead.
```
BOT_TOKEN=abc123 //change to your Discord bot token
SERVER_IP=mcserver.net //change to your Minecraft server IP
SERVER_PORT=25565 //change to your Minecraft server port
```
* After you have done that then you will need to go into your **bot.js** file and change the Token, IP and Port to this:

```
client.login(process.env.BOT_TOKEN);
```
```
var mcIP = (process.env.SERVER_IP);
```
```
var mcPort = (process.env.SERVER_PORT);
```
This does so it's only you that can see the Bot Token, Server IP and Port.

### Make your project private

* To make it even safer, go up to the left of your screen and click at the **Project Options**.
* In there you should see a lock that looks something like this ![lock](https://i.imgur.com/MtiEHlC.png). Click on that so it locks, like this ![locked](https://i.imgur.com/HamDEEC.png).

Done, now only you will be able to view the project, except if you invite anyone else to help you.
