This module wraps LevelDB database library. You can use it to implement local data storage in your app.

**LevelDB.open**(_string dbPath, object flags_)\
Opens a LevelDB database on the specified directory. If the directory does not exist it is created.  
Returns an integer whose value is the handle that must be used to do get/put/delete operations on the database.  
Every LevelDB database can only be opened by one single process at a time. 
LevelDB library is thread-safe. Therefore you may generally want to open the database(s) in the main thread and then share the database handle(s) across every thread. 
&nbsp;  
&nbsp; 