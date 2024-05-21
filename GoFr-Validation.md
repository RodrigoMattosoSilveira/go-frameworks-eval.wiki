# Create a User
# Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$ curl -X POST --json '{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein123"}' localhost:9000/user
{"data":{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:26:56-07:00"}}
```

## Use mysql to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user where id = 15;
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| id | name            | email             | password    | created_at          | updated_at          | active |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| 15 | Albert Einstein | einstein@mail.com | einstein123 | 2024-05-20 18:26:56 | 2024-05-20 18:26:56 | yes    |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
1 row in set (0.01 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:9000/User/1 endpoint with the following request body.

```
{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein123"}
```

If the user is read successfully, you will get the following response.

```
{
    "data": {
        "id": 16,
        "name": "Albert Einstein",
        "email": "einstein@mail.com",
        "password": "einstein123",
        "active": "yes",
        "created_at": "2024-05-20T18:30:19-07:00",
        "updated_at": "2024-05-20T18:30:19-07:00"
    }
}
```
# Read a User
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X GET  localhost:9000/user/15
$ curl -X GET  localhost:9000/user/15
{"data":{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:26:56-07:00"}}
```

## Use mysql to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user where id = 15;
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| id | name            | email             | password    | created_at          | updated_at          | active |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| 15 | Albert Einstein | einstein@mail.com | einstein123 | 2024-05-20 18:26:56 | 2024-05-20 18:26:56 | yes    |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
1 row in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a GET request to the http://localhost:9000/User/15 endpoint with the following request body.

```
No Input
```

If the user is read successfully, you will get the following response.

```
{
    "data": {
        "id": 15,
        "name": "Albert Einstein",
        "email": "einstein@mail.com",
        "password": "einstein123",
        "active": "yes",
        "created_at": "2024-05-20T18:26:56-07:00",
        "updated_at": "2024-05-20T18:26:56-07:00"
    }
}
```
# Read many Users
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
```
$  curl -X GET  localhost:9000/user
$ curl -X GET  localhost:9000/user
{"data":[{"id":1,"name":"Jonny Danada","email":"danada@mail.com","password":"danadona","active":"yes","created_at":"2024-05-12T11:28:14-07:00","updated_at":"2024-05-14T14:53:03-07:00"},{"id":2,"name":"John Doe","email":"john@mail.com","password":"password","active":"yes","created_at":"2024-05-12T13:43:20-07:00","updated_at":"2024-05-12T13:43:20-07:00"},{"id":3,"name":"John Doe","email":"john@mail.com","password":"password","active":"yes","created_at":"2024-05-13T18:03:01-07:00","updated_at":"2024-05-13T18:03:01-07:00"},{"id":4,"name":"John Doe","email":"john@mail.com","password":"password","active":"yes","created_at":"2024-05-13T19:43:15-07:00","updated_at":"2024-05-13T19:43:15-07:00"},{"id":5,"name":"","email":"","password":"","active":"yes","created_at":"2024-05-18T09:50:06-07:00","updated_at":"2024-05-18T09:50:06-07:00"},{"id":6,"name":"","email":"","password":"","active":"yes","created_at":"2024-05-18T09:54:13-07:00","updated_at":"2024-05-18T09:54:13-07:00"},{"id":7,"name":"","email":"","password":"","active":"yes","created_at":"2024-05-18T09:56:04-07:00","updated_at":"2024-05-18T09:56:04-07:00"},{"id":8,"name":"Maria Safada","email":"safada@mail.com","password":"safadinha","active":"yes","created_at":"0001-01-01T00:00:00Z","updated_at":"0001-01-01T00:00:00Z"},{"id":9,"name":"Maria Safada","email":"safada@mail.com","password":"safadinha","active":"yes","created_at":"0001-01-01T00:00:00Z","updated_at":"0001-01-01T00:00:00Z"},{"id":10,"name":"Maria Safada","email":"safada@mail.com","password":"safadinha","active":"yes","created_at":"0001-01-01T00:00:00Z","updated_at":"0001-01-01T00:00:00Z"},{"id":11,"name":"Maria Safada","email":"safada@mail.com","password":"safadinha","active":"yes","created_at":"0001-01-01T00:00:00Z","updated_at":"0001-01-01T00:00:00Z"},{"id":12,"name":"Maria Safada","email":"safada@mail.com","password":"safadinha","active":"yes","created_at":"0001-01-01T00:00:00Z","updated_at":"0001-01-01T00:00:00Z"},{"id":13,"name":"Maria Safadona","email":"safadona123@mail.com","password":"safadonhissima123","active":"yes","created_at":"2024-05-19T13:28:32-07:00","updated_at":"2024-05-19T17:51:56-07:00"},{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:26:56-07:00"},{"id":16,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:30:19-07:00","updated_at":"2024-05-20T18:30:19-07:00"}]}
```

## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:
mysql> select * from user;
+----+-----------------+----------------------+-------------------+---------------------+---------------------+--------+
| id | name            | email                | password          | created_at          | updated_at          | active |
+----+-----------------+----------------------+-------------------+---------------------+---------------------+--------+
|  1 | Jonny Danada    | danada@mail.com      | danadona          | 2024-05-12 11:28:14 | 2024-05-14 14:53:03 | yes    |
|  2 | John Doe        | john@mail.com        | password          | 2024-05-12 13:43:20 | 2024-05-12 13:43:20 | yes    |
|  3 | John Doe        | john@mail.com        | password          | 2024-05-13 18:03:01 | 2024-05-13 18:03:01 | yes    |
|  4 | John Doe        | john@mail.com        | password          | 2024-05-13 19:43:15 | 2024-05-13 19:43:15 | yes    |
|  5 |                 |                      |                   | 2024-05-18 09:50:06 | 2024-05-18 09:50:06 | yes    |
|  6 |                 |                      |                   | 2024-05-18 09:54:13 | 2024-05-18 09:54:13 | yes    |
|  7 |                 |                      |                   | 2024-05-18 09:56:04 | 2024-05-18 09:56:04 | yes    |
|  8 | Maria Safada    | safada@mail.com      | safadinha         | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 | yes    |
|  9 | Maria Safada    | safada@mail.com      | safadinha         | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 | yes    |
| 10 | Maria Safada    | safada@mail.com      | safadinha         | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 | yes    |
| 11 | Maria Safada    | safada@mail.com      | safadinha         | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 | yes    |
| 12 | Maria Safada    | safada@mail.com      | safadinha         | 0000-00-00 00:00:00 | 0000-00-00 00:00:00 | yes    |
| 13 | Maria Safadona  | safadona123@mail.com | safadonhissima123 | 2024-05-19 13:28:32 | 2024-05-19 17:51:56 | yes    |
| 14 | Maria Safadona  | safadona@mail.com    | safadonhissima    | 2024-05-19 13:37:20 | 2024-05-19 15:26:06 | no     |
| 15 | Albert Einstein | einstein@mail.com    | einstein123       | 2024-05-20 18:26:56 | 2024-05-20 18:26:56 | yes    |
| 16 | Albert Einstein | einstein@mail.com    | einstein123       | 2024-05-20 18:30:19 | 2024-05-20 18:30:19 | yes    |
+----+-----------------+----------------------+-------------------+---------------------+---------------------+--------+
16 rows in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a GET request to the http://localhost:9000/user endpoint with the following request body.

```
No Input
```

If the user is read successfully, you will get the following response.

```
{
    "data": [
   {
        "id": 1,
        "name": "Jonny Danada",
        "email": "danada@mail.com",
        "password": "danadona",
        "created_at": "2024-05-12T11:28:14-07:00",
        "updated_at": "2024-05-14T14:53:03-07:00"
    }, ...
   ]
}
```
# Insert a User record
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
$ curl -X POST --json '{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein123"}' localhost:9000/user
{"data":{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:26:56-07:00"}}
```
## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user where id = 15;;
```
mysql> select * from user where id = 15;
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| id | name            | email             | password    | created_at          | updated_at          | active |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| 15 | Albert Einstein | einstein@mail.com | einstein123 | 2024-05-20 18:26:56 | 2024-05-20 18:26:56 | yes    |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
1 row in set (0.00 sec)
```
# Insert a User record
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
$ curl -X POST --json '{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein123"}' localhost:9000/user
{"data":{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein123","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:26:56-07:00"}}
```
## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:
```
mysql> select * from user where id = 15;;
```
mysql> select * from user where id = 15;
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| id | name            | email             | password    | created_at          | updated_at          | active |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| 15 | Albert Einstein | einstein@mail.com | einstein123 | 2024-05-20 18:26:56 | 2024-05-20 18:26:56 | yes    |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
1 row in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:9000/user endpoint with the following request body.

```
{"name": "Issak Newton", "email": "newton@mail.com", "password": "newton123"}
```

If the user is read successfully, you will get the following response.

```
{
    "data": {
        "id": 17,
        "name": "Issak Newton",
        "email": "newton@mail.com",
        "password": "newton123",
        "active": "yes",
        "created_at": "2024-05-20T18:58:26-07:00",
        "updated_at": "2024-05-20T18:58:26-07:00"
    }
}
```
# Update a User record
## Using cURL
This is the simplest way. With the server running, execute the following command at a terminal window:
the command line:
$ curl -X PUT --json '{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein456"}' localhost:9000/user/15
{"data":{"id":15,"name":"Albert Einstein","email":"einstein@mail.com","password":"einstein456","active":"yes","created_at":"2024-05-20T18:26:56-07:00","updated_at":"2024-05-20T18:59:49-07:00"}}
```
## Use `mysql` to inspect it
With the server running, and `mysql` running on its own terminal window:

```
mysql> select * from user where id = 15;
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| id | name            | email             | password    | created_at          | updated_at          | active |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
| 15 | Albert Einstein | einstein@mail.com | einstein456 | 2024-05-20 18:26:56 | 2024-05-20 18:59:49 | yes    |
+----+-----------------+-------------------+-------------+---------------------+---------------------+--------+
1 row in set (0.00 sec)
```
## Using a Web browser
Last but not least, you can use one of the many Online REST API Testing Tools; I used [REQBIN](https://reqbin.com/]. You can test the API by sending a POST request to the http://localhost:9000/user endpoint with the following request body.

```
{"name": "Albert Einstein", "email": "einstein@mail.com", "password": "einstein789"}
```

If the user is updated successfully, you will get the following response.

```
{
    "data": {
        "id": 15,
        "name": "Albert Einstein",
        "email": "einstein@mail.com",
        "password": "einstein789",
        "active": "yes",
        "created_at": "2024-05-20T18:26:56-07:00",
        "updated_at": "2024-05-20T19:01:53-07:00"
    }
}
```