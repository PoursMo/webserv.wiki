- **Root level**: Must be a `servers` object with an array of objects as it value.

```json
{
	"servers": [
		{
			"listen": ":8080",
			"server_name": "example.org"
		},
		{
			"listen": "127.0.0.1",
			"server_name": "example.com"
		}
	]
}
```

## Server block
#### `"listen"` `:` `"host:port"`
- Defines the IP address and port the server listens on.
- **Format**: `"host:port"` or `"host"` or `":port"`
- **Behavior**:
  - If host is omitted (e.g., `":8080"`), the server listens on all addresses (`0.0.0.0`).
  - If port is omitted (e.g., `"127.0.0.1"`), the standard port is used (`80` or `8000` depending on superuser privileges).
  - If the `listen` directive is not included at all, the standard port is used and the server listens on all addresses.
- **Example**: `"listen" : "127.0.0.1:8080"`
#### `"server_name"` `:` `[` `"name"` `,` `"name"` ... `]`
- Specifies the server's hostname(s) for virtual hosting.
- The first server block for a given `host:port` becomes the default for that address.
- **Example**: `"server_name" : [ "example.org", "www.example.org" ]`
#### `"error_page"` `:` `[` `{` `"code"` `:` `"file"` `}` `,` `{` `"code"` `:` `"file"` `}` ... `]`
- Custom error page paths for HTTP status codes.
- If omitted, default error pages are used.
- **Example**: `"error_page" : { "404" : "/errors/not_found.html" }`
#### `"client_max_body_size"` `:` `size`
- Maximum allowed client request body size (in bytes).
- **Range**: `0`-`65535`
- **Example**: `"client_max_body_size" : 2048`
### Route configuration (`locations` array)
#### `"path"` `:` `"/route-path"`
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
#### `"root"` `:` `"url"`
- Base directory for serving static files.
- **Example**: `"root" : "/var/www/html"`
#### `"autoindex"` `:` `"on"`/`"off"`
- Directory listing behavior:
  - `on`: Shows directory contents when no index file exists.
  - `off`: Returns 403 Forbidden (default).
- **Example**: `"autoindex" : "off"`
#### `"index"` `:` `[` `"file"` `,` `"file"` ... `]`
- Default files to serve for directory requests.
- **Example**: `"index" : [ "index.html", "index.htm" ]`
#### `"upload_store"` `:` `"/directory"`
- Enables file uploads and specifies storage directory.
- Disabled if omitted.
- **Example**: `"upload_store" : "/uploads"`
#### `cgi` `TBD`
- `TBD`

## Example full configuration

```json
{
	"servers": [
		{
			"listen": "127.0.0.1:8080",
			"server_name": [
				"test.com",
				"www.test.com"
			],
			"error_page": [
				{
					"403": "/forbidden.html"
				},
				{
					"404": "/not_found.html"
				}
			],
			"client_max_body_size": 4096,
			"locations": [
				{
					"path": "/",
					"methods": [
						"GET",
						"POST"
					],
					"root": "/var/www/html",
					"autoindex": "off",
					"index": "index.html",
					"upload_store": "/uploads"
				},
				{
					"path": "/test",
					"methods": [
						"GET"
					],
					"return": {
						"404": null
					},
					"autoindex": "on",
					"index": "index.html"
				}
			]
		},
		{}
	]
}
```