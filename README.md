# product-service

Empty, independently deployable Spring Boot service for Velluno. It has no business endpoints yet.
It is independent of the existing `backoffice/` example and has its own database.

**Authentication and authorization are not implemented.** Do not expose this service to untrusted
networks or use it for production workloads. Helm ingress is disabled by default.

## Run and test

Use Java 21 and Maven 3.9.9, and provide a PostgreSQL database owned by this service. Flyway runs on startup; no
application migrations exist yet. Set `DB_URL` to a JDBC URL such as
`jdbc:postgresql://<host>:5432/<database>`, and supply `DB_USERNAME` and `DB_PASSWORD` through a
secure local environment or secret manager. A database connection is required to start.

```sh
mvn verify
mvn spring-boot:run
```

Tests use an isolated in-memory database and need no PostgreSQL connection. Each instance listens
on port 8080 by default; override `SERVER_PORT` when running multiple services locally. Actuator
probes are at `/actuator/health/liveness` and `/actuator/health/readiness`; OpenAPI is available at
`/v3/api-docs` and Swagger UI at `/swagger-ui/index.html`. Readiness fails when the database is unavailable.

GitHub Actions runs `mvn -B verify` when a pull request is opened or updated and on pushes to
`main`. It publishes the verified JAR as a Docker image on main pushes and same-repository pull
requests; pull requests from forks build and test without publishing. Main images receive
`main-<short-sha>` and `latest` tags, while pull request images receive `pr-<number>` tags. Main
pushes also deploy the chart to Kubernetes.

Configure GitHub Actions variables `CONTAINER_REGISTRY` (for example, `docker.io`), `NAMESPACE`,
and `DOCKER_IMAGE_NAME`, plus secrets `DOCKER_HUB_USERNAME` and `DOCKER_HUB_TOKEN` with permission to push
the image. The workflow resolves Maven's `project.build.finalName`, exposes the JAR filename as a
build-job output, and transfers the JAR to the image build without rebuilding it. The uploaded
artifact is named `<artifactId>-<version>`.

Configure `KUBERNETES_URL` and `KUBERNETES_SECRET` GitHub Secrets for the service-account
Kubernetes context used by the deploy job. The workflow installs the `product-service` release in
the `tst` namespace with 2 replicas and the image repository/tag produced by the publish job.

## Container and Kubernetes

```sh
mvn -B verify
JAR_NAME="$(mvn -q -DforceStdout help:evaluate -Dexpression=project.build.finalName).jar"
docker buildx build --platform linux/amd64 --build-arg "JAR_FILE=target/$JAR_NAME" \
  -t docker.io/lazycomputing/product-service:<version> --push .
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
