Redis module is based on libhiredis c library.  
This module is NOT thread safe, therefore each worker must establish its own connection to the redis server by calling the `connect` function.  

**Redis.connect**(_string host, integer port_)\
Connects to the redis server. 
&nbsp;  
&nbsp;
This 