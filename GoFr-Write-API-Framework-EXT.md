The `GoFr` `OOTB` HTTP handling functionality is limited and renders it impractical. Let's take a look at a customized version.

# Architecture
The pipeline to handle HTTP commands consists of
* a `model` to define the `type` `GoFr` will use to handle the domain's `HTTP` request;
* a `repository` to handle interactions with the persistence layer;
* a `service` to handle middleware functionality, it will be passthrough in this example;
* a `handler` to marshal the `domain data` from the `HTTP request` into the `type`, to validate the `domain data`, and to establish the hooks required by `GoFr` to handle the domain's `HTTP requests`;
* One routing statement per supported HTTP command, POST{i}/GET/GET{i}/PUT{i}/DELETE{i};

# Model
[link]() to `Github` `User` model package

A few comments about the `User` type:
* CreatedAt - The RDMS adds it when it inserts the record;
* UpdatedAt - The RDMS adds it when it inserts the record, and updates when it updates any of the record's columns; 
* DeletedAt - The RDMS adds it when it deletes the record; used by filters selecting only active record(s);

# Repository
The `repository` package hosts two artifacts:
We define two structures:
* `RepositoryUserInt` exposes the interface required by `GoFr`;
* `User`, logic to handle interactions with the `RDMS`;

## `RepositoryUserInt` interface
[link]() to Github `RepositoryUserInt` interface file

## `User` logic 
It consists of:
* a local structure, `repository`;
* one method per supported HTTP command, Creaste/Gry/GetById/Update/Delete; these methods, each implementing one of the RepositoryUserInt interface;
* a factory that returns an address of a structure, `repository`, with elements that implements the `RepositoryUserInt` interface;

`~/projects/go-frameworks-eval/src/cmd/repositoty/user.go`
```
...

type repository struct{}

// New is a factory function for store layer that returns an interface type, RepositoryInt
func New() UserInt {
   return repository{}
}

// A RepositoryInt interface method
// inserts a record in the user table
func (repo repository) Create(ctx *gofr.Context, user *model.User) (*model.User, error) {
	panic("unimplemented")
}

// A RepositoryInt interface method
func (s repository) GetByID(ctx *gofr.Context, id int64) (*model.User, error) {
	panic("unimplemented")
}


// A RepositoryInt interface method
func (s repository) GetAll(ctx *gofr.Context) ([]model.User, error) {
	panic("unimplemented")
}

// A RepositoryInt interface method
func (s repository) Update(ctx *gofr.Context, order *model.User) (*model.User, error) {
	panic("unimplemented")
}

// A RepositoryInt interface method
func (s repository) Delete(ctx *gofr.Context, id int64) error {
	panic("unimplemented")
}

```
  
# Services
The `service` package hosts two artifacts:
We define two structures:
* `ServiceUserInt` exposes the interface required by `GoFr`;
* `Service`, unimplemented middleware logic;

`~/projects/go-frameworks-eval/src/cmd/services/interface.go`
```
package repository

import (
	"gofr.dev/pkg/gofr"

	"madronetek.com/go-frameworks-eval/cmd/model"
)

type RepositoryUserInt interface {
	Create(ctx *gofr.Context, user *model.User) (*model.User, error)
	GetAll(ctx *gofr.Context) ([]model.User, error)
	GetByID(ctx *gofr.Context, id int64) (*model.User, error)
	Update(ctx *gofr.Context, user *model.User) (*model.User, error)
	Delete(ctx *gofr.Context, id int64) error
}
```
package handlers

import "time"

type User struct {
  Id        int64     `json:"id"`
  Name      string    `json:"name"`
  Email     string    `json:"email"`
  Password  string    `json:"password"`
  CreatedAt time.Time `json:"created_at"`
  UpdatedAt time.Time `json:"updated_at"`
}
```

Configure `GoFr` to handle `HTTP` requests for `User`:
`~/projects/go-frameworks-eval/src/main.go`
ackage main

import (
	"fmt"
	"os"

	"log/slog"

	"gofr.dev/pkg/gofr"
	"madronetek.com/go-frameworks-eval/cmd/models"
)

func main() {

	// initialise gofr object
	app := gofr.New()

	// register route greet
	app.GET("/greet", func(ctx *gofr.Context) (interface{}, error) {
		return "Hello World!", nil
	})

	// AddRESTHandlers creates CRUD handles for the given entity
	err := app.AddRESTHandlers(&models.User{})
	if err != nil {
		return
	}
	slog.Info(fmt.Sprintf("Configured = %s CRUD handler", "user"))

	// Runs the server, it will listen on the default port 8000.
	// it can be over-ridden through configs
	app.Run()
}
```

