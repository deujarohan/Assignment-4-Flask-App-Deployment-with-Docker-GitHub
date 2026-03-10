# Flask Docker CI Application

This project is a simple **Python Flask application** containerized with **Docker** and automated using **GitHub Actions**. The application uses **environment variables** to display messages and demonstrates a basic **DevOps workflow** including containerization, CI automation, and dependency updates.

## Features

- Flask web application with two routes:

  - `/` – Displays the value of `APP_MESSAGE`
  - `/health` – Displays the value of `APP_HEALTH`

- Environment variables managed using `.env`
- Containerized using **Docker**
- Local development using **Docker Compose**
- Automated CI workflow using **GitHub Actions**
- Automatic dependency updates using **Dependabot**

## Run the Application Locally

1. Clone the repository

```
git clone https://github.com/deujarohan/Assignment-4-Flask-App-Deployment-with-Docker-GitHub.git
cd <repository-folder>
```

2. Create a `.env` file

```
APP_MESSAGE=Hello from Docker Flask App
APP_HEALTH=Application is healthy
```

3. Build and run the container

```
docker compose up --build
```

## View the Application

Open your browser:

Home route

```
http://localhost:5000/
```

Health check route

```
http://localhost:5000/health
```

## CI/CD

- **GitHub Actions** automatically builds and runs the Docker container on push and pull requests.
- **Dependabot** checks weekly for updates to Python packages, Docker images, and GitHub Actions.

---

This project was created as part of a **DevOps assignment demonstrating containerization and CI automation**.
