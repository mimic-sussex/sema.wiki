The message-oriented subsystem implements a publish-subscribe model with a message protocol. 

The mechanism self-contained components that communicate using


```
  import { PubSub } from '../messaging/pubSub.js';

  let messaging = new PubSub();

  const unsubscribe = audioEngineStatus.subscribe( value => {
    if(value === 'running'){
      audioEngine.init(1);
    }
    else if (value === 'paused'){
      messaging.publish("stop-audio");
    }
	});
  onDestroy(unsubscribe);
```

You can find the implementation of the messaging system in [sema/client/messaging/pubSub.js](https://github.com/mimic-sussex/sema/blob/master/client/messaging/pubSub.js).