# Read a User
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X GET  localhost:9000/User/1
{"data":{"id":1,"name":"Jonny Danada","email":"danada@mail.com","password":"danadona","created_at":"2024-05-12T11:28:14-07:00","updated_at":"2024-05-14T14:53:03-07:00"}}
```

## Use mysql to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user where id =1;
+----+--------------+-----------------+----------+---------------------+---------------------+
| id | name         | email           | password | created_at          | updated_at          |
+----+--------------+-----------------+----------+---------------------+---------------------+
|  1 | Jonny Danada | danada@mail.com | danadona | 2024-05-12 11:28:14 | 2024-05-14 14:53:03 |
+----+--------------+-----------------+----------+---------------------+---------------------+
1 row in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:9000/User/1 endpoint with the following request body.

```
No Input
```

If the user is read successfully, you will get the following response.

```
{
    "data": {
        "id": 1,
        "name": "Jonny Danada",
        "email": "danada@mail.com",
        "password": "danadona",
        "created_at": "2024-05-12T11:28:14-07:00",
        "updated_at": "2024-05-14T14:53:03-07:00"
    }
}
```
# Read many Users
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X GET  localhost:9000/User
{"data":[{"id":1,"name":"Jonny Danada","email":"danada@mail.com","password":"danadona","created_at":"2024-05-12T11:28:14-07:00","updated_at":"2024-05-14T14:53:03-07:00"},{"id":2,"name":"John Doe","email":"john@mail.com","password":"password","created_at":"2024-05-12T13:43:20-07:00","updated_at":"2024-05-12T13:43:20-07:00"},{"id":3,"name":"John Doe","email":"john@mail.com","password":"password","created_at":"2024-05-13T18:03:01-07:00","updated_at":"2024-05-13T18:03:01-07:00"},{"id":4,"name":"John Doe","email":"john@mail.com","password":"password","created_at":"2024-05-13T19:43:15-07:00","updated_at":"2024-05-13T19:43:15-07:00"},{"id":5,"name":"","email":"","password":"","created_at":"2024-05-18T09:50:06-07:00","updated_at":"2024-05-18T09:50:06-07:00"},{"id":6,"name":"","email":"","password":"","created_at":"2024-05-18T09:54:13-07:00","updated_at":"2024-05-18T09:54:13-07:00"},{"id":7,"name":"","email":"","password":"","created_at":"2024-05-18T09:56:04-07:00","updated_at":"2024-05-18T09:56:04-07:00"}]}
```

## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:
```
+----+--------------+-----------------+----------+---------------------+---------------------+
| id | name         | email           | password | created_at          | updated_at          |
+----+--------------+-----------------+----------+---------------------+---------------------+
|  1 | Jonny Danada | danada@mail.com | danadona | 2024-05-12 11:28:14 | 2024-05-14 14:53:03 |
|  2 | John Doe     | john@mail.com   | password | 2024-05-12 13:43:20 | 2024-05-12 13:43:20 |
|  3 | John Doe     | john@mail.com   | password | 2024-05-13 18:03:01 | 2024-05-13 18:03:01 |
|  4 | John Doe     | john@mail.com   | password | 2024-05-13 19:43:15 | 2024-05-13 19:43:15 |
|  5 |              |                 |          | 2024-05-18 09:50:06 | 2024-05-18 09:50:06 |
|  6 |              |                 |          | 2024-05-18 09:54:13 | 2024-05-18 09:54:13 |
|  7 |              |                 |          | 2024-05-18 09:56:04 | 2024-05-18 09:56:04 |
+----+--------------+-----------------+----------+---------------------+---------------------+
7 rows in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:9000/User/1 endpoint with the following request body.

```
No Input
```

If the user is read successfully, you will get the following response.

```
{
    "data": [{
        "id": 1,
        "name": "Jonny Danada",
        "email": "danada@mail.com",
        "password": "danadona",
        "created_at": "2024-05-12T11:28:14-07:00",
        "updated_at": "2024-05-14T14:53:03-07:00"
    }, {
        "id": 2,
        "name": "John Doe",
        "email": "john@mail.com",
        "password": "password",
        "created_at": "2024-05-12T13:43:20-07:00",
        "updated_at": "2024-05-12T13:43:20-07:00"
    }, {
        "id": 3,
        "name": "John Doe",
        "email": "john@mail.com",
        "password": "password",
        "created_at": "2024-05-13T18:03:01-07:00",
        "updated_at": "2024-05-13T18:03:01-07:00"
    }, {
        "id": 4,
        "name": "John Doe",
        "email": "john@mail.com",
        "password": "password",
        "created_at": "2024-05-13T19:43:15-07:00",
        "updated_at": "2024-05-13T19:43:15-07:00"
    }, {
        "id": 5,
        "name": "",
        "email": "",
        "password": "",
        "created_at": "2024-05-18T09:50:06-07:00",
        "updated_at": "2024-05-18T09:50:06-07:00"
    }, {
        "id": 6,
        "name": "",
        "email": "",
        "password": "",
        "created_at": "2024-05-18T09:54:13-07:00",
        "updated_at": "2024-05-18T09:54:13-07:00"
    }, {
        "id": 7,
        "name": "",
        "email": "",
        "password": "",
        "created_at": "2024-05-18T09:56:04-07:00",
        "updated_at": "2024-05-18T09:56:04-07:00"
    }]
}
```
# Insert a User record
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X POST --json '{"name": "Maria Safada", "email": "safada@mail.com", "password": "safadinha"}' localhost:9000/User
{"data":"User successfully created with id: 0"}
```
## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user;
+----+--------------+-----------------+-----------+---------------------+---------------------+
| id | name         | email           | password  | created_at          | updated_at          |
+----+--------------+-----------------+-----------+---------------------+---------------------+
|  . | ............ | ............... | ........  | ................... | ................... |
| 11 | Maria Safada | safada@mail.com | safadinha | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 |
+----+--------------+-----------------+-----------+---------------------+---------------------+
11 rows in set (0.00 sec)
```

# Shortcoming
There are two problems with this:
* The id returned in the curl statement, 0, is incorrect;
* `GoFr` inject zeros for the dates, preventing `MySql` to inject the default value

This limited `GoFr` `OOTB` HTTP handling functionality renders it impractical. Let's take a look at a customized version.