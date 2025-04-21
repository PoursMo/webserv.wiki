### Parse conf or default (if no args) file
- open, read, write
- or C++ fstreams
### Create server(s)
- htons, htonl, ntohs, ntohl
- socket, listen, bind
- getaddrinfo, gai_strerror
### Launch server(s)
- accept
### Receive HTTP request
- recv, read
### Send HTTP response
- send
#### cgi
- execve, pipe, dup, dup2, fork, socketpair, waitpid