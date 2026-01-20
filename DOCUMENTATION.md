**DevOps-Tracker** is a minimalist task management application written in Go. It serves as a proof-of-concept for a modern, automated CI/CD pipeline demonstrating GitFlow, containerization, and deployment.

## Architecture

* **Language:** Go (Golang) 1.25+
* **Frontend:** Server-Side Rendered HTML (using `html/template`) + PicoCSS
* **Container:** Docker (Multi-stage build)
* **Hosting:** Render (Cloud Platform)

##  CI/CD Pipeline Strategy

We utilize **GitHub Actions** for Continuous Integration and **Render** for Continuous Deployment. The pipeline is designed to enforce quality gates before code reaches production.

### 1. The Pipeline Stages
Our pipeline (`.github/workflows/pipeline.yaml`) consists of three distinct stages:

* **Build & Test (CI):**
    * **Linting:** `golangci-lint` enforces code style and catches common errors.
    * **Unit Tests:** `go test` runs logic verification with coverage reporting.
    * **Static Analysis:** **SonarCloud** scans for security vulnerabilities and code smells. (Quality Gate: Enforced).
* **Release Management:**
    * On a merge to `main`, the system automatically tags the release (Semantic Versioning) and generates a changelog.
    * A Docker image is built to verify packaging integrity.
* **Deployment (CD):**
    * Render detects the push to `main` and initiates a Zero-Downtime Deployment.
    * **Smoke Test:** A post-deployment verification job runs `curl` against the production URL to ensure the site is live and reachable.

### 2. GitFlow Workflow
We adhere to a strict branching model:
* `feature/*`: All new work begins here.
* `develop`: The integration branch for testing.
* `main`: The production-ready state. Direct pushes are blocked; changes arrive only via Pull Requests passing CI.

##  Configuration Management

The application is **Environment Aware** and avoids hardcoded values. It is configured via Environment Variables injected at runtime:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `APP_VERSION` | Version string displayed in footer | `1.0.0` |
| `APP_NAME` | Application Title | `DevOps-Tracker` |
| `PORT` | Listening Port | `8080` |

## How to Run Locally

```bash
# 1. Clone the repo
git clone [https://github.com/yourname/devops-project.git](https://github.com/yourname/devops-project.git)

# 2. Build the Docker image
docker build -t devops-app .

# 3. Run container
docker run -p 8080:8080 -e APP_VERSION="v1.0-Local" devops-app

## new changes in v2.0.0
issue #10, 11 .

{new information}
