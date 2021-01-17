The following table contains all the environment variables the server container accepts:

| Variable Name               | Variable Type | Description                                             | Required  | Default Value |
|:----------------------------|:--------------|:--------------------------------------------------------|:---------:|:-------------:|
| NODE_ENV                    |               | Server Node environment                                 |           | production    | 
| PORT                        |               | The port the server will listen on                      |           | 3000          |
| DOMAIN                      |               | The domain AgoraCloud will be accessed from             |           | -             |
| DATABASE_URI                |               | MongoDB connection URI                                  |           | -             |
| ADMIN_EMAIL                 |               | The email of the admin user created on first startup    |           | -             |
| ADMIN_PASSWORD              |               | The password of the admin user created on first startup |           | -             |
| JWT_ACCESS_SECRET           |               | The access token secret                                 |           | -             |
| JWT_ACCESS_EXPIRATION_TIME  |               | The access token expiration time in seconds             |           | -             |
| JWT_REFRESH_SECRET          |               | The refresh token secret                                |           | -             |
| JWT_REFRESH_EXPIRATION_TIME |               | The refresh token expiration time in seconds            |           | -             |
| SMTP_HOST                   |               | SMTP server host                                        |           | -             |
| SMTP_PORT                   |               | SMTP server port                                        |           | -             |
| SMTP_SECURE                 |               | SMTP server TLS                                         |           | false         |
| SMTP_USERNAME               |               | SMTP server username                                    |           | -             |
| SMTP_PASSWORD               |               | SMTP server password                                    |           | -             |
| KUBERNETES_NAMESPACE        |               | The Kubernetes namespace AgoraCloud is deployed in      |           | agoracloud    |
| KUBERNETES_STORAGE_CLASS    |               | The Kubernetes storage class to use for deployments     |           | default       |