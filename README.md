# implement-minio-java-quarkus

Example REST API that uploads and lists files in an S3-compatible object store ([MinIO](https://min.io/)) using [Quarkus](https://quarkus.io/) and Java.

[![Build](https://github.com/akhidnukhlis/implement-minio-java-quarkus/actions/workflows/build.yml/badge.svg)](https://github.com/akhidnukhlis/implement-minio-java-quarkus/actions/workflows/build.yml) ![Java](https://img.shields.io/badge/Java-11+-orange) ![Quarkus](https://img.shields.io/badge/Quarkus-2.16-blue) ![MinIO](https://img.shields.io/badge/MinIO-S3-red)

## Features

- Upload a file to a MinIO bucket (`multipart/form-data`)
- List the objects stored in the bucket
- Typed configuration via `application.properties`
- Health check endpoint (SmallRye Health)
- Dockerfiles for JVM and native builds

## Tech stack

| Component | Version |
|-----------|---------|
| Quarkus | 2.16.6.Final |
| MinIO Java client (`quarkus-minio`) | 2.10.3 |
| RESTEasy + Jackson | via Quarkus BOM |
| Build tool | Maven (wrapper included) |

## Project structure

```
src/main/java/akhid/development
├── config        # S3 / MinIO client configuration
├── controller    # REST endpoints
└── service       # MinIO upload and listing logic
```

## Prerequisites

- JDK 11 or newer
- Docker (to run MinIO locally)

Start MinIO and create the `bucket-dev` bucket:

```shell
docker compose up -d
```

The MinIO console is at http://localhost:9001 (user `root`, password `password`).

## Configuration

Edit `src/main/resources/application.properties`:

```properties
quarkus.http.port=8078
minio.url=http://localhost:9002
minio.access-key=root
minio.secret-pass=password
minio.bucket=bucket-dev
```

> Do not commit real credentials. Override them with environment variables
> (for example `MINIO_ACCESS_KEY`, `MINIO_SECRET_PASS`) in any real deployment.

## Running in dev mode

```shell
./mvnw compile quarkus:dev
```

The Dev UI is available in dev mode only at http://localhost:8078/q/dev/.

## API

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/bucket/files/upload` | Upload a file (`multipart/form-data`) |
| `GET`  | `/bucket/files` | List files in the bucket |
| `GET`  | `/q/health` | Health check |

Example:

```shell
curl -F "file=@./example.png" http://localhost:8078/bucket/files/upload
curl http://localhost:8078/bucket/files
```

## Packaging

```shell
./mvnw package                              # quarkus-run.jar in target/quarkus-app/
./mvnw package -Dquarkus.package.type=uber-jar
./mvnw package -Pnative                     # native executable (GraalVM)
./mvnw package -Pnative -Dquarkus.native.container-build=true
```

Run the JVM build with `java -jar target/quarkus-app/quarkus-run.jar`.

## Related

- [implementation-minio-gcs-golang](https://github.com/akhidnukhlis/implementation-minio-gcs-golang): the same idea in Go

## License

This project is licensed under the [MIT License](LICENSE).
