You can handle actions performed in chats. Avaliable actions:

```javascript
this.ACTIONS = ["new_chat_member", "left_chat_member", "new_chat_title", "new_chat_photo", "group_chat_created", "supergroup_chat_created", "channel_chat_created", "migrate_to_chat_id", "migrate_from_chat_id", "pinned_message"];
```

To add action handler use `action` method of `Telega` instance:

**bot.cmd**(**string** type, **function** handler)

* **type** - Action type
* **handler** - Called when action detected

Example:

```javascript
bot.action("new_chat_member", function(message) {
	message.send("@" + (message.action_data.username || message.action_data.id) + ", Welcome!");
});
```