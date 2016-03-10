Welcome to the express_engineio wiki!

To keep the engine.io to test what format to used buffer.

[bytebuffer.js](https://github.com/dcodeIO/bytebuffer.js)
[bytebuffer API](https://github.com/dcodeIO/bytebuffer.js/wiki/API)

nodejs
```
var ProtoBuf = require("protobufjs");
var ByteBuffer = ProtoBuf.ByteBuffer; // ProtoBuf.js uses and also exposes ByteBuffer.js
var Long = ProtoBuf.Long;  // as well as Long.js (not used in this example)
```


html javascript
```
<script type="text/javascript" src="/long.min.js"></script><!--Load order -->
<script type="text/javascript" src="/bytebuffer.min.js"></script><!--Load order -->
<script type="text/javascript" src="/protobuf.min.js"></script><!--Load order -->
<script type="text/javascript">
// Initialize ProtoBuf.js
var ProtoBuf = dcodeIO.ProtoBuf;
var ByteBuffer = dcodeIO.ByteBuffer;
</script>
```
# ByteBuffer

nodejs/javascript send
```
var ByteBuffer = dcodeIO.ByteBuffer; //javascript

var ProtoBuf = require("protobufjs"); //nodejs
var ByteBuffer = ProtoBuf.ByteBuffer; //nodejs // ProtoBuf.js uses and also exposes ByteBuffer.js

var bb = new ByteBuffer();
bb.writeIString("Hello world!");
bb.flip();
engineio.send(bb.toArrayBuffer());
```
nodejs/javascript receive
```
engineio.on('message', function(data){
    try{
        var source = new ByteBuffer.wrap(data);
        source.flip()
        console.log(source.readIString());
    }catch(error){
        console.log("error :"+error);
    }
});
```
Note read more about the byte buffer to used the function the right way.

# ProtoBuf

example.proto
```
message Message {
    required string text = 1;
}
```

nodejs/javascript send
```
var ProtoBuf = dcodeIO.ProtoBuf; //javascript
var ProtoBuf = require("protobufjs"); //nodejs

var Message = ProtoBuf.loadProtoFile("/example.proto").build("Message");
var msg = new Message('hello world message');
engineio.send(msg.toArrayBuffer());
```

nodejs/javascript receive
```
var Message = ProtoBuf.loadProtoFile("/example.proto").build("Message");
engineio.on('message', function(data){
    try{
        var msg = Message.decode(data);
         console.log("msg:" + msg.text);
    }catch(error){
        console.log("error :"+error);
    }
});

```





