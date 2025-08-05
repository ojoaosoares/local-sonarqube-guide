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

## STEP 2: Setup SonarQube server

Now that the PostgreSQL database is running, let's start the SonarQube server and connect it to the database using a Docker container to avoid installing all the Java dependencies.

Use the following docker run command to run a SonarQube docker container on port 9000:

```bash
docker run -d \
  --name sonarqube \
  -p 9000:9000 \
  -e sonar.jdbc.url=jdbc:postgresql://postgres/postgres \
  -e sonar.jdbc.username=root \
  -e sonar.jdbc.password=Test12345 \
  --network sqnet \
  sonarqube
```

#### Explanation of Parameters

```bash
-e: Sets environment variables:
    sonar.jdbc.url: URL of the PostgreSQL database.
    sonar.jdbc.username: Database username.
    sonar.jdbc.password: Database password.
```

After that, use the following command to see if the two containers are up and running:

```bash
docker ps
```

## Step 3: Log in to SonarQube

Once you've confirmed that the SonarQube server container is running and port 9000 is properly exposed, the web interface will be accessible at:

```bash
http://localhost:9000
```

Use the default credentials to log in:

- Username: admin
- Password: admin

On first login, you will be prompted to change the admin password. Make sure to choose a secure one and store it safely.

Once you have finished resetting the password, you will be directed to the home page of SonarQube.