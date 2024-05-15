To update a measurements record you will:
* Write the `UpdateMeasurementsDb` function in the `usersDb.go` file;
* Write new the `UpdateMeasurementsHandler function in the `handleUsers.go` file.
* Add a route to call the `UpdateMeasurementsHandler` handler in `main.go`;
* Validate the work;

* Write the `UpdateMeasurementsDb` function;
To update `measurement` record create a new function called UpdateMeasurementsDb in the measurementsDb.go file.

`~/projects/go-frameworks-eval/src/cmd/repositories/measurementsDb.go`
```
...

func UpdateMeasurementsDb(measurements models.Measurements, id int64) (models.Measurements, error) {
	db := storage.GetDB()

	// TODO only update a measurements record for a user that already has one
	// select exists (select * from measurements where user_id = measurements.UserId);
	// 
	sqlStatement := `
	UPDATE measurements 
	SET 
	  weight = ?, 
	  height = ?, 
	   body_fat = ?
	WHERE user_id = ?`
	_, err := db.Exec(sqlStatement, measurements.Weight, measurements.Height, measurements.BodyFat, id)
	if err != nil {
	  return measurements, err
	}
  
	row := db.QueryRow("SELECT * FROM measurements WHERE user_id = ?", id)
	if err := row.Scan(&measurements.Id, &measurements.UserId, &measurements.Weight, &measurements.Height, &measurements.BodyFat, &measurements.CreatedAt, &measurements.UpdatedAt); err != nil {
	  if err == sql.ErrNoRows {
		return measurements, fmt.Errorf("user_id %d: no such measurements", measurements.UserId)
	  }
	
	  return measurements, fmt.Errorf("user_id %d: %v", measurements.UserId, err)
	}
  
	return measurements, nil
  }
...
```

* Write new the `UpdateMeasurementsHandler` function
`~/projects/go-frameworks-eval/src/cmd/handlers/handlerUsers.go`
```
...
func UpdateMeasurementsHandler(c echo.Context) error {
	id := c.Param("id")
  
	idInt, err := strconv.ParseInt(id, 10, 64)
	if err != nil {
	  return c.JSON(http.StatusInternalServerError, err.Error())
	}
  
	measurements := models.Measurements{}
	c.Bind(&measurements)
	updatedMeasurements, err := repositories.UpdateMeasurementsDb(measurements, idInt)
	if err != nil {
	  return c.JSON(http.StatusInternalServerError, err.Error())
	}
	return c.JSON(http.StatusOK, updatedMeasurements)
}
```

`UpdateMeasurementsHandler` will take the `id` parameter from the URL and use it to update the measurements in the database. Note the requirements to convert the id parameter to an `int64` before we can use it to update the measurements.

# Add a `route` to handle `updating an `measurements`
In the main.go file, you will add a `route` to handle `updating an `measurements`

`~/projects/go-frameworks-eval/src/main.go`
```
...
func main(){
...
  e.PUT("/measurements/:id", handlers.UpdateMeasurementsHandler)
...
```
}

# Validate the work
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$ curl -X PUT  --json '{"weight": "172.4", "height": "5.9", "body_fat": "10.0"}' localhost:8080/users/1
{"id":1,"name":"Jonny Danado","email":"danado@mail.com","password":"danadao","created_at":"2024-05-12T11:28:14Z","updated_at":"2024-05-14T21:45:58Z"}
```

## Use mysql to inspect it
With the server running, and `mysq` running on its own terminal window:
```
mysql> select * from measurements;
+----+----------+---------------+----------+---------------------+---------------------+
| id | name     | email         | password | created_at          | updated_at          |
+----+----------+---------------+----------+---------------------+---------------------+
|... |  ....... | ............. | ........ | ................... | ................... |
| 15 | John Doe | john@mail.com | password | 2024-05-12 11:04:03 | 2024-05-12 11:04:03 |
+----+----------+---------------+----------+---------------------+---------------------+
mysql> 
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a PUT request to the `http://localhost:8080/measurements/1` endpoint with the following request body.

```
{
  "weight": "172.4", 
  "height": "5.9", 
  "body_fat": "10.0"
}
```

If the measurements is created successfully, you will get the following response.

```
{
    "id": 1,
    "user_id: "1",
    "weight": "172.4", 
    "height": "5.9", 
    "body_fat": "10.0"
    "created_at": "2024-05-12T11:28:14Z",
    "updated_at": "2024-05-14T21:47:35Z"
}
```
