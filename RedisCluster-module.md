This module is based on hiredis and [cpp-hiredis-cluster](https://github.com/shinberg/cpp-hiredis-cluster) libraries and it allows connecting and using a Redis Cluster.  


**Redis.connect**(_array servers_)\
Connects to the redis cluster. 
Redis clusters are made of N master nodes and N slaves nodes. To use the cluster it is sufficient to connect to just one of these nodes. By means of `ASK` and `MOVE` this modules takes care of connecting to all other nodes when commands are requested. When a master node goes down, its slave gets automatically promoted as master and the module automatically updates itself to reflect the new cluster state.  
Because individual nodes can fail and become unaivalable, when calling `RedisCluster.connect` it is advised to provide the full list of servers (masters and slaves), this way in case the first node is down the module will automatically used the other nodes to connect to the cluster.
&nbsp;  
&nbsp;  
