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