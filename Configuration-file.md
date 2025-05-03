- **Root level**: Must be a single `"servers"` object with an array of objects as it's value.

```json
{
	"servers": [
		{
			"address": "127.0.0.1",
                        "port": 8080,
			"server_name": "example.com"
		}
	]
}
```

## Server block
#### `"address"` `:` `"IPv4"`
- Defines the IP address the server listens on.
- If omitted, the server listens on all addresses (`0.0.0.0`).
- **Example**: `"address" : "127.0.0.1"`
#### `"port"` `:` `port`
- Defines the port the server listens on.
- If omitted, the standard port is used (`8000`).
- **Example**: `"port" : 8080`
#### `"server_name"` `:` `[` `"name"` `,` `"name"` ... `]`
- Specifies the server's hostname(s) for virtual hosting.
- The first server block for a given `host:port` becomes the default for that address.
- If omitted, the server will respond to any Host header that do not match other server.
- **Example**: `"server_name" : [ "example.org", "www.example.org" ]`
#### `"error_page"` `:` `{` `"code"` `:` `"file"` `,` `"code"` `:` `"file"` ... `}`
- Custom error page paths for HTTP status codes.
- If omitted, default error pages are used.
- **Example**: `"error_page" : { "403" : "/errors/forbidden.html", "404" : "/errors/not_found.html" }`
#### `"client_max_body_size"` `:` `size`
- Maximum allowed client request body size (in bytes).
- **Range**: `0`-`65535`
- If omitted, default is `1024`.
- **Example**: `"client_max_body_size" : 2048`
### Route configuration (`locations` array)
#### `"path"` `:` `"path"`
- **required**
- The URL path prefix to match
- **Example**: `"path" : "/"` for root or `"path" : "/example"`
#### `"methods"` `:` `[` `"method"` `,` `"method"` ... `]`
- Allowed HTTP methods
- Only `GET`, `POST`, and `DELETE` are supported
- If omitted, all methods are allowed.
- **Example**: `"methods" : [ "GET", "POST" ]`
#### `"return"` `:` `{` `"code"` `:` `"url"` `}`
- Controls redirection or custom responses.
- `code` refers to a HTTP status code (e.g., `301`, `404`).
- `url` is only used for redirect codes (`301`, `302`, `303`, `307`).
- **Example**: `"return" : { "404" : "" }` or `"return" : { "302" : "/redirect.html" }`
#### `"root"` `:` `"path"`
- Base directory for serving static files.
- If omitted, default is `"/var/www/html"`
- **Example**: `"root" : "/website"`
#### `"autoindex"` `:` `true` / `false`
- Directory listing behavior:
  - `true`: Shows directory contents when no index file exists.
  - `false`: Returns 403 Forbidden (default).
- **Example**: `"autoindex" : false`
#### `"index"` `:` `[` `"file"` `,` `"file"` ... `]`
- Default files to serve for directory requests.
- If omitted, serves `index.html`
- **Example**: `"index" : [ "mypage.html", "mypage.htm" ]`
#### `"upload_store"` `:` `"path"`
- Enables file uploads and specifies storage directory.
- Disabled if omitted.
- **Example**: `"upload_store" : "/uploads"`
#### `cgi` `TBD`
- `TBD`

## Example full configuration

```json
// add example config
```