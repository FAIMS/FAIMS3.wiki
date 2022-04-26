# Building and configuring the web app

The build system uses environment variables to configure exactly how the web app
runs. This configuration is stored in `src/buildconfig.ts` for usage with the
app.

https://faimsproject.atlassian.net/wiki/spaces/FAIMS3/pages/137003009/FAIMS3+Web+App+build+environment+variables

As of 20220426:

To get a development version up, running off of dev.db.faims.edu.au and dev.conductor.faims.edu.au:
```{.bash}
$ source server_configs/dev.sh
```

For production servers, inspect the environment variables in above and https://github.com/FAIMS/FAIMS3-Docker
