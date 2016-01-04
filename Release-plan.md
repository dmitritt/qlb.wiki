# Release plan

## Version 0.1

1. fixed list of backend addresses are provided via properties
1. if no available backends, a request returns a _q_ error
1. IPC protocol
1. _pass-through_ authentication

## Future features

1. health check
1. admin port: reports
1. availability timeout
1. HTTP protocol ("Chunked" HTTP is not supported)
1. HTTPS protocol