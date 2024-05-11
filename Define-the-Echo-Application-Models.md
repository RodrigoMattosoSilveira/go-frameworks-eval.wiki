Define a new directory called `models` in the `cmd` directory. You will then write a new file called `user.go` inside the `models` directory.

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
