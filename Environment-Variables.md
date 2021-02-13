The following table contains all the environment variables the server container accepts:

| Variable Name              | Variable Type          | Description                                                  | Required | Default Value  |                      Allowed Values                       |
| :------------------------- | :--------------------- | :----------------------------------------------------------- | :------: | :------------: | :-------------------------------------------------------: |
| NODE_ENV                   | string                 | Server Node environment                                      |          |  `production`  |                `development`, `production`                |
| PORT                       | number                 | The port the server will listen on                           |          |     `3000`     |                                                           |
| LOG_LEVEL                  | Comma delimited string | The server log level                                         |          | `'warn,error'` | Combination of `log`, `error`, `warn`, `debug`, `verbose` |
| DOMAIN                     | string                 | The domain AgoraCloud will be accessed from                  |    ✔     |       -        |                                                           |
| DATABASE_URI               | string                 | MongoDB connection URI                                       |    ✔     |       -        |                                                           |
| ADMIN_EMAIL                | string                 | The email of the admin user created on first startup         |    ✔     |       -        |                                                           |
| ADMIN_PASSWORD             | string                 | The password of the admin user created on first startup      |    ✔     |       -        |                                                           |
| JWT_ACCESS_SECRET          | string                 | The access token secret                                      |    ✔     |       -        |                                                           |
| JWT_REFRESH_SECRET         | string                 | The refresh token secret                                     |    ✔     |       -        |                                                           |
| SMTP_HOST                  | string                 | SMTP server host                                             |    ✔     |       -        |                                                           |
| SMTP_PORT                  | number                 | SMTP server port                                             |    ✔     |       -        |                                                           |
| SMTP_SECURE                | boolean                | SMTP server TLS                                              |    ✔     |       -        |                                                           |
| SMTP_USERNAME              | string                 | SMTP server username                                         |    ✔     |       -        |                                                           |
| SMTP_PASSWORD              | string                 | SMTP server password                                         |    ✔     |       -        |                                                           |
| KUBERNETES_NAMESPACE       | string                 | The Kubernetes namespace AgoraCloud is deployed in           |    ✔     |       -        |                                                           |
| KUBERNETES_STORAGE_CLASS   | string                 | The Kubernetes storage class to use for deployments          |    ✔     |       -        |                                                           |
| KUBERNETES_SERVICE_ACCOUNT | string                 | The Kubernetes service account used for the server container |    ✔     |       -        |                                                           |
