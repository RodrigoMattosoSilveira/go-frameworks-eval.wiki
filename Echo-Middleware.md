# Logging
we can use middleware to log the request details, authenticate the user, and validate the request body. In this section, we will write middleware logic to log the request details. See [Echo Middleware Logging](https://echo.labstack.com/docs/middleware/logger) for details.

Write a new file called middleware.go in the handlers folder.
`~/projects/go-frameworks-eval/src/cmd/handlers/middleware.go`
```
package handlers

import (
  "fmt"
  "time"

  "github.com/labstack/echo/v4"
)

func LogRequest(next echo.HandlerFunc) echo.HandlerFunc {
  return func(c echo.Context) error {
    start := time.Now()
    err := next(c)
    stop := time.Now()
    fmt.Printf("Request: %s %s %s %d\n", c.Request().Method, c.Request().URL, stop.Sub(start), c.Response().Status)
    return err
  }
}
```

In the main.go file, we will call the LogRequest() function.

`~/projects/go-frameworks-eval/src/main.go`
```
   e.Use(handlers.LogRequest)
...
```
# CORS
I used [CORS Tester](https://cors-test.codehappy.dev/) to test whether `https://localhost:8080/` works and learned that it does not:

```
Use this little website to test if a URL is setup correctly to work with CORS.

URL
https://localhost:8080/

Origin
https://cors-test.codehappy.dev/
If your CORS setup is not using a wildcard then this should be a domain that matches your AllowedOrigins

Method

GET
Shareable link:
https://cors-test.codehappy.dev/?url=https%3A%2F%2Flocalhost%3A8080%2F&origin=https%3A%2F%2Fcors-test.codehappy.dev%2F&method=get

Results
This URL will not work correctly with CORS.

What's wrong?
It does not have the access-control-allow-origin header set to *. Without this header, requests from other domains cannot be made to it via a users browser.

How to fix it?
If you have access to the server for the URL, you'll need to modify it to add the access-control-allow-origin header. If you do not have access, you'll need to upload the file somewhere else.

Headers
These are the response headers received when making the request.

cache-control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
cf-connection-close: close
cf-ray: 8846bebce21ec391-SEA
connection: keep-alive
content-length: 16
content-type: text/plain; charset=UTF-8
date: Wed, 15 May 2024 23:00:35 GMT
expires: Thu, 01 Jan 1970 00:00:01 GMT
referrer-policy: same-origin
server: cloudflare
x-frame-options: SAMEORIGIN
```

Let’s now add a middleware that will allow us to make requests from the front end. We will use the CORs middleware from Echo.

`~/projects/go-frameworks-eval/src/main.go`
```
...
e.Use(middleware.CORSWithConfig(middleware.CORSConfig{
  AllowOrigins: []string{"http://localhost:8080"},
  AllowHeaders: []string{echo.HeaderOrigin, echo.HeaderContentType, echo.HeaderAccept},
}))
...
```
| :exclamation:  I was not able to make it work   |
|-------------------------------------------------|

