# Building and configuring the web app

The build system uses environment variables to configure exactly how the web app
runs. This configuration is stored in `src/buildconfig.ts` for usage with the
app.

The following environment variables are used for configuration:

* `REACT_APP_PRODUCTION_BUILD`: The enforces and overrides a number of settings
  which are relevant to a production system. Currently it requires the use of
  HTTPS, and disables the usage of test data. `REACT_APP_PRODUCTION_BUILD=true`
  is the only value you should set.
* `REACT_APP_USE_REAL_DATA`: This configures whether to include local test data
  in the system or not. `REACT_APP_USE_REAL_DATA=true` disables test data.
* `REACT_APP_USE_HTTPS`: This configures whether the directory should be
  connected via HTTP or HTTPS. To use HTTPS, use `REACT_APP_USE_HTTPS=true`.
* `REACT_APP_DIRECTORY_HOST`: This configures which domain name to use for the
  directory host. If not specified, currently it defaults to an internal testing
  IP address.
* `REACT_APP_DIRECTORY_PORT`: The port at which the directory couchdb runs at.
  Defaults to the default couchdb port, and in a production build defaults to
  port 443.
