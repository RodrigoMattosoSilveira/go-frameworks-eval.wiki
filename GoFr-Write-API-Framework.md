`GoFr` architecture's enables the software engineer to avoid boiler plate logic out of the box, an important difference from `Echo`. Given a `Model` expressed as a `Go` `type`, and a configured `database`, `GoFr` implements all the logic required to support `HTTP` `CRUD` requests to the `type`.

Write the `User` model in the `models` folder:
`~/projects/go-frameworks-eval/src/models/user.go`
```
package models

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

# Read the User
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X GET  localhost:9000/User/1
{"data":{"id":1,"name":"Jonny Danada","email":"danada@mail.com","password":"danadona","created_at":"2024-05-12T11:28:14-07:00","updated_at":"2024-05-14T14:53:03-07:00"}}
```

## Use mysql to inspect it
With the server running, and `mysq` running on its own terminal window:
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

# Insert a User record
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X POST   localhost:9000/User/1
{"data":{"id":1,"name":"Jonny Danada","email":"danada@mail.com","password":"danadona","created_at":"2024-05-12T11:28:14-07:00","updated_at":"2024-05-14T14:53:03-07:00"}}
```
