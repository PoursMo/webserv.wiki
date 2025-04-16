- [Configuring NGINX as a Web Server](https://docs.nginx.com/nginx/admin-guide/web-server/web-server/)
- [NGINX error pages](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_special_response.c)

## `server`
#### **`listen`** [host]:[port]
- If a port is omitted, the standard port is used (80 or 8000 depending on superuser privileges).
- If an address is omitted, the server listens on all addresses (0.0.0.0).
- If the `listen` directive is not included at all, the standard port is used and the server listens on all addresses.
#### **`server_name`** [name] [...]
- The first server for a host:port will be the default for this host:port.
#### `error_page` [code] [path]
- If omitted, will use default pages.
#### `client_max_body_size` [0-65535]
- Maximum allowed size for client request bodies.
- If omitted, the size will default to 1024.
### `location` [path]
#### `methods` [method] [...]
#### `return` [code] [path]
- The first parameter of return is a response code. The optional second parameter is the URL of a redirect (for codes 301, 302, 303, and 307).
#### `root` [path]
- The server will serve files from this path.
#### `autoindex` [on/off]
- When a user requests a URL that maps to a directory and no default file exists in that directory, if autoindex is on, the server will generates a page showing all files/subdirectories inside that folder, if autoindex is off, it will return 403 Forbidden.
#### `index` [file] [...]
- Set a default file to serve when the request is for a directory.
#### `upload_store` [path]
- Allows the route to accept uploaded files to save them in path.
#### `cgi` [TBD]
- TBD