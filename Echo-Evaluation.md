* [Install Echo](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Install-Echo)
* [Create the Echo API](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Create-the-Echo-API)
* [Write the Echo API Framework](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Write-the-Echo-API-Framework)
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

## Connecting with the database
### Install the github.com/joho/godotenv 
From your terminal prompt, at `~/projects/go-frameworks-eval/src` type:
```
$ go get github.com/joho/godotenv
$ go mod tidy
```
### Wrie the `.env` file
Write a new file called `.env` in the root directory of the project. We will then add the database connection string to the .env file.
`/projects/go-frameworks-eval/src/.env`
```
DB_HOST=localhost
DB_ADRESS=127.0.0.1:3306
DB_NAME=fitness
DB_NET=tcp
DB_ADRESS=tcp
```

### Set the database secrets
Execute the following commands:
```
$ export DBUSER=root
$ export DBPASS=Rrqmss1#
```

## Connect
Create a new folder called `storage` in the `cmd` directory, and a new file called `db.go` inside the `storage` directory\. In the `db.go` file, we will define a new function called `Connect` that will connect to the database.
`/projects/go-frameworks-eval/src/cmd/storage/db.go`
```
package storage

import (
	"github.com/go-sql-driver/mysql"
	"database/sql"
	"fmt"
	"log"
	"os"

	"github.com/joho/godotenv"
	_ "github.com/lib/pq"
)


var db *sql.DB

func InitDB() {
	err := godotenv.Load()
	if err != nil {
		log.Fatal("Error loading .env file")
	}

	cfg := mysql.Config{
        User: os.Getenv("DBENV1"),
        Passwd: os.Getenv("DBENV2"),
        Net: os.Getenv("DB_NET"),
        Addr: os.Getenv("DB_ADDRESS"),
        DBName: "fitness",
    }

    db, err = sql.Open("mysql", cfg.FormatDSN())
    if err != nil {
        log.Fatal(err)
    }

    pingErr := db.Ping()
    if pingErr != nil {
        log.Fatal(pingErr)
    }

	fmt.Println("Successfully connected to fitness database")
}
```

In this code, you:

* Declare a `db` variable of type [*sql.DB](https://pkg.go.dev/database/sql#DB). This is your database handle.
* Making db a global variable simplifies this example. In production, you’d avoid the global variable, such as by passing the variable to functions that need it or by wrapping it in a struct.
* Use the MySQL driver’s [Config](https://pkg.go.dev/github.com/go-sql-driver/mysql#Config) – and the type’s [FormatDSN](https://pkg.go.dev/github.com/go-sql-driver/mysql#Config.FormatDSN) -– to collect connection properties and format them into a DSN for a connection string.
* The `Config` struct makes for code that’s easier to read than a connection string would be.
* Call [sql.Open](https://pkg.go.dev/database/sql#Open) to initialize the db variable, passing the return value of FormatDSN.
* Check for an error from `sql.Open`. It could fail if, for example, your database connection specifics weren’t well-formed.
* To simplify the code, you’re calling `log.Fatal` to end execution and print the error to the console. In production code, you’ll want to handle errors in a more graceful way.
* Call [DB.Ping](https://pkg.go.dev/database/sql#DB.Ping) to confirm that connecting to the database works. At run time, sql.Open might not immediately connect, depending on the driver. You’re using Ping here to confirm that the database/sql package can connect when it needs to.
* Check for an error from Ping, in case the connection failed.
* Print a message if Ping connects successfully.

Next, we will import the `storage` package in the `main.go` file,call the `InitDB()` function:

`/projects/go-frameworks-eval/src/main.go`
```
package main

import (
	"github.com/labstack/echo/v4"
	"madronetek.com/go-frameworks-eval/cmd/handlers"
	"madronetek.com/go-frameworks-eval/cmd/storage"
  )
  
  func main() {
	e := echo.New()
	e.GET("/", handlers.Home)
	
	 // Add this line
	 storage.InitDB()
	 //----------------

	e.Logger.Fatal(e.Start(":8080"))
  }
```

After running it we get:
```
$ go run .
Successfully connected to fitness database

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

## Creating the User and Measurement Models
Create a new directory called `models` in the `cmd` directory. You will then create a new file called `user.go` inside the `models` directory.

This file will contain:
* the `User` model with the fields:
  * `ID`
  * `Name`,
  * `Email`, 
  * `Password`, 
  * `CreatedAt`, 
  * `UpdatedAt` 
* the `Measurements` model with the fields:
  * `ID`, 
  * `UserId`, 
  * `Weight`, 
  * `Height`, 
  * `BodyFat`,  
  * `CreatedAt`
  * `UpdatedAt`

`/projects/go-frameworks-eval/src/cmd/modles`
```
package models

import "time"

type User struct {
  Id        int       `json:"id"`
  Name      string    `json:"name"`
  Email     string    `json:"email"`
  Password  string    `json:"password"`
  CreatedAt time.Time `json:"created_at"`
  UpdatedAt time.Time `json:"updated_at"`
}

type Measurements struct {
  Id        int         `json:"id"`
  UserId    int         `json:"user_id"`
  Weight    float64     `json:"weight"`
  Height    float64     `json:"height"`
  BodyFat   float64     `json:"body_fat"`
  CreatedAt time.Time   `json:"created_at"`
  UpdatedAt time.Time   `json:"updated_at"`

}
```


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