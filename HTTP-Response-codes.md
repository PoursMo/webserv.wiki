# HTTP Response codes (directly from rfc-editor.org):

Sources:
[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110#status.1xx)
[RFC 9112](https://datatracker.ietf.org/doc/html/rfc9112)

Quick definition :

**Source representation:** A target resource can be provided with, or capable of generating a representation which is intended to reflect the resource’s current state. An algorithm, usually based on content negotiation, would be used to select one of those representations as being most applicable to a given request.

## 1xx (Informational)

Interim response for communicating connection status or request progress prior to completing the requested action and sending a final response.  
This type of response is terminated by the end of the header section; it **cannot** contain content or trailers.   
Proxies always forwards a 1xx response unless the proxy itself requested the generation of the 1xx response.

### 100 Continue

Indicates that the initial part of a request has been received and has not yet been rejected by the server. The server intends to send a final response after the request has been fully received and acted upon.

In the case of an **Expect** header (when the client wants to send a usually large file) that always contains a 100-continue status, a 100 response indicates that the server wishes to received the requested content.  
If the request did not contain an **Expect** header containing the 100-continue expectation, the client can simply discard this response.

### 101 Switching Protocols

This indicates that the server understands and is willing to comply with the client’s request, via the **Upgrade** header field, for a change in the application protocol being used on this connection. The server **MUST** generate an Upgrade header field in the response, indicating which protocol will be in effect after this response.

Example : switching to newer version of HTTP, switching to real-time, synchronous protocol,…

## 2xx(Successful)

### 200 OK:

Request succeeded, depending on the method the content is :

-   GET: the target resource
-   POST: the status of, or results obtained from, the action
-   DELETE: the status of the action
-   …

If some aspect of the request indicates a preference for no content upon suces, the server ought to send a **204 No content** instead.

### 201 Created:

Indicates that the request has been fulfilled and resulted in one or more new ressources being created. The source created is identified either by a Location header field in the response or if no Location header, by the target URL.

Usually the content is a link to the ressources created.

### 202 Accepted:

Indicates the request has been accepted for processing, but the processing has not been completed. The request might or might not eventually be acted upon, because it could be disallowed when processing actually takes place.  
The response is usually used to provide the user an estimate of when the request will be fulfilled.

### 203 Non-Autoritative Information

Indicates that the request was successful but the content has been modified from that of the server’s **200 ok** response by a proxy. This status code allows the proxy to notify recipients when a transformation has been applied.

### 204 No content

Indicates that the server has successfully fulfilled the request and that there is no additional content to send in the response content. Metadata in the response header refer to the target resource and its selected representation after the request action was applied.

Commonly used with document editing interfaces corresponding to a “save” action, such that the document being saved remains available to the user for editing.  
This response is terminated by the end of the header section and **cannot** contain content or trailers.

### 205 Reset content

Indicates that the server has fulfilled the request and desired that the user agent reset the document view, which caused the request to be sent, to its original state as received from the origin server.

This is used to support common data entry, where the user receives content that supports data entry (form, notepad, etc.) enter or manipulate the data then submit the changes and then this is used to reset it for the next entry.  
It **must** **not** generate content.

### 206 Partial content

Indicates that the server is successfully fulfilling a range request for the target resource by transferring one or more part of the requested representation (see vocab).

A client **MUST** inspect the **206 response** **content-type** and **content-range** to determine what parts are enclosed and whether additional requests are needed.  
The server **MUST** generate the following header fields in addition with the specialized sections down below, if a field would have been sent in a **200 (OK)** request to the same request:

-   Date
-   Cache-Control
-   ETag
-   Expires
-   Content-Location
-   Vary

The **Content-Length** header field in a 206 response indicates the number of octet in the content of this message, usually not the total length of the source representation. Each **Content**-**Range** header field include information about the source total length.

Specialized sections:

-   Single part
    -   If a single part is transferred, the server generating a 206 response **MUST** generate a **Content**-**Range** header field, describing what range of the selected representation is enclosed, and a content consisting of the range:
        -   Content-Rage: bytes 21012-47021 / 14022
        -   Content : ….26012 bytes or partial image data…
-   Multiple parts
    -   If multiple parts are being transferred, the server **MUST** generate “multipar/byterange” content, it must not generate a **Content**-**Range** field.
-   Combining parts
    -   A response might transfer only a subrange of a representation if the connection closed prematurely or if the request used one or more Range specifications. They can only combine if they all have in common the same strong validator.

## 3xx (Redirection):

This class of status codes indicates that further action needs to be taken by the user agent to fulfill the request. There are several types of redirected:

### 300 Multiple Choices

Redirection that offers a choice among matching resources capable of representing this resource. If the server has a preferred choice, it should generate a **Location** header field containing the preferred choice’s URI.  
The response should generate a list of the representation metadata and URI from which the user can choose the one most preferred.

### 301 Moved permanently

Redirects that indicate this resource might be available at a different URL, as provided by the **Location** header field. The server should generate a Location header field in the response containing a preferred URI reference. The response content usually contains a short hypertext note with a hyperlink to the new URI(s).

### 302 Found

Indicates that the target resource resides temporarily under a different URI.  
The server should generate a Location header field in the response containing a URI reference for the different URI.

### 303 See other

Redirection to a different resource, identified by the Location header field, that can represent an indirect response to the request. Primarily used to allow the output of a POST action to redirect the user agent to a different resource, since doing so provides the information corresponding to the POST response as a resource that can be separately identified.

A **303 response** to a GET request indicates that the server does not have a representation of the resource that can be transferred by the server over HTTP. The location value field refers to a resource that is descriptive of the target resource. The **Location** field however is descriptive of the target resource, such that making a retrieval request on that other resource might result in a representation useful to the recipients.

### 304 Not modified

It indicates that a conditional GET request has been received and would have resulted in a **200 Ok** response if the evaluated condition was true. This means that the client already has a valid representation of the target resource. Therefore, the server is telling the client to make use of that stored representation as if it were the content of a **200 Ok** response.  
The response must contain a header with the following field that would have followed the **200 OK** response :

-   Content-Location, Date, ETag and Vary
-   Cache-Control and Expires

A 304 response cannot contain a content or trailers.

### 307 Temporary Redirect

This indicates that the resource resided under a different URI and that the user agent must not change the request method and continue using the original URI for future requests. The server **SHOULD** generate a Location header containing a URI reference for the different URI. The response content usually contains a short hypertext note with a hyperlink to the different URI.

### 308 Permanent Redirect

Indicates that the target resource has been assigned a new permanent URI and any future reference to this resource has to be one of the enclosed URIs. The server suggest to replace those.  
The server **SHOULD** generate a Location header field in the response containg a URI for the new permanent URI.

## 4xx(Client Error):

### 400 Bad request:

The server cannot or will not process the request due to something that is perceived to be a client error (request syntax, message framing, deceptive request routing)

### 401 Unauthorized

The request has not been applied because it lacks valid authentication credentials for the target resource. The server generating this response must send a **WWW-Authenticate** header field containing at least one challenge applicable to the target resource.

If the request included authentication credentials, then the **401** response indicates that it has been refuted.

### 403 Forbidden

It indicates that the server understood the request but refused to fulfill it. The server can describe that reason in the response content.

If authentication credentials were provided in the request, the server considers them insufficient to grand access.  
In order to “hide” the existence of a forbidden target resource, the server can instead return 404 Not Found.

### 404 Not Found

Indicates that the server did not find a representation for the target resource or is not willing to disclose that one exists. The **410 Gone** status code is preferred over **404** if the origin server knows through some configurable means that the condition is likely to be permanent.

### 405 Method not allowed

This indicates that the method is known by the server but not supported by the target’s resource. The origin server MUST generate an **Allow** header field which contains a list of the target’s resource’s currently supported methods.

### 406 Not Acceptable

Indicates that the target resource does not have a current representation that would be acceptable to the user agent, according to proactive negotiation (algorithm used to get the representation) header fields received in the request and the server can’t give a default representation.  
The server **should** generate a list of available representations.

### 407 Proxy Authentication Required

This status code is similar to **401 (Unauthorized)** but indicates that the client needs to authenticate itself in order to use a proxy for this request.

### 408 Request Timeout

The server did not receive a complete request message within the time that it was prepared to wait. A new connection must be used (as in HTTP 1.1, request delimination is lost).

### 409 Conflict

Indicates that the request could not be completed due to a conflict with the current state of the target resource. Usually used when the user might be able to resolve the conflict and resubmit the request.  
Usually used with PUT.

### 410 Gone

Indicates that access to target resource is no longer available at the server likely to be permanent. For web maintenance.

### 411 Length required

Indicates that the server refuses to accept the request without a defined **Content-Length.**

### 412 Precondition failed

Indicates that one or more conditions given in the request header field evaluated to false when tested on the server. This allows the client to place preconditions on the current resource state and therefore prevent the method being applied if the target resource is in an unexpected state.

### 413 Content too large

Indicates that the server is refusing to process a request because the request content is larger that the server is willing or able to process. The server **MAY** terminate the request if possible, or close the connection.

### 414 URI Too Long

Indicates that the server is refusing to service the request because the target URI is longer that the server is willing to interpret. This only occur when a client has converted a POST request to a GET request with long query information, when the client has descended into a infinite loop redirection, or when the server is under attack by a client attempting to exploit potential security holes.

### 415 Unsupported Media Type

Indicates that the origin server is refusing to service the request because the content is in a format not supported by this method on the resource.

### 416 Range not satisfiable

Indicates that the set or range in the request’s **Range** header field has been rejected either because non of the request ranges are satisfiable or because the client has request an excessive number of small or overlapping rangs.

### 417 Expectation failed

Indicates the expectation given in the request’s **Expect** header field could not be met.

### 421 Misdirected Request

Indicates that the request was directed at a server that is unable to provide a response for the target URI.

### 422 Unprocessable Content

This indicates that the server understands the content type of the request content and the syntax is correct but it was unable to process the contained instructions. For example, an XML request is well-formed but semantically contains semantically erroneous XML instructions.

### 426 Upgrade Required

Indicates that the server might be willing to perform the request after the client upgrades to a different protocol. The server must send an **Upgrade** header field.

## 5xx(Server Error):

### 500 Internal Server Error

Indicates that the server encountered an expected condition that prevented it from fulfilling the request.

### 501 Not implemented

Indicates that the server does not support the functionality to fulfill the request. This can be used when the server does not recognize the request method.

### 502 Bad Gateway

Indicates that the server is a proxy and received an invalid response from an inbound server it accessed.

### 503 Service Unavailable

Indicates the server is currently unable to handle the request due to a temporary overload or scheduled maintenance.

### 504 Gateway Timeout

Indicates that the server (being a proxy) did not receive a timely response from an upstream server it needed to access.

### 505 HTTP Version not supported.

Indicates the server does not support or refused to support the major version of HTTP that was used in the request message.
