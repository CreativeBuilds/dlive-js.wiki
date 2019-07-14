
# Gifted Subscription Class

***
Can be found from listening to messages.
```javascript
const GiftedSubscription = require("dlive-js/src/classes/GiftedSubscription");
new GiftedSubscription(dliveMessageObject, streamerBlockchainusername, permissionObj) // Returns a dlive-js GiftedSubscription Obj
```

***
## Properties - Extends [Message](https://github.com/CreativeBuilds/dlive-js/wiki/Message-Class)
| name | returns | description |
|--|--|--|
| receiver| string or null | The dliveUsername of the person who was gifted a sub or null if the person gifting, gifted to the channel (sent the sub to a random person)  |
| timestamp| number | Date in MS |