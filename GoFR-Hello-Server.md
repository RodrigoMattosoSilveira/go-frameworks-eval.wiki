# Prerequisite
`Go 1.20` or above. To check Go version use the following command go version.

Prior familiarity with `Golang` syntax is essential. [Golang Tour](https://tour.golang.org/) is highly recommended as it has an excellent guided tour.

# Write your first GoFr API
Navigate to the `src` directory,  and execute the following command:
```
cd 
$ go mod init madonetek.com/example
```

It initializes the [go module](https://go.dev/ref/mod) and creates the `example` package.

Add [gofr](https://github.com/gofr-dev/gofr) package to the project using the following command:

```
$ go get gofr.dev/pkg/gofr
```

Create a `main.go` file under source showcasing the creation of a simple `GoFr` application that defines a `route` and serves a `response`.

```
package main

import "gofr.dev/pkg/gofr"

func main() {
    // initialise gofr object
    app := gofr.New()

    // register route greet
    app.GET("/greet", func(ctx *gofr.Context) (interface{}, error) {

        return "Hello World!", nil
    })

    // Runs the server, it will listen on the default port 8000.
    // it can be over-ridden through configs
   app.Run()
}
```

Before starting the server, run the following command in your terminal to ensure you have downloaded and synchronized all required dependencies for your project.

```
$ go mod tidy
```

Once the dependencies are synchronized, start the `GoFr` server using the following command:

```
$ go run main.go
```

This would start the server at 8000 port, /greet endpoint can be accessed from your browser at http://localhost:8000/greet , you would be able to see the output as following with Status Code 200 as per REST Standard.

{ "data": "Hello World!" }

# Understanding the example
The hello-world server involves three essential steps:

## Creating GoFr Server:

When `main.go` executes `gofr.New()`, `gofr.New()` initializes the framework and handles various setup tasks like initializing `logger`, `metrics`, `datasources, `etc` based on the `configs`.

|:exclamation: | This single line is a standard part of all gofr servers. |  `app := gofr.New()` |
|--------------| ---------------------------------------------------------|----------------------|

## Attaching a Handler to a Path:

In this step, the `main.go` logic instructs the server to associate an `HTTP request` with a specific `handler function`, as follows:
* `app.GET("/greet", HandlerFunction)`, where `GET /greet` maps to`HandlerFunction`. 
* Likewise, `app.POST("/todo", ToDoCreationHandler)` links a `POST request` to the `/todo endpoint` with `ToDoCreationHandler`.

## Good To Know

|:exclamation: | Key point |
|--------------| ----------|

HTTP Handler functions should follow the `func(ctx *gofr.Context) (interface{}, error)` signature. They take a `context` as input, returning `two values`: the `response data` and an `error (set to nil when there is no error)`.

GoFr [context](https://gofr.dev/docs/references/context) `ctx *gofr.Context` serves as a wrapper for `requests`, `responses`, and `dependencies`, providing various functionalities.

## Starting the server

When the `main.go` logic executes `app.Run()`, it `configures`, `initiates` and runs the `HTTP` server, `middlewares`. It manages essential features such as routes for health check endpoints, metrics server, favicon etc. It starts the server on the default port 8000.