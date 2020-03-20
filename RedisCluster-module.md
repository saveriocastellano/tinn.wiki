This module is based on hiredis and [cpp-hiredis-cluster](https://github.com/shinberg/cpp-hiredis-cluster) libraries and it allows connecting and using a Redis Cluster.  
The following features are supported:
- automatic discovery of the cluster topology
- automatic sending of commands to the master node that has right slot corresponding to the key in the command
- deterministic key to hash-slot mapping through hash tags (see [cluster-keyslot](https://redis.io/commands/cluster-keyslot))
- automatic updating of the cluster topology when new masters are addded, slots are moved from one master to another or when a slave is promoted as master

**Redis.connect**(_array servers_)\
Connects to the redis cluster. 
Redis clusters are made of N master nodes and N slaves nodes. To use the cluster it is sufficient to connect to just one of these nodes. By means of `ASK` and `MOVE` this modules takes care of connecting to all other nodes when commands are requested. When a master node goes down, its slave gets automatically promoted as master and the module automatically updates itself to reflect the new cluster state.  
Because individual nodes can fail and become unaivalable, when calling `RedisCluster.connect` it is advised to provide the full list of servers (masters and slaves), this way in case the first node is down the module will automatically used the other nodes to connect to the cluster.  
The code below shows how to initiate a connection to a cluster made of 3 masters and 3 slaves:  
```sh
RedisCluster.connect([
    ["192.168.1.101", 6479],
    ["192.168.1.102", 6379],
    ["192.168.1.103", 6379],
    ["192.168.1.104", 6379],
    ["192.168.1.105", 6379],
    ["192.168.1.106", 6379]
]);
```
&nbsp;  
&nbsp;  
