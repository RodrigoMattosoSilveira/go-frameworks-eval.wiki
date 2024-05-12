Define a new directory called `models` in the `cmd` directory. You will then write a two new files called `user.go` and `measurements` inside the `models` directory.

These files will contain:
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

`/projects/go-frameworks-eval/src/cmd/models/user.go`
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

`/projects/go-frameworks-eval/src/cmd/models/measurements.go`
```
package models

import "time"

type Measurements struct {
  Id        int64       `json:"id"`
  UserId    int64       `json:"user_id"`
  Weight    float64     `json:"weight"`
  Height    float64     `json:"height"`
  BodyFat   float64     `json:"body_fat"`
  CreatedAt time.Time   `json:"created_at"`
  UpdatedAt time.Time   `json:"updated_at"`
}
```