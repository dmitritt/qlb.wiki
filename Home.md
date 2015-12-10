# Backend management _modes_

## Backends are started by **lb**
This mode is controlled by configuration properties: 

1. min number of instances
1. max number of instances
1. command to start q processes
1. delay before unused instance is killed
1. how to kill: _kill -9_ or _exit_

## Backends are started by admins
The list of backend addresses passed to **lb** via 
* configuration properties or 
* an admin command

# User/password verification

## _Pass through_ mode

### _HTTP_
HTTP requests are passed to available backends. 

### _IPC_
On a client connection **lb** connects to an available backend passing username/password. In case of success it _assigns_ this backend to this client connection.
On an IPC message 
* if an _assigned_ backend is available **lb** passes the message to it. 
* otherwise
  * if another backend is available, **lb** closes the connection to the _assigned_ backend, connects to an available one passing username/password, _reassigns_ client to the new one and sends the message
  * otherwise **lb** waits for a _configurable timeout_, if still no available backends, returns q error

## _Preconnected_ mode

### _HTTP_
HTTP requests are passed to available backends. 

### _IPC_
On **lb** startup it connects to backends.
On a client connection **lb** verifies username/password. 
On an IPC message 
* if there is an available backend **lb** passes the message to it. 
* otherwise **lb** waits for a _configurable timeout_, if still no available backends, returns q error
