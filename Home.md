Welcome to the express_engineio wiki!

To keep the engine.io to test what format to used buffer.


nodejs
```
var ProtoBuf = require("protobufjs");
var ByteBuffer = ProtoBuf.ByteBuffer; // ProtoBuf.js uses and also exposes ByteBuffer.js
var Long = ProtoBuf.Long;  // as well as Long.js (not used in this example)
```


javascript
```
dcodeIO.ProtoBuf;
dcodeIO.ByteBuffer;
```


# ProtoBuf

example.proto
```
message Message {
    required string text = 1;
}
```

```
var ProtoBuf = dcodeIO.ProtoBuf;
var Message = ProtoBuf.loadProtoFile("/example.proto").build("Message");
var msg = new Message('hello world message');
engineio.send(msg.toArrayBuffer());
```

```
var Message = ProtoBuf.loadProtoFile("/example.proto").build("Message");
engineio.on('message', function(data){
    try{
        var msg = Message.decode(data);
         console.log("msg:" + msg.text);
    }catch(error){
        //console.log("error :"+error);
    }
});

```





