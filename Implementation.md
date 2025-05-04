### Parse conf or default (if no args) file
- open, read, write
- or C++ fstreams
### Create server(s)
- htons, htonl, ntohs, ntohl
- socket, listen, bind
- getaddrinfo, gai_strerror
### Launch server(s)
- accept
- Route Requests to Configurations
When a request arrives:

    Match the Host header to the server_name in your config.

    Find the longest matching location path prefix from the JSON.

    Apply the rules (e.g., serve files, proxy_pass, return redirects).
### Receive HTTP request
- recv, read
### Send HTTP response
- send
#### cgi
- execve, pipe, dup, dup2, fork, socketpair, waitpid



## class ideas:
- http message
  - request
  - response
- http_error (inherited from std::exception)