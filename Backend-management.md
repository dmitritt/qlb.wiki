# Backend management _modes_

## Backends are started by **lb**

### Prestarted backends

This mode is controlled by configuration properties: 

1. min number of instances
1. max number of instances
1. command to start q processes
1. after idle timeout an unused instance is killed
1. how to kill: _kill -9_ or _exit_

### Backend per client connection

1. On client connection an instance is started
1. On client disconnect the instance is killed

## Backends are started by admins

The list of backend addresses passed to **lb** via 

1. configuration properties _or_ 
1. an admin command