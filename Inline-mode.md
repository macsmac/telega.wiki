Need to make inline bot? You can process inline queries (not inline callback queries). To set the handler use `inline` method of `Telega` instance.

**bot.inline**(**function** handler)

> To handle inline queries you need to enable inline mode

To answer inline query you need to call `reply` method of `message` object.

**message.reply**(**array** results)

* **results** - Array of InlineQueryResult (see [docs](https://core.telegram.org/bots/api#inlinequeryresult))

See [/examples/inline-mode](https://github.com/RedFoxCode/telega/blob/master/examples/inline-mode.js) for example.