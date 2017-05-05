In this tutorial we will create a simple bot that can do math. To start we need to create a new directory. Let's name it `mathbot`. The structure should be like this:

```
mathbot
|- node_modules
|- commands
   |- calc.js
|- config.json
|- index.js
```

After we created a directory and files we need to install needed packages. It will be `mathjs` for doing math and `telega` for interacting with Telegram. We will install them using npm:

```sh
npm i mathjs telega
```

Now we will edit our files:

```json
// config.json
{
    "commands": ["/calc"],
    "path": "./commands",
    "token": "<your token>"
}
```

```javascript
// index.js
const config = require("./config");

const Telega = require("telega");
const bot = new Telega(config.token);

// Loading commands

config.commands.forEach(function(command) {
   bot.cmd(command, require(config.path + command));
});

bot.start();
```

```javascript
// commands/calc.js
const mathjs = require("mathjs");

module.exports = function(message) {
    var result;

    try {
        result = mathjs.eval(message.search);
    } catch (e) {
        result = "Error!\n" + e.name + ": " + e.message;
    }

    message.send(result);
}
```

That's it! Now go into dialog with your bot and try it! For example: `/calc 2+2` or `/calc 10 minutes in seconds`. Also it works in multidialogs `/calc@mathbot 2+2`