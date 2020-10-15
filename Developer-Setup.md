Resolver developer setup

This is a simple PostgreSQL instance separate from the chemcurator_django one.
```bash
docker run \
    --volume=postgresql:/var/lib/postgres/data \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=postgres \
    -e POSTGRES_DB=resolver \
    --name=postgresql_resolver \
    -p 5431:5432 \
    --detach \
    postgres:12.1
```