# Handlers
`GoFr` routes `HTTP Requests` to methods in this layer. We define one artifact:
* `User`, logic to handle `CRUD` `HTTP Requests`;

## `User` Handler logic 
It consists of:
* a local structure, `handler`;
* a factory that returns an address of a structure, `handler`, with the injected address of the corresponding `CRUD` handling logic in the `service` layer;
* The methods to implement `the routed calls`;


`~/projects/go-frameworks-eval/src/cmd/service/user.go`
```
...

type service struct{}

// New is a factory function for store layer that returns an interface type, RepositoryInt
func New() UserInt {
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