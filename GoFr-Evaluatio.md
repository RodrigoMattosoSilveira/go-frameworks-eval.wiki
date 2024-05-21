This is an evaluation of [Golang's](https://go.dev/) [GoFr](https://gofr.dev/) framework using its [Quick Start](https://gofr.dev/docs/quick-start/introduction)

Points
* `gofr.New()` initializes the framework and handles various setup tasks like initializing `logger`, `metrics`, `datasources`, `etc` based on the `configs`, and it has default configs. This is a welcome [Convention_over_configuration](https://en.wikipedia.org/wiki/Convention_over_configuration);
`GoFr` architecture's enables the software engineer to avoid boiler plate logic out of the box, an important difference from `Echo`.
* `GoFr` documentation is scarce and I had to resort to mining the blogsphere for information about many implementation aspects;
* Once I got the main points from mine blogsphere mining, I found `GoFr`, ok to use.,