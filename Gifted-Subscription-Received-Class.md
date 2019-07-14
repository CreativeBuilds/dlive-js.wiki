
# Gifted Subscription Received Class

***
Can be found from listening to messages. When a user claims their gifted sub.
```javascript
const GiftedSubscriptionReceived = require("dlive-js/src/classes/GiftedSubscriptionReceived");
new GiftedSubscriptionReceived(dliveMessageObject, streamerBlockchainusername, permissionObj) // Returns a dlive-js GiftedSubscriptionReceived Obj
```

***
## Properties - Extends [GiftedSubscription](https://github.com/CreativeBuilds/dlive-js/wiki/Gifted-Subscription-Class)
| name | returns | description |
|--|--|--|
| receiver| string | The dliveUsername of the person who claimed the gifted sub |
| gifter | string | The dliveUsername of the person who gifted the sub. |
| timestamp| number | Date in MS |