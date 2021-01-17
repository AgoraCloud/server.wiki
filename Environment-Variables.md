The following table contains all the environment variables the server container accepts:

| Variable Name               | Variable Type | Description                                             | Required  | Default Value |
|:----------------------------|:--------------|:--------------------------------------------------------|:---------:|:-------------:|
| NODE_ENV                    | string        | Server Node environment                                 |           | production    | 
| PORT                        | number        | The port the server will listen on                      |           | 3000          |
| DOMAIN                      | string        | The domain AgoraCloud will be accessed from             | ✔         | -             |
| DATABASE_URI                | string        | MongoDB connection URI                                  | ✔         | -             |
| ADMIN_EMAIL                 | string        | The email of the admin user created on first startup    | ✔         | -             |
| ADMIN_PASSWORD              | string        | The password of the admin user created on first startup | ✔         | -             |
| JWT_ACCESS_SECRET           | string        | The access token secret                                 | ✔         | -             |
| JWT_ACCESS_EXPIRATION_TIME  | number        | The access token expiration time in seconds             | ✔         | -             |
| JWT_REFRESH_SECRET          | string        | The refresh token secret                                | ✔         | -             |
| JWT_REFRESH_EXPIRATION_TIME | number        | The refresh token expiration time in seconds            | ✔         | -             |
| SMTP_HOST                   | string        | SMTP server host                                        | ✔         | -             |
| SMTP_PORT                   | number        | SMTP server port                                        | ✔         | -             |
| SMTP_SECURE                 | boolean       | SMTP server TLS                                         | ✔         | -             |
| SMTP_USERNAME               | string        | SMTP server username                                    | ✔         | -             |
| SMTP_PASSWORD               | string        | SMTP server password                                    | ✔         | -             |
| KUBERNETES_NAMESPACE        | string        | The Kubernetes namespace AgoraCloud is deployed in      |           | agoracloud    |
| KUBERNETES_STORAGE_CLASS    | string        | The Kubernetes storage class to use for deployments     |           | default       |