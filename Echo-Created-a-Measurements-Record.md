You will take the following steps:
* Define a Measurements Repository
* Define the Measurements Handler
* Define the Measurements Created Route
* Validate the work

# Define a Measurements Repository
* Write a new file called measurementsDb.go` inside the `repositories` directory.

In the `userDb.go` file, write a new function called `CreateUser` that will create a new user in the database.

`~/projects/go-frameworks-eval/src/cmd/repositories/userDb.go`
```
package repositories

import (
	"database/sql"
	"fmt"
	"madronetek.com/go-frameworks-eval/cmd/models"
	"madronetek.com/go-frameworks-eval/cmd/storage"
)

func CreateMeasurementsDb(Measurements models.Measurements) (models.Measurements, error) {
	db := storage.GetDB()

	result, err := db.Exec("INSERT INTO Measurements (user_id, weight, height, body_fat) VALUES (?, ?, ?)", 
		Measurements.UserId, Measurements.Weight, Measurements.Height, Measurements.BodyFat)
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

# Define the User Handler
Write a new file called `handleUsers.go` inside the `handlers` directory; then define a new function called `CreateMeasurements` that will create a new measurement in the database.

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
$ curl -X PUT  --json '{"weight": 180.0, "height": 69, "body_fat": 10.0}' localhost:8080/measurements/1
{"id":3,"user_id":1,"weight":180,"height":69,"body_fat":10,"created_at":"2024-05-13T18:03:34Z","updated_at":"2024-05-14T18:48:22Z"}
```

## Use mysql to inspect it
With the server running, and `mysq` running on its own terminal window:
```
mysql> select * from measurements where user_id = 1;
+----+---------+--------+--------+----------+---------------------+---------------------+
| id | user_id | weight | height | body_fat | created_at          | updated_at          |
+----+---------+--------+--------+----------+---------------------+---------------------+
|  3 |       1 |    180 |     69 |       10 | 2024-05-13 18:03:34 | 2024-05-14 18:48:22 |
+----+---------+--------+--------+----------+---------------------+---------------------+
1 row in set (0.00 sec)
mysql> 
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:8080/measurements/1 endpoint with the following request body.

```
{
   "weight": 180.0, 
   "height": 69,
   "body_fat": 10.0
}
```

If the user is created successfully, you will get the following response.

```
{
   "id":3,
   "user_id":1,
   "weight":180,
   "height":69,
   "body_fat":10,
   "created_at":"2024-05-13T18:03:34Z",
   "updated_at":"2024-05-14T18:48:22Z"
}
```
