Message object contains all basic Telegram properties and has following methods:

* **send**(**string** text) - Send message to current chat
* **lines**() - You can provide many arguments or an array as a first argument
* [[inline|Inline-queries]](**string** text, **array** data[, **bool** many], **function** handler) - Create inline query
* [[answer|Answers]](**function** handler) - Wait for user to write something

And this properties:
* **args** - Arguments of command
* **search** - Args joined 
* **method** - Command name
* **struct** - Message structure (just message splitted by spaces)