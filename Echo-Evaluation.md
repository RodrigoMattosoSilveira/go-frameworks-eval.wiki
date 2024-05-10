# Install Echo
At the project's `src` folder:
* import `echo`: `$ go get -u -d github.com/labstack/echo/v4`
* import `echo middleware`: `$ go get -u -d github.com/labstack/echo/v4/middleware`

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

# Creating the API
## Creating the User and Measurement Models
## Dotenv for the database creatdetials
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