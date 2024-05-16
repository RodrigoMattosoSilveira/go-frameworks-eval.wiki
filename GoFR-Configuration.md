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

By default, `GoFr` starts `HTTP server` at port `8000`; in order to change that configure the `HTTP_PORT` environment variable. Similarly, to se the default application name, configure the APP_NAME environment variable. For example:

# configs/.env

APP_NAME=test-service
HTTP_PORT=9000GoFr simplifies configuration management by reading configuration via environment variables. Application code is decoupled from how configuration is managed as per the [12-factor](https://12factor.net/config)
To set configs create a configs directory in the project's root and add .env file.

Follow this directory structure within the GoFr project:

my-gofr-app/
├── configs/
│   ├── .local.env
│   ├── .dev.env
│   ├── .staging.env
│   └── .prod.env
├── main.go
└── ...
By default, GoFr starts HTTP server at port 8000, in order to change that we can add the config HTTP_PORT Similarly to Set the app-name user can add APP_NAME. For example:

# configs/.env

APP_NAME=test-service
HTTP_PORT=9000
# Configuring Environments in GoFr
`GoFr` uses an environment variable, `APP_ENV`, to determine the application's current environment and to guide `GoFr` to load the corresponding environment file.

## Example:
If APP_ENV is set to dev, GoFr will attempt to load the .dev.env file from the configs directory. If this file is not found, GoFr will default to loading the .env file.

In the absence of the APP_ENV variable, GoFr will first attempt to load the .local.env file. If this file is not found, it will default to loading the .env file.

For example, to run the application in the dev environment, use the following command:

APP_ENV=dev go run main.go
This approach ensures that the correct configurations are used for each environment, providing flexibility and control over the application's behavior in different contexts.