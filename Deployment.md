This guide covers how to deploy Egemond to Google App Engine.

## Google App Engine
First, create a file `app.yaml` with the default configuration listed below that includes all settings required to run the app. Make sure to replace `{MongoDB connection string}` and `{JWT secret}` placeholders with their respective values.

```
runtime: nodejs18
instance_class: F1
env_variables:
  DB_CONNECTION_STRING: "{MongoDB connection string}"
  JWT_SECRET: "{JWT secret}"
  ENVIRONMENT: "production"
handlers:
- url: /.*
  secure: always
  script: auto
```

> For more information about the app.yaml configuration file, see the [official documentation](https://cloud.google.com/appengine/docs/standard/reference/app-yaml?tab=node.js).

Before you continue, make sure that [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) is installed.

To deploy the app, run `gcloud app deploy`.

To specify the app version, run `gcloud app deploy --version={VERSION}` and replace `{VERSION}` placeholder with the version of your choice. If you don't specify the version, it will be generated automatically.