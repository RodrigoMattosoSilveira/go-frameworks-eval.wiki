You will take the following steps:
* Define a User Repository
* Define the User Handler
* Define the User Created Route
* Validate the work

# Define a User Repository
* Define a new directory called `repositories` in the `cmd` directory.
* Write a new file called `userDb.go` inside the `repositories` directory.

In the `userDb.go` file, write a new function called `CreateUser` that will create a new user record in the database.

`~/projects/go-frameworks-eval/src/cmd/repositories/userDb.go`
```
package repositories

import (
	"database/sql"
	"fmt"
	"madronetek.com/go-frameworks-eval/cmd/models"
	"madronetek.com/go-frameworks-eval/cmd/storage"
)

func CreateUserDb(user models.User) (models.User, error) {
	db := storage.GetDB()

	// POSTGRESQL
	//  
	// sqlStatement := `INSERT INTO users (name, email, password) VALUES ($1, $2, $3) RETURNING Id`

	// MySQL
	//  
	result, err := db.Exec("INSERT INTO user (name, email, password) VALUES (?, ?, ?)", user.Name, user.Email, user.Password)
	if err != nil {
		return user, err
	}

	id, err := result.LastInsertId()
	if err != nil {
		return user, err
	}

	row := db.QueryRow("SELECT * FROM user WHERE Id = ?", id)
    if err := row.Scan(&user.Id, &user.Name, &user.Email, &user.Password, &user.CreatedAt, &user.UpdatedAt); err != nil {
        if err == sql.ErrNoRows {
            return user, fmt.Errorf("id %d: no such user", id)
        }
        return user, fmt.Errorf("id %d: %v", id, err)
    }

	return user, nil
}
```

In this function, we
* use the `storage.GetDB()` function to get the database connection;
* use the `db.QueryRow()` function to execute the SQL query; it takes two parameters
  * the SQL query
  * the query parameters. 

The `db.QueryRow()` function returns a `sql.Row` object; use the `sql.Row.Scan()` function to scan the returned row and assign the value to the `user.Id` field.

# Define the User Handler
Write a new file called `handleUsers.go` inside the `handlers` directory; then define a new function called `CreateUser` that will create a new user record in the database.

`~/projects/go-frameworks-eval/src/cmd/handlers/handleUsers.go`
```
package handlers

import (
  "madronetek.com/go-frameworks-eval/cmd/models"
  "madronetek.com/go-frameworks-eval/cmd/repositories"
  "net/http"

  "github.com/labstack/echo/v4"
)

func CreateUserHandler(c echo.Context) error {
  user := models.User{}
  c.Bind(&user)
  newUser, err := repositories.CreateUser(user)
  if err != nil {
    return c.JSON(http.StatusInternalServerError, err.Error())
  }
  return c.JSON(http.StatusCreated, newUser)
}
```

In this function, we
* use the `c.Bind()` function to bind the request body to the user variable
* use the `repositories.CreateUser()` function to create a new user in the database
* If an error occurs, the software returns a `500 status code` with the error message
* If the user record is created successfully, the software returns a `201 status code` with the created user.

Next, we will import the `handlers` package in the `main.go` file and call the `CreateUser()` function.

`~/projects/go-frameworks-eval/src//main.go`
```
import (
  "github.com/labstack/echo/v4"
  "madronetek.com/go-frameworks-eval/cmd/handlers"
  "madronetek.com/go-frameworks-eval/cmd/storage"
  "madronetek.com/go-frameworks-eval/cmd/repositories"
)

# Define the User Create Route
func main() {
  e := echo.New()
  e.GET("/", handlers.Home)
  storage.InitDB()
  // Add this line
  e.POST("/users", handlers.CreateUser)
  //----------------
  e.Logger.Fatal(e.Start(":8080"))
}
```

On running: `$ go run .` command, we will get the Successfully connected to database message on the terminal.

# Validate the work
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl --json '{"name": "John Doe", "email": "john@mail.com", "password": "password"}' localhost:8080/users
$ {"id":15,"name":"John Doe","email":"john@mail.com","password":"password","created_at":"2024-05-12T11:04:03Z","updated_at":"2024-05-12T11:04:03Z"}
```

## Use mysql to inspect it
With the server running, and `mysq` running on its own terminal window:
```
mysql> select * from user;
+----+----------+---------------+----------+---------------------+---------------------+
| id | name     | email         | password | created_at          | updated_at          |
+----+----------+---------------+----------+---------------------+---------------------+
|... |  ....... | ............. | ........ | ................... | ................... |
| 15 | John Doe | john@mail.com | password | 2024-05-12 11:04:03 | 2024-05-12 11:04:03 |
+----+----------+---------------+----------+---------------------+---------------------+
mysql> 
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:8080/users endpoint with the following request body.

```
{
  "name": "John Doe",
  "email": "john@mail.com",
  "password": "password"
}
```

If the user is created successfully, you will get the following response.

```
{
  "id": 1,
  "name": "John Doe",
  "email": "john@mail.com",
  "password": "password",
  "created_at": "2024-05-12 11:04:03",
  "updated_at": "2024-05-12 11:04:03"
}
```
