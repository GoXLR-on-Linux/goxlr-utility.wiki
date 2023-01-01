WIP :p

The GoXLR Utility is an 'API Driven' application, meaning all configuration happens via an API. The `goxlr-client` 
binary and Web UI are examples of API clients, and the message format is simple JSON.

There are currently three methods of communicating with the API:
* The Unix Socket `/tmp/goxlr.socket`, or on Windows the Named Pipe `@goxlr.socket` which are always present
* Simple HTTP Requests

Unix socket (created as `/tmp/goxlr.socket`, and the `@goxlr.socket` named pipe on Windows) which are always present,
simple HTTP requests via `/api/command`, and from a websocket on the `/api/websocket` web endpoint.  