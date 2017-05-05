You can add a command by `cmd` method of `Telega` instance.

**bot.cmd**(**string** name[, **regexp** regexp], **function** handler)

* **name** - Command name, will be use to call it
* **regexp** - Matches command text and puts matched into `matched` property of `message` object
* **handler** - Will be called to process a command with first argument as `message` object

> Command name should not contain spaces.

Example of `/start` command:

```javascript
bot.cmd("/start", function(message) {
   message.send("My test bot");
});
```

Example of command with regexp:

```javascript
bot.cmd("/numbers", /[0-9]/gi, function(message) {
    message.send("Numbers in your text: ", message.matched.join(", "));
});
```

> In multidialogs command should start with `/` if bot has no access to messages.