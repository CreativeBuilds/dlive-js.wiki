
# Message Class

***
Can be found inside of a [message](https://needtoaddalinkhere.com) object
```javascript
const Message = require("dlive-js/src/classes/Message");
new Message(dliveMessageObject, streamerBlockchainusername, permissionObj) // Returns a dlive-js Message Object
```

***
## Properties
| name | returns | description |
|--|--|--|
| id | string | dlive id for the message |
| content | string | A message of what the user said (if user message) or empty (if something like a follow) |
| streamerBlockchainUsername| string | an id of the streamer that cant be changed, and is their "lino username" |
| sender| [User](https://github.com/CreativeBuilds/dlive-js/wiki/User-Class)| returns a dlive-js User object of the user who sent the message |
| roomRole| string | the role of the user who sent the message in the room |
| type| string | the type of Message object, can be **Follow, Message, or Gift** |
| createdAt| timestamp in ms | the current time when the message was received by the client (not really the time the message was actually made) |
***
## Functions
| name | returns | description |
|--|--|--|
| getPermissionObj | Function() -> PermissionObj | returns the permission object that was passed into it on creation |
| reply| Function(message) -> Promise| sends a message back to that channel where the message was received.  |