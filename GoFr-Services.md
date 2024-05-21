# Services
We use this `HTTP request, a.k.a. `middleware`, layer for anything other than request specific tasks, as validation, and repository interactions. A good example is a `hybrid / synthetic` `HTTP request` requiring multiple repository interactions and assembling results prior to returning them to the `handler` layer. We will leave it as a passthrough for the sake of simplicity. The `service` package hosts two artifacts: 
We define two structures:
* `ServiceUserInt` exposes the interface required by `GoFr`;
* `Service`, middleware logic;

## Interface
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

## Service
Implements the interface 