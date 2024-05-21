# Introduction
The routing is done in `main`, or a package thereof.

`~/projects/go-frameworks-eval/src/main.go`
```
func main() {

	...
        
        // Wire up the pipeline
	repo := repository.New()
	svc := service.New(repo)
	hdlr := handler.New(svc)

	//Define CRUD routes
	app.POST("/user", hdlr.Create)
	app.GET("/user", hdlr.GetAll)
	app.GET("/user/{id}", hdlr.GetByID)
	app.PUT("/user/{id}", hdlr.Update)
	app.DELETE("/user/{id}", hdlr.Delete)
	slog.Info(fmt.Sprintf("Configured = %s CRUD handler", "user"))

	...
        
	app.Run()
}
```