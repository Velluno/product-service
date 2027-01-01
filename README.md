# product-service

Empty, independently deployable Spring Boot service for Velluno. It has no business endpoints yet.
It is independent of the existing `backoffice/` example and has its own database.

**Authentication and authorization are not implemented.** Do not expose this service to untrusted
networks or use it for production workloads. Helm ingress is disabled by default.

## Run and test

Use Java 21 and provide a PostgreSQL database owned by this service. Flyway runs on startup; no
application migrations exist yet. Set `DB_URL` to a JDBC URL such as
`jdbc:postgresql://<host>:5432/<database>`, and supply `DB_USERNAME` and `DB_PASSWORD` through a
secure local environment or secret manager. A database connection is required to start.

```sh
./mvnw verify
./mvnw spring-boot:run
```

Tests use an isolated in-memory database and need no PostgreSQL connection. Each instance listens
on port 8080 by default; override `SERVER_PORT` when running multiple services locally. Actuator
probes are at `/actuator/health/liveness` and `/actuator/health/readiness`; OpenAPI is available at
`/v3/api-docs` and Swagger UI at `/swagger-ui/index.html`. Readiness fails when the database is unavailable.

GitHub Actions runs `./mvnw -B verify` when a pull request is opened or updated and on pushes to
`main`. The workflow builds and tests only; it does not publish an image or deploy the service.

## Container and Kubernetes

```sh
docker buildx build --platform linux/amd64 -t docker.io/lazycomputing/product-service:<version> --push .
helm upgrade --install product-service ./helm/product-service -n vl --kube-context solobit --set image.tag=<version>
```

Before deploying, provision a service-owned PostgreSQL database and an existing Kubernetes Secret
named `product-service-database` in the target namespace. It must contain `url`, `username`, and
`password` keys. Set `database.secretName` to use a different Secret. Manage credentials outside
Git. The chart provides a ClusterIP service and a disabled-by-default ingress; enabling ingress
does not add authentication. The optional ingress path is only a placeholder until APIs exist.
TLS is terminated upstream by Cloudflare.

This local Git repository has no GitHub remote yet. Create a separate repository under
`Velluno/product-service` later and configure its remote before pushing.
