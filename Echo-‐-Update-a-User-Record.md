To update the user you will:
* Write the `UpdateUserDb` function in the `usersDb.go` file;
* Write new the `UpdateUserHandler` function in the `handleUsers.go` file.
* Add a route to call the `UpdateUserHandler.go` in `main.go`;
* Validate the work;

* Write the `UpdateUser` function;
To update the user create a new function called UpdateUserDb in the usersDb.go file.

`~/projects/go-frameworks-eval/src/cmd/repositories/usersDb.go`
```
...
func UpdateUserDb(user models.User, id int64) (models.User, error) {
	db := storage.GetDB()

	// MySQL
	sqlStatement := `
	UPDATE user 
	SET 
		name = ?, 
		email = ?, 
		password = ?
	WHERE id = ?`
	_, err := db.Exec(sqlStatement, user.Name, user.Email, user.Password, id)
	if err != nil {
		return user, err
	}


	row := db.QueryRow("SELECT * FROM user WHERE id = ?", id)
	if err := row.Scan(&user.Id, &user.Name, &user.Email, &user.Password, &user.CreatedAt, &user.UpdatedAt); err != nil {
		if err == sql.ErrNoRows {
			return user, fmt.Errorf("id %d: no such user", user.Id)
		}
	
		return user, fmt.Errorf("id %d: %v", user.Id, err)
	}

	return user, nil
}

...
```

* Write new the `HandleUpdateUser` function
`~/projects/go-frameworks-eval/src/cmd/handlers/handlerUsers.go`
```
...
func UpdateUserHandler(c echo.Context) error {
	id := c.Param("id")

	idInt, err := strconv.ParseInt(id, 10, 64)
	if err != nil {
		return c.JSON(http.StatusInternalServerError, err.Error())
	}

	user := models.User{}
	c.Bind(&user)
	updatedUser, err := repositories.UpdateUserDb(user, idInt)
	if err != nil {
		return c.JSON(http.StatusInternalServerError, err.Error())
	}
	return c.JSON(http.StatusOK, updatedUser)
}
...
```

`UpdateUserHandler` will take the `id` parameter from the URL and use it to update the user in the database. Note the requirements to convert the id parameter to an `int64` before we can use it to update the user.

# Add a `route` to handle `updating an `user`
In the main.go file, you will add a `route` to handle `updating an `user`

`~/projects/go-frameworks-eval/src/main.go`
```
...
func main(){
...
  e.PUT("/users/:id", handlers.handleUpdateUser)
...
```
}

# Validate the work
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$ curl -X PUT  --json '{"name": "Jonny Danado", "email": "danado@mail.com", "password": "danadao"}' localhost:8080/users/1
{"id":1,"name":"Jonny Danado","email":"danado@mail.com","password":"danadao","created_at":"2024-05-12T11:28:14Z","updated_at":"2024-05-14T21:45:58Z"}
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
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a PUT request to the `http://localhost:8080/users/1` endpoint with the following request body.

```
{
   "name": "Jonny Danado", 
   "email": "danado@mail.com", 
   "password": "danadao"}
```

If the user is created successfully, you will get the following response.

```
{
    "id": 1,
    "name": "Jonny Danado",
    "email": "danado@mail.com",
    "password": "danadao",
    "created_at": "2024-05-12T11:28:14Z",
    "updated_at": "2024-05-14T21:47:35Z"
}
```
