The TINN shell and interpreter exports the following symbols to the javascript context: 

* os: object that provides functionalities to interact with the OS (writing and reading files, executing commands, etc)
* path: cross platform path manipulation functions
* require: function to load javascript modules
* process: object that provides information regarding the current running process

## List of functions in `os` ##
**OS.exec**(_array command, [bool close]_)\
Executes the command whose arguments are specified in the array and returns the resulting output and exit code.   
The `command` array must contains the full path of the command and all arguments that must be passed to it.  
 When the optional argument `close` is provided and set to `true`, this call immediately returns after executing the command, without reading the output.  
The return value is an `object` with two attributes: 
- `result`: an integer whose value is the exit status of the command(`0` when the command is successful and `1` when the command failed to execute)  
- `output`: the command output as a string. This attribute is only present if the `close` argument is not set to true  
The following examples executes `grep nginx` to get the PID of the nginx process:
```sh
var pid = OS.exec(["/usr/bin/pgrep", "nginx"]).output;
```  
&nbsp;  
**OS.filesize**(_string path_)\
Returns the size of the file in bytes or `-1` is the file is not found.
&nbsp;  
&nbsp;  
**OS.lastModifiedTime**(_string path_)\
Returns the last modified time of the file specified by `path` as a UNIX timestamp.
&nbsp;  
&nbsp;  
**OS.unlink**(_string path_)\
Removes the file specified in `path`. Returns `0` on success and `-1` on failure.
&nbsp;  
&nbsp;  
**OS.mkdir**(_string path_)\
Creates the directory specified in `path` or returns `-1` on failures.
&nbsp;  
&nbsp;  
**OS.rmdir**(_string path_)\
Removes the directory specified in `path`. Returns `0` on success and `-1` on failure.
&nbsp;  
&nbsp;  
**OS.mkpath**(_string path_)\
Creates the directory three specified in `path`. Returns `0` on success and `-1` on failure.
&nbsp;  
&nbsp;  
**OS.listDir**(_string path, [string ext]_)\
Returns an array with all files in the directory specified in `path`. If `ext` is given then only the files ending with `ext` are returned.
&nbsp;  
&nbsp;  
**OS.isFileAndReadable**(_string path_)\
Returns `true` is the file specified in `path` exists and is readable (`path` exists and it is a file).
&nbsp;  
&nbsp;  
**OS.isDirAndReadable**(_string path_)\
Returns `true` is the directory scpecified `path` exists and is readable (`path` exists and it is a directory).
&nbsp;
&nbsp;  
**OS.readFile**(_string path_)\
Returns the file specified in `path` and returns its content in a string.
&nbsp;  
&nbsp;  
**OS.writeFile**(_string path, string content_)\
Writes `content` into the file specified in `path`.
&nbsp;  
&nbsp;  
**OS.fopen**(_string path, string mode_)\
Opens the file specified in `path` with the requested access `mode`. The access mode accepts the same flags as the C fopen function ('r' for reading, 'w' for writing, 'r+' for read and write, etc.).\
Returns an `integer` that represents the file descriptor.  
The following examples shows how to open a file for read and write:  
```sh
var fd = OS.fopen("file.txt", "r+");
```
&nbsp;  
**OS.fseek**(_integer fd, integer offset_)\
Sets the internal write/read cursor of the file descriptor identified by `fd` to the specified `offset`.  
After executing `seek` all subsequent read/write operations are relative to the `offset` that was set.  
&nbsp;  
&nbsp;  
**OS.writeBytes**(_integer fd, array bytes_)\
Write `bytes` to the file descriptor identified by `fd`.  
The following example shows how to open a binary file for writing and writing an array of bytes to it:  
```sh
var fd = OS.fopen("file.txt", "wb");
OS.writeBytes(fd, [5, 10, 20]);
```   
&nbsp;  
**OS.readBytes**(_integer fd, integer count_)\
Reads `count` bytes from the file descriptor identified by `fd` and returns them in an array.  
Depending on the current offset, the size of the file and the value of `count` the number of bytes returned in the array might be lower than the requested count if the end of the file is reached.
&nbsp;  
&nbsp;  
**OS.writeString**(_integer fd, string text_)\
Writes `text` to the file descriptor identified by `fd`.  
&nbsp;  
&nbsp;  
**OS.readString**(_integer fd, integer count_)\
Reads a string of length `count` from the file descriptor identified by `fd`.  
Depending on the current offset, the size of the file and the value of `count` the length of the string returned might be lower than the requested count if the end of the file is reached. 
&nbsp;  
&nbsp;  
**OS.fclose**(_integer fd_)\
Closes the file identified by the file descriptor `fd`.   
&nbsp;  
&nbsp;  
**OS.cwd**()\
Returns the current-working-directory.
&nbsp;  
&nbsp;  
**OS.gethostname**()\
Returns the hostname of the current machine.
&nbsp;  
&nbsp;  
**OS.sleep**(_integer milliseconds_)\
Pauses the execution of the current worker for the requested amount of milliseconds.
&nbsp;  
&nbsp;  
**OS.getEnv**(_string name, string defaultValue_)\
Gets the value of the environment variable identified by `name` and returns its value as a string.  
If `defaultValue` is provided then when no such variable is found `defaultValue` is returned. 
&nbsp;  
&nbsp;  
**OS.setEnv**(_string name, string value_)\
Sets the value of the environment variable identified by `name`. 
&nbsp;  
&nbsp;  


