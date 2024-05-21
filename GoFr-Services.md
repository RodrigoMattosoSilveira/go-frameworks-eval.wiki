# Services
We use this `HTTP request, a.k.a. `middleware`, layer for anything other than request specific tasks, as validation, and repository interactions. A good example is a `hybrid / synthetic` `HTTP request` requiring multiple repository interactions and assembling results prior to returning them to the `handler` layer. We will leave it as a passthrough for the sake of simplicity. The `service` package hosts two artifacts: 
We define two structures:
* `ServiceUserInt` exposes the interface required by `GoFr`;
* `Service`, middleware logic;

## Interface
`~/projects/go-frameworks-eval/src/cmd/services/interface.go`
```
package services

import (
	"gofr.dev/pkg/gofr"

	"madronetek.com/go-frameworks-eval/cmd/model"
)

type ServicesUserInt interface {
	Create(ctx *gofr.Context, user *model.User) (*model.User, error)
	GetAll(ctx *gofr.Context) ([]model.User, error)
	GetByID(ctx *gofr.Context, id int64) (*model.User, error)
	Update(ctx *gofr.Context, user *model.User) (*model.User, error)
	Delete(ctx *gofr.Context, id int64) error
}
```
## `User` Service logic 
It consists of:
* a local structure, `service`;
* a factory that returns an address of a structure, `service`, with field with the address of methods that implement the `ServiceUserInt` interface;
* The methods to implement `ServiceUserInt` interface;


`~/projects/go-frameworks-eval/src/cmd/service/user.go`
```
...

type service struct{}

// New is a factory function for store layer that returns an interface type, RepositoryInt
func New() RepositoryUserInt {
   return service{}
}

// A ServiceUserInt interface method - inserts a record in the user table
//
func (s service) Create(ctx *gofr.Context, order *model.User) (*model.User, error) {
	return s.store.Create(ctx, order)
}

// A ServiceUserInt interface method - reads all records in the user table
//
func (s service) GetAll(ctx *gofr.Context) ([]model.User, error) {
	return s.store.GetAll(ctx)
}

// A ServiceUserInt interface method - reads a record in the user table
//
func (s service) GetByID(ctx *gofr.Context, id int64) (*model.User, error) {
	return s.store.GetByID(ctx, id)
}

// A ServiceUserInt interface method - updates a record in the user table
//
func (s service) Update(ctx *gofr.Context, order *model.User) (*model.User, error) {
	return s.store.Update(ctx, order)
}

// A ServiceUserInt interface method - deletes a record in the user table
//
func (s service) Delete(ctx *gofr.Context, id int64) error {
	return s.store.Delete(ctx, id)
}

```