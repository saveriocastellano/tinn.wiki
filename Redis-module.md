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
- Redis.REPLY_STRING
- Redis.REPLY_ARRAY
- Redis.REPLY_INTEGER
- Redis.REPLY_NIL
- Redis.REPLY_STATUS
- Redis.REPLY_ERROR



 
&nbsp;  
&nbsp;
