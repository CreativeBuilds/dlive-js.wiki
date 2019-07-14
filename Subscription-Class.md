
# Subscription Class

***
Can be found from listening to messages.
```javascript
const Subscription = require("dlive-js/src/classes/Subscription");
new Subscription(dliveMessageObject, streamerBlockchainusername, permissionObj) // Returns a dlive-js Subscription obj
```

***
## Properties - Extends [Message](https://github.com/CreativeBuilds/dlive-js/wiki/Message-Class)
| name | returns | description |
|--|--|--|
| month| number | Month variable sent from dlive itself, pretty sure this is the amount of months that the user has subbed previously (not 100% sure)  |
| timestamp| number | Date in MS |