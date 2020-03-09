This module is based on CURL and FCGI++ libraries and provides the following functionalities:
* web server (via FCGI)
* sending external HTTP request (via CURL)

**Http.openSocket**(_string addr_)

Creates the listening socket for FCGI connections. Call this function only once in the main thread.

* _addr_ is a string that set the host/ip and port to listen to (e.g. '127.0.0.1:8200')



**Http.init**()

Initializes FCGI library to prepare it to receive requests. Call this function only once in every thread.



**Http.accept**()

This function is blocking and is used to wait for the next request on the current thread. When a request is sent to the thread by the underlying FCGI library the execution continues.



