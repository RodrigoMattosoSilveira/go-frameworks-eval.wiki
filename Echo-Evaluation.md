* [Install Echo](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Install-Echo)
* [Create the Echo API](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Create-the-Echo-API)
* [Write the Echo API Framework](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Write-the-Echo-API-Framework)
* [Connect with the MySQL Database](https://github.com/RodrigoMattosoSilveira/go-frameworks-eval/wiki/Connect-with-the-MySQL-Database)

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