- [Configuring NGINX as a Web Server](https://docs.nginx.com/nginx/admin-guide/web-server/web-server/)
- [NGINX error pages](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_special_response.c)

## `server`
#### **`listen`** [host][:port]
- If a port is omitted, the standard port is used (80 or 8000 depending on superuser privileges).
- If an address is omitted, the server listens on all addresses (0.0.0.0).
- If the `listen` directive is not included at all, the standard port is used and the server listens on all addresses.
#### **`server_name`** [name]
- The first server for a host:port will be the default for this host:port.
#### `client_max_body_size` [0-65535]
- Maximum allowed size for client request bodies.
- If omitted, the size will default to 1024.
#### `location` [path]
#### `root` [path]
- The server will serve files from this path.
#### `error_page` [code] [path]
- If omitted, will use default pages.
