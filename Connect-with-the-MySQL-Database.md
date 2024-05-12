# Install the github.com/joho/godotenv 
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

# Set the database secrets
Execute the following commands:
```
$ export DBUSER=root
$ export DBPASS=Rrqmss1#
```

# Connect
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
)


var db *sql.DB

func InitDB() {
	err := godotenv.Load()
	if err != nil {
		log.Fatal("Error loading .env file")
	}

	cfg := mysql.Config{
        User: os.Getenv("DBUSER"),
        Passwd: os.Getenv("DBPASS"),
        Net: os.Getenv("DB_NET"),
        Addr: os.Getenv("DB_ADDRESS"),
        DBName: "fitness",
        ParseTime: true,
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

// Incliuded in the repository, but not in the blog;
// I was not able to send the author a note to inform him
// 
func GetDB() *sql.DB {
	return db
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
