Middlewares are called before processing **every** message (doesn't matter was it matched by some regexp or it was a command). Middlewares a just a functions that takes two arguments:

* **message** - Message that will be processed
* **next** - Call this function when middleware finishes it's work. If there was any errors provide it as first argument

You can add as many middlewares as you want. With middleware you can modify message object. For example, if you want to store all received messages in database (I will be using MongoDB with Mongoose here) and put ObjectId of newly created message you can do it like this:

```javascript
// ... Some code ...
const messageSchema = new mongoose.Schema({
    from: Number,
    text: String
});
const messageModel = mongoose.model("message", messageSchema);

bot.use(function(message, next) {
   const newMessage = new messageModel({
      from: message.from.id,
      text: message.text || "<No text>"
   });
   
   newMessage.save(function(err) {
      if (err) {
          return next(err);
      }

      message.message_id_db = newMessage._id;

      next();
   });
});

// now message_id_db is avalible in any command/regexp handler
```