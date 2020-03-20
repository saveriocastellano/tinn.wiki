This module allows to connect and use a [SSDB](http://ssdb.io) server, or a SSDB cluster.  
By design the module is NOT thread safe, therefore each worker must establish its own connection to the SSDB server or cluster by calling the `connect` function.  

**SSDB.connect**(_array servers_)\
&nbsp;
&nbsp;
```sh
SSDB.connect([
      [["192.168.0.101", 8888], ["192.168.0.102", 8888]]
      [["192.168.0.103", 8888], ["192.168.0.104", 8888]]
      [["192.168.0.105", 8888], ["192.168.0.106", 8888]]
      [["192.168.0.107", 8888], ["192.168.0.108", 8888]]
]);
```

**SSDB.pipelinedCommands**(_array commands_)\
x
```sh
var commands = [
      ["set", "key1", "value1"],
      ["set", "key2", "value2"],
      ["set", "key3", "value3"],
      ["set", "key4", "value4"],
      ["set", "key5", "value5"],
];

SSDB.pipelinedCommands(commands);
```

**SSDB.request**(_array command_)\
&nbsp;  
&nbsp;  
**SSDB.nodeRequest**(_integer id, array command_)\
&nbsp;  
&nbsp;  
**SSDB.nodeId**(_string key_)\
Returns the ID (index) of the node in charge for `key`.
&nbsp;  
&nbsp;  
**SSDB.nodeForId**(_integer id_)\
Returns the node (object with host and port) of the requested node.
&nbsp;  
&nbsp;  




