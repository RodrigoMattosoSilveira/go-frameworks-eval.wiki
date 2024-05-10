# Install Echo
At the project's `src` folder:
* import `echo`: `$ go get -u -d github.com/labstack/echo/v4`
* import `echo middleware`: `$ go get -u -d github.com/labstack/echo/v4/middleware`

# Creating the API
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

## Dotenv
## Connecting to the database
# CRUD 
## Create
### Creating the User Repository
### Creating the User Handler
### Creating the User Route (not included, needed?)
### Creating the Measurements Repository
### Creating the Measurements Handler
### Creating the Measurements Route
## Update
Update the User
### Update the Measurement
# Echo Middleware
## Logging
## CORS
# Conclusion