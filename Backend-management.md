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