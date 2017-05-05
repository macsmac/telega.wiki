You can create inline query by calling `inline` method of `message` object

**message.inline**(**string** text, **array** data[, **bool* many], **function** handler)

* **text** - Message text
* **data** - Inline markup
* **many** - By default, handler will be called only once. If this argument is true than every click will be processed
* **handler** - Called when someones clicks on button

Inline markup is an array of object with following properties:

* **text** - Button text (displayed in message)
* **data** - Returned in `data` property of `message` in handler
* **raw** - Raw number (lowest - 0)

See [/examples/inline.js](https://github.com/RedFoxCode/telega/blob/master/examples/inline.js) for example.