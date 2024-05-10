# Install Echo
At the project's `src` folder:
* import `echo`: `$ go get -u -d github.com/labstack/echo/v4`
* import `echo middleware`: `$ go get -u -d github.com/labstack/echo/v4/middleware`

# Write the API software:
Write a new file called main.go in the `src` directory of the project. We will then import the required packages and initialize the Echo framework.

`/projects/go-frameworks-eval\src\main.go`
```
package main

import (
  "github.com/labstack/echo/v4"
)

func main() {
  e := echo.New()
  e.Logger.Fatal(e.Start(":8080"))
}
```