**OS.filesize**(_string path_)\
Returns the size of the file in bytes or `-1` is the file is not found.
&nbsp;  
&nbsp;  
**OS.cwd**()\
Returns the current-working-directory.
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
&nbsp;  
**OS.writeBytes**(_integer fd, array bytes_)\
Writes `bytes` to the file descriptor identified by `fd`.  
The following example shows how to open a binary file for writing and writing an array of bytes to it:  
```sh
var fd = OS.fopen("file.txt", "wb");
OS.writeBytes(fd, [5, 10, 20]);
```   
&nbsp;  
&nbsp;  
**OS.readBytes**(_integer fd, integer count_)\
Reads `count` bytes from the file descriptor identified by `fd` and returns them in an array.  
Depending on the current offset, the size of the file and the value of `count` the number of bytes returned in the array might be lower than the requested count if the end of the file is reached.
&nbsp;  
&nbsp;  
**OS.writesString**(_integer fd, string text_)\
Writes `text` to the file descriptor identified by `fd`.  
&nbsp;  
&nbsp;  
**OS.readString**(_integer fd, integer count_)\
Reads a string of length `count` from the file descriptor identified by `fd`.  
Depending on the current offset, the size of the file and the value of `count` the length of the string returned might be lower than the requested count if the end of the file is reached. 
&nbsp;  
&nbsp;  
