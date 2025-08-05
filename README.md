# Introduction to SonarQube

SonarQube is a powerful open-source platform designed to continuously inspect and analyze code quality and security. It helps developers and teams detect bugs, vulnerabilities, code smells, and duplications early in the development lifecycle.

By integrating SonarQube into your workflow, you gain valuable insights that improve code maintainability, reduce technical debt, and enhance overall software reliability. SonarQube supports multiple programming languages and offers a rich web interface to review detailed analysis reports.

In this tutorial, you will learn how to set up SonarQube with a PostgreSQL database using Docker containers, run code scans using the SonarQube scanner, and interpret the results through the SonarQube UI.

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

## Step 4: Create a SonarQube Project

To run the SonarQube scanner on your code, you will first need to create a project token. There are many ways to create a token, but for this lab you will use the manual setup.

Click on the Manually icon on the bottom left.

![Manually](images/manually.png)

On the next page, create a project by following these steps:

1. Set the project display name to `temp`.
2. Set the project key to `temp` (this will happen by default).
3. Ensure the **main branch** is selected.
4. Press the **Next** button to continue.

> **Note:** If you get an error message, try again.

![Create Project](images/create.png)

Please select Use the global setting and then click on Create project.

![Global settings](images/global.png)

On the next page, where it asks how you want to analyze your repository, select the Locally option.

![Locally](images/locally.png)

In the next step, you will generate a token for your project.

## Step 5: Generate SonarQube Scanner Token

Before you can scan your code, you will need to generate a token. You can generate a token on the Analyze your project page at the Provide a token step.

Click the Generate button.

![Token](images/token.png)

Next, you will see the token that has been generated. You want to highlight the token text, copy it, and then paste it in a safe place. You will need it later to submit your scans.

Then click the Continue button.

![Continue](images/continue.png)

This will take you to a page where you will need to answer some questions about your project’s configuration, such as the language and the operating system (OS) used.

![Config](images/config.png)

For the selections, you must choose:

1. Other, (for JS, TS, Go, Python. PHP, …)
2. Linux
3. Copy

#### Important!

It is very important to copy this command to a safe place! You will see the command that is generated so that you can run the scanner on your code. This command is unique to your project.

Make sure that you save that command somewhere since you will be needing it in a future step!

## Step 6: Ready the SonarQube Scanner

It’s important to understand that the SonarQube server (which stores scan results and provides a UI) is separate from the SonarQube scanner (which performs the actual code analysis).

So far, you’ve:

- Created a PostgreSQL database for storing analysis results.
- Provisioned a SonarQube server (via Docker) to serve the web UI.

To get the SonarQube scanner to work, you can either install it locally or pull its docker image and run its docker container. In this tutorial, you will be pulling the docker image and running its docker container.

Pull the Docker image to have it available locally:

```bash
docker pull sonarsource/sonar-scanner-cli
```

> **Note:** If you skip this step, Docker will automatically download the image the first time you run the scanner. Pre-pulling saves time later.

For convenience, create an alias to simplify running the scanner:

```bash
alias sonar-scanner='docker run --rm -v "$(pwd):/usr/src" sonarsource/sonar-scanner-cli'
```

#### Explanation

```bash
    --rm: Automatically removes the container after it exits.
    -v "$(pwd):/usr/src": Mounts your current directory into the container at /usr/src.
    # This is where the scanner expects your source code to be.
    # You can use this alias on your local machine as well for seamless usage.
```

Now You're Ready to Scan!!!

Any arguments passed to sonar-scanner will be forwarded to the Docker container, allowing you to run SonarQube scans as if the tool was installed locally.

## Step 7: Running the Scanner

You now have everything you need to conduct a static analysis on the code. In the terminal, run the command you saved from “Step 5: Generate SonarQube Token.” It should look similar to the following:


```bash
### THIS IS AN EXAMPLE ONLY ### DO NOT PASTE THIS ###
    sonar-scanner \
       -Dsonar.projectKey=temp \
       -Dsonar.sources=. \
       -Dsonar.host.url=https://{YOUR SONARQUBE URL} \
       -Dsonar.login={YOUR PROJECT TOKEN}
```            

To run the scaner:

- Paste your own command from SonarQube that you generated in Step 5. Your command has all of the parameters, including the project token, to allow the scan to work. Do not use the example code above.

- Once you hit enter, the scanner starts a static analysis in your current project directory and will run for a while.


## Step 8: Exploring and Using the SonarQube UI

Once your code has been scanned by the SonarQube scanner, you can analyze the results in the SonarQube web UI.

#### What You Can Do in the SonarQube UI

##### View Overall Scan Results

- See a summary of your code’s quality status.
- Identify if the project passed or has issues.
- Click the “Launch SonarQube UI in Browser” button to open the report.

##### Investigate Security Hotspots

- Click on the number next to "Security Hotspots" to view detailed info.

![Hotspot](images/hotspot.png)

- SonarQube will guide you through four tabs:

| Tab Name            | Description                                                                 |
|---------------------|------------------------------------------------------------------------------|
| Where is the risk?  | Shows the exact line or section of code with a potential security issue.    |
| What’s the risk?    | Explains the nature of the security vulnerability.                          |
| Assess the risk     | Helps determine how serious or exploitable the issue is.                    |
| How can I fix it?   | Provides concrete guidance and code examples to resolve the issue.          |

![Tables](images/tables.png)


## Congratulations!

You’ve successfully set up SonarQube with PostgreSQL, run your first code analysis, and explored the results in the SonarQube UI.


## What’s Next?

- Apply the insights from the scan to improve your code quality and security.
- Integrate SonarQube scanning into your CI/CD pipelines for continuous monitoring.
- Explore advanced SonarQube features like custom quality gates, branch analysis, and pull request decoration.
- Keep your SonarQube server and scanner up to date to benefit from the latest improvements.

## Thank You for Following Along!

If you have any questions or want to share feedback, feel free to open an issue or reach out.

Happy coding!