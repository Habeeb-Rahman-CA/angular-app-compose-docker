# Angular App with Docker Compose

A sample Angular application containerized using **Docker** and orchestrated with **Docker Compose**. This setup allows you to run the app without installing Node.js or Angular CLI locally.

## Features

* Runs Angular in a containerized environment
* Easy setup using Docker Compose
* Live reloading during development
* Ready for production build

## Prerequisites

* [Docker](https://www.docker.com/get-started) installed
* [Docker Compose](https://docs.docker.com/compose/install/) installed

## Project Structure

```
angular-docker-app/
│
├── Dockerfile
├── docker-compose.yml
├── package.json
├── angular.json
├── src/
│   └── app/
└── README.md
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone <repository_url>
cd angular-docker-app
```

### 2. Build the Docker image

```bash
docker-compose build
```

### 3. Run the Angular app

```bash
docker-compose up
```

* The app will be available at [http://localhost:4200](http://localhost:4200).
* Any changes in the `src/` folder will automatically reload the app in the container.

### 4. Stop the app

```bash
docker-compose down
```

This stops and removes the containers created by Docker Compose.

## Dockerfile Example

```dockerfile
# Use official Node image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the app
COPY . .

# Expose port for Angular
EXPOSE 4200

# Start Angular app
CMD ["ng", "serve", "--host", "0.0.0.0"]
```

## docker-compose.yml Example

```yaml
version: "3.9"
services:
  angular-app:
    build: .
    ports:
      - "4200:4200"
    volumes:
      - .:/app
      - /app/node_modules
    command: ng serve --host 0.0.0.0 --poll 2000
```

* `volumes` ensures live reloading works with your local files.
* `--poll 2000` is optional but helps Angular detect file changes inside Docker on some OS.

## Notes

* Make sure you have Angular CLI installed globally if you want to run commands outside Docker.
* This setup is ideal for development. For production, consider building the app and serving it with a lightweight web server like Nginx.
