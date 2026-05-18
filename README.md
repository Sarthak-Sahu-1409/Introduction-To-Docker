# docker-testapp

Beginner guide for running this Node.js + MongoDB app with Docker Compose.

## What Docker Runs

Docker Compose starts three containers:

- `app`: your Node.js Express app, built from the `Dockerfile`
- `mongo`: the MongoDB database
- `mongo-express`: a browser UI for viewing MongoDB

The app is available at:

```bash
http://localhost:5050
```

Mongo Express is available at:

```bash
http://localhost:8081
```

Mongo Express login:

```text
Username: admin
Password: qwerty
```

## Prerequisites

Install Docker Desktop first:

```text
https://www.docker.com/products/docker-desktop/
```

After installing, open Docker Desktop and wait until it says Docker is running.

To check Docker from the terminal:

```bash
docker --version
docker compose version
```

## Start The App

Open a terminal in this project folder:

```bash
cd path/to/docker-testapp
```

Build and start everything:

```bash
docker compose up --build
```

Keep this terminal open while using the app. You should see logs from the containers.

Then open the app in your browser:

```text
http://localhost:5050
```

## Start In The Background

If you do not want logs to keep taking over the terminal, run:

```bash
docker compose up --build -d
```

The `-d` means detached mode.

To see logs later:

```bash
docker compose logs -f
```

To see logs only for the app:

```bash
docker compose logs -f app
```

## Stop The App

Stop the containers:

```bash
docker compose down
```

This stops the app, MongoDB, and Mongo Express.

Your MongoDB data is stored in a Docker volume named `mongo_data`, so normal `docker compose down` will not delete your database.

## Reset The Database

Only run this if you want to delete the MongoDB data and start fresh:

```bash
docker compose down -v
```

Then start again:

```bash
docker compose up --build
```

## Useful Commands

List running containers:

```bash
docker compose ps
```

Rebuild after changing Docker files:

```bash
docker compose build
```

Start existing containers:

```bash
docker compose up
```

Stop containers without deleting them:

```bash
docker compose stop
```

Remove stopped containers for this project:

```bash
docker compose down
```

## Files In This Project

`Dockerfile` tells Docker how to build the Node.js app image.

`compose.yaml` tells Docker Compose how to run the app, MongoDB, and Mongo Express together.

`.dockerignore` prevents unnecessary files like `node_modules` and `.git` from being copied into the Docker image.

## Troubleshooting

If Docker says a port is already in use, another app is already using `5050`, `27017`, or `8081`. Stop the other app or change the port in `compose.yaml`.

If the app does not open immediately, MongoDB may still be starting. Wait a few seconds and refresh:

```text
http://localhost:5050
```

If you want to fully restart everything:

```bash
docker compose down
docker compose up --build
```

If Docker Desktop is closed, the commands will fail. Open Docker Desktop first, wait for it to finish starting, then run the commands again.
