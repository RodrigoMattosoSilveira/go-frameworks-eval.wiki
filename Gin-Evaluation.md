# Points
Using the [A Step-by-step guide to creating production-ready APIs in Go with Gin and Gorm](https://www.honeybadger.io/blog/a-step-by-step-guide-to-creating-production-ready-apis-in-go-with-gin-and-gorm/) tutorial, a first glance and at the core, [Gin](https://gin-gonic.com/) is similar to `Echo` and `GoFr`. Fundamentally, the software engineer implements the following pattern:
  * Define models, describing the domain entities;
  * Define repositories, one per domain entity, to perform the domain entities' CRUD operations; all frameworks depend on 
  * Define services, one per domain entity, to perform the domain entities' middleware operations;
  * Define handlers, one per domain entity, to perform the domain entities' request/response operations;
  * Use dependency injection to thread each domain entity's repository, service, and handler;
  * Define routes, one per domain entity x CRUD operation;

The main distinguishing factor between the three is their contexts, where we find subtle differences to handle authentication, logging, etc. For instance:
* `GoFr` initializes the environment based on files at the `src/configs` directory, whereas `Echo` requires SWE work.
* `GoFr` initializes the database based on environment variables, whereas `Echo` requires SWE work.
* The `GoFr` context includes the database context, whereas `Echo` requires SWE work.

# Gin
* Using `CompileDaemon -recursive=true -directory="./projects/go-frameworks-eval/src"` to watch changes and rebuild the app
* `GORM's` migration creates a table with a name that is the plural of the model; I would prefer it to be the same name!
* `GORM's` migration adds a table column, `created_at`, which I did not plan on using.