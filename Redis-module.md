Redis module is based on libhiredis c library.  
This module is NOT thread safe, therefore each worker must establish its own connection to the redis server by calling the `connect` function.  

**Redis.connect**(_string host, integer port_)\
Connects to the redis server. 
&nbsp;  
&nbsp;  
**Redis.close**()\
Closes the connection to the redis server. 
&nbsp;  
&nbsp;  
**Redis.command**(_string command_)\
Executes the specified redis commands and returns a reply object. The returned object has a `type` property that represents the type of reply returned by redis. The possible values for `type` are represented by the following constants:  
- Redis.REPLY_STRING: String reply. In this case the reply object has a `string` property that carries the returned string value
- Redis.REPLY_ARRAY: Array reply. In this case the reply object has a `elements` property that carries the returned array. Each item in the `elements` array is an object that has the same structure as the parent reply object (e.g. if an array of strings is returned then each item in the array is an object with two properties: `type` set to Redis.REPLY_STRING and `string` set to the value of the element) 
- Redis.REPLY_INTEGER: Intger reply. In this case the reply object has a `integer` property that carries the returned integer value
- Redis.REPLY_NIL
- Redis.REPLY_STATUS
- Redis.REPLY_ERROR  

&nbsp;  
&nbsp;  
**Redis.commandArgv**(_array command_)\
Similar to `Redis.command` but in this case the command specified as an array of strings.  
This function takes care of encoding every string in the given command in the proper way according to the Redis protocol so that if the string contains spaces then the spaces are not treated as separators of Redis command attributes.  
This allows setting keys whose value contains one or more spaces without risking that part of the value are interpreted as command attributes.
```sh

function storeObjectWithTTL(obj, key, ttl) {
    var res = Redis.commandArgv(['set', key, JSON.stringify(obj), 'EX', ''+ttl]);
    return (res.type == redis.REPLY_STATUS && res.string == 'OK');
}

var myFriend = {
     id: 1,
     age: 20,
     name: 'Jorge Newman'
};

storeObjectWithTTL(myFriend, 'friend:'+myFriend.id, 60);

```
&nbsp;  
&nbsp;  


