## STEP 1: Create a PostgreSQL database

While SonarQube can run in a Docker container without an external database, all data is lost when the container is removed. This might be fine for quick development scans, but to keep analysis history over time, it’s best to use an external database — even for local setups.

In this tutorial, we’ll use a PostgreSQL database via its Docker image. First, we need to create a Docker network to allow communication between the database, SonarQube, and later the SonarScanner.

In a linux terminal, with Docker installed use the above command to create a network called sqnet:

```bash
docker network create sqnet
``` 

Next, run the PostgreSQL container using the official image. This command sets a username and password, exposes the default port, and connects the container to the sqnet network:

```bash
docker run --name postgres  \
    -e POSTGRES_USER=root \
    -e POSTGRES_PASSWORD=Test12345 \
    -p 5432:5432 \
    --network sqnet \
    -d postgres
```