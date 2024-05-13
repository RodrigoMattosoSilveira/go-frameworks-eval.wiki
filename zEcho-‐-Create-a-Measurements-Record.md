You will take the following steps:
* Define a Measurements Repository
* Define the Measurements Handler
* Define the Measurements Created Route
* Validate the work

# Define a Measurements Repository
* Write a new file called `measurementsDb.go` inside the `repositories` directory.

In the `measurementsDb.go` file, write a new function called `CreateMeasurements` that will create a new measurements record in the database.

`~/projects/go-frameworks-eval/src/cmd/repositories/measurementsDb.go`
```
package repositories

import (
	"database/sql"
	"fmt"
	"madronetek.com/go-frameworks-eval/cmd/models"
	"madronetek.com/go-frameworks-eval/cmd/storage"
)

func CreateMeasurements(Measurements models.Measurements) (models.Measurements, error) {
	db := storage.GetDB()

	result, err := db.Exec("INSERT INTO Measurements (user_id, weight, height, body_fat) VALUES (?, ?, ?, ?)", 
		Measurements.UserId, 
		Measurements.Weight, 
		Measurements.Height, 
		Measurements.BodyFat)
	if err != nil {
		return Measurements, err
	}

	id, err := result.LastInsertId()
	if err != nil {
		return Measurements, err
	}

	row := db.QueryRow("SELECT * FROM Measurements WHERE Id = ?", id)
    if err := row.Scan(
			&Measurements.Id, 
			&Measurements.UserId, 
			&Measurements.Weight, 
			&Measurements.Height, 
			&Measurements.BodyFat, 
			&Measurements.CreatedAt,
			&Measurements.UpdatedAt); err != nil {
        if err == sql.ErrNoRows {
            return Measurements, fmt.Errorf("id %d: no such Measurements", id)
        }
        return Measurements, fmt.Errorf("id %d: %v", id, err)
    }

	return Measurements, nil
}
```

In this function, we
* use the `storage.GetDB()` function to get the database connection;
* use the `db.QueryRow()` function to execute the SQL query; it takes two parameters
  * the SQL query
  * the query parameters. 

The `db.QueryRow()` function returns a `sql.Row` object; use the `sql.Row.Scan()` function to scan the returned row and assign the value to the `measurement.Id` field.

# Define the Measurements Handler
Define a new function called `CreateMeasurements` in `handleUsers.go` that will create a new `measurements` record in the database.

`~/projects/go-frameworks-eval/src/cmd/handlers/handleUsers.go`
```
package handlers

import (
  "madronetek.com/go-frameworks-eval/cmd/models"
  "madronetek.com/go-frameworks-eval/cmd/repositories"
  "net/http"

  "github.com/labstack/echo/v4"
)

func CreateUser(c echo.Context) error {
  user := models.User{}
  c.Bind(&user)
  newUser, err := repositories.CreateUser(user)
  if err != nil {
    return c.JSON(http.StatusInternalServerError, err.Error())
  }
  return c.JSON(http.StatusCreated, newUser)
}



func CreateMeasurements(c echo.Context) error {
	measurements := models.Measurements{}
	c.Bind(&measurements)
	neNMeasurement, err := repositories.CreateMeasurements(measurements)
	if err != nil {
		return c.JSON(http.StatusInternalServerError, err.Error())
	}
	return c.JSON(http.StatusCreated, neNMeasurement)
}
```

In this function, we
* use the `c.Bind()` function to bind the request body to the user variable
* use the `repositories.CreateMeasurements()` function to create a new user in the database
* If an error occurs, the software returns a `500 status code` with the error message
* If the user record is created successfully, the software returns a `201 status code` with the created user.

Next, we will import the `handlers` package in the `main.go` file and call the `CreateMeasurements()` function.

`~/projects/go-frameworks-eval/src//main.go`
```
import (
	"github.com/labstack/echo/v4"
	"madronetek.com/go-frameworks-eval/cmd/handlers"
	"madronetek.com/go-frameworks-eval/cmd/storage"
  )
  
  func main() {
	e := echo.New()
	e.GET("/", handlers.Home)
	
	 storage.InitDB()

	// Routes
	// 
	e.POST("/users", handlers.CreateUser)
	// Add this line
	e.POST("measurements", handlers.CreateMeasurements)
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