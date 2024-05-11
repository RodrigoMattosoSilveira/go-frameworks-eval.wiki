# Write the API software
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

Refresh the imports: : `$ go mod tidy`

Run the application: `$ go run .`, and you will get the following output:

```

   ____    __
  / __/___/ /  ___
 / _// __/ _ \/ _ \
/___/\__/_//_/\___/ v4.12.0
High performance, minimalist Go web framework
https://echo.labstack.com
____________________________________O/_______
                                    O\
⇨ http server started on [::]:8080
```

if you attempt to reach the host:
```
$ curl localhost:8080
{"message":"Not Found"}
```

As you can see, we get a 404 page not found error. This is because we have not defined any routes yet. Let’s define a new route to handle the `/` endpoint.

Create a new directory called `cmd` in the root directory of the project. We will then create a new directory called `handlers` inside the `cmd` directory. We will then create a new file called `rootHandler.go` inside the `handlers` directory.

In the `handlers.go` file, we will define a new function called Home that will handle the `/` endpoint.

`/projects/go-frameworks-eval/src/cmd/handlers/roothandler.go`
```
package handlers

import (
  "net/http"

  "github.com/labstack/echo/v4"
)

func Home(c echo.Context) error {
  return c.String(http.StatusOK, "Hello, World!")
}
```
The Home function takes in an `echo.Context as a parameter` containing the request and response objects. In this function, the software returns a `200 OK` status code and a `Hello, World!` message.

Next, we will import the `handlers` package in the `main.go` file and register the `Home` handler to the `/` endpoint.

`/projects/go-frameworks-eval/src/main.go`
```
package main

import (
	"github.com/labstack/echo/v4"
	"madronetek.com/go-frameworks-eval/cmd/handlers"
  )
  
  func main() {
	e := echo.New()
	e.GET("/", handlers.Home)
	e.Logger.Fatal(e.Start(":8080"))
  }
```

| :exclamation:  Remember to run `go mod tidy` after adding a new package to the project.   |
|-------------------------------------------------------------------------------------------|

Now, on running the go run command, we will get the `Hello, World!` message on the browser.
```
$ curl localhost:8080
Hello, World!
```
A lot is happening in the `main.go` file
1. we are importing the `github.com/labstack/echo/v4` package, the Echo framework that we installed earlier
1. we are importing the `handlers` package that we created earlier;
1. we are initializing the Echo framework using the `echo.New()` function;
1. we are registering the `Home` handler to the `/` endpoint using the `e.GET()` function;
1. finally, we are starting the Echo server using the `e.Start()` function;