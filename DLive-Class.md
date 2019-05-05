
# DLive Class

***
```javascript
const DLive = require("dlive-js");
new DLive ({authKey, ?blockchainPrivKey}) // Returns a dlive-js Channel Object
```

***
## Properties
| name | returns | description |
|--|--|--|
| authKey | string | the authKey that is passed in on initiation |
| ?blockchainPrivKey| string | The wallet key for your account that you want to send lino from **Not needed if you don't want to send Lino** |
| permissionObj| PermissionObj | contains authKey and blockchainPrivKey if you passed it in on initiation |
| sender| string | the blockchainUsername of the account you want to send lino with. |
***
## Functions
| name | returns | description |
|--|--|--|
| listenToChat | Function() -> BehaviorSubject(messages)| returns rxjs behaviorsubject that when subscribed to will give you all the messages to a channel as they come in and will automatically reconnect upon disconnecting with dlive. |
| getChannel | Function() -> [Channel](https://github.com/CreativeBuilds/dlive-js/wiki/Channel-Class) | returns dlive-js Channel object |