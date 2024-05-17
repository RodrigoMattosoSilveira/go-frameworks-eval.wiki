# Introduction
`GoFr` simplifies configuration management by reading configuration via environment variables. Application logic is decoupled from how configuration is managed as per the [12-factor](https://12factor.net/config). `GoFr`'s convention is to use on of the `.env` files, underneath the `configs` directory in the project's root:

```
my-gofr-app/
├── configs/
│   ├── .local.env
│   ├── .dev.env
│   ├── .staging.env
│   └── .prod.env
├── main.go
└── ...
```

By default, `GoFr` starts `HTTP server` at port `8000`; in order to change that configure the `HTTP_PORT` environment variable. Similarly, to se the default application name, configure the APP_NAME environment variable. 

`GoFr` simplifies configuration management by reading configuration via environment variables. Application logic is decoupled from how configuration is managed as per the [12-factor](https://12factor.net/config). To set configs:
* create a `configs` directory in the `project's root`;
* add `.env` file, as above;

Follow this directory structure within the `GoFr` project:
```
my-gofr-app/
├── configs/
│   ├── .env
│   ├── .local.env
│   ├── .dev.env
│   ├── .staging.env
│   └── .prod.env
├── main.go
└── ...
```
By default, GoFr starts HTTP server at port 8000, in order to change that we can configure `Go's` `HTTP_PORT` environment variable; For example, to re-configure the `HTTP_PORT` and `APP_NAME` defaults, update `.env`, as follows:

`~/projects/go-frameworks-eval/src/configs/.env`
```
APP_NAME=test-service
HTTP_PORT=9000
```

# Configuring Environments in GoFr

## Example:
If APP_ENV is set to `dev`, GoFr will attempt to load the `.dev.env` file from the `configs` directory. `GoFr`:
* Sets its environment defaults;
* Overrides some environment variables with the values in `.env`, if present;
* Overrides some environment variables with the values in `.dev.env`, if present;

```
$ APP_ENV=dev go run .
INFO [17:20:37] Loaded config from file: ./configs/.env
INFO [17:20:37] Loaded config from file: ./configs/.dev.env
2024/05/16 17:20:37 INFO THIS_ENV = DEVELOPMENT
```

In the absence of the `APP_ENV` variable, GoFr will first attempt to load the `.local.env` file. If this file is not found, it will default to loading the `.env` file.
