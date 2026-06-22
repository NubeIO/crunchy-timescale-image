# Crunchy Timescale Image

Build scripts and documentation for creating custom Crunchy Postgres and pgBackRest container images compatible with the [Crunchy Postgres Operator](https://github.com/CrunchyData/postgres-operator).

## Prerequisites

- Docker (or Podman) installed on your build machine
- Access to the target container registry (e.g., Docker Hub, Quay.io, ECR, GCR)

## Determine the Correct Operator Version

Check which version of the Crunchy Postgres Operator is installed in your Kubernetes/OpenShift cluster:

```bash
# Via kubectl
kubectl get deployment -n postgres-operator postgres-operator -o jsonpath='{.spec.template.spec.containers[0].image}'
# Example output: registry.developers.crunchydata.com/crunchydata/postgres-operator:ubi8-5.5.0-0
# The tag is the version (e.g., ubi8-5.5.0-0)
```

## Clone the Postgres Operator Repository

Clone the repository and checkout the tag matching your installed operator version:

```bash
git clone https://github.com/CrunchyData/postgres-operator.git
cd postgres-operator
git checkout <operator-version-tag>   # e.g., v5.5.0
```

All Dockerfiles and build scripts are under the `components/` directory.

## Building the PostgreSQL Image

```bash
cd components/image-postgres
```

Read the `README.md` inside this folder for full details. The key steps are:

1. Open `Dockerfile.postgres` and adjust the `FROM` base image and `POSTGRES_VERSION` version if needed.
2. Build the image using the instructions in the README.

## Building the pgBackRest Image

```bash
cd components/image-pgbackrest
```

Read the `README.md` inside this folder for full details. Key considerations:

1. Choose a pgBackRest version compatible with your PostgreSQL version. Refer to the [pgBackRest release compatibility](https://pgbackrest.org/release.html).
2. Open the Dockerfile (typically `Dockerfile.pgbackrest`) and adjust the `PGBACKREST_VERSION` as needed.
3. Build the image following the README instructions.

## Pushing Images

Push both images to your container registry and reference them in your PostgresCluster custom resource:
