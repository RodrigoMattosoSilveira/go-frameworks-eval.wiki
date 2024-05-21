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