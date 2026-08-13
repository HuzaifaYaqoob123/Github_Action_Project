# Vprofile — CI/CD Pipeline with Docker, Trivy & AWS ECR

A Java web application (built with Maven, packaged as a WAR, served by Tomcat) with a
full GitHub Actions CI/CD pipeline: automated build, testing, container security
scanning, and image publishing to Amazon ECR.

This project was built to practice and demonstrate a realistic DevOps/CI-CD workflow
end-to-end — from source code to a scanned, versioned container image in a cloud
registry.

---

## Architecture Overview

```
Push to main/develop
        │
        ▼
   ┌─────────┐
   │  Build  │  Maven compile + package (.war)
   └────┬────┘
        │
   ┌────┴────┐
   ▼         ▼
┌────────┐ ┌───────────────┐
│Testing │ │ Security_Scan │  Trivy filesystem scan → SARIF
└────┬───┘ └───────┬───────┘  → GitHub Security tab
     │             │
     └──────┬──────┘
            ▼
  ┌────────────────────┐
  │ Build_And_Push_ECR  │  Docker multi-stage build → push to AWS ECR
  └────────────────────┘
```

## Tech Stack

| Layer            | Tool / Service                                  |
|-------------------|--------------------------------------------------|
| Build             | Maven, Java 21 (Eclipse Temurin)                 |
| App server        | Apache Tomcat 10                                 |
| Containerization  | Docker (multi-stage build)                       |
| CI/CD             | GitHub Actions                                   |
| Security scanning | Trivy (filesystem scan, SARIF → Code Scanning)   |
| Container registry| Amazon ECR                                       |
| Secrets           | GitHub Environments (scoped, encrypted secrets)  |

## Dockerfile — Multi-Stage Build

The image is built in two stages to keep the final artifact small and free of build
tooling:

1. **Build stage** — uses a Maven + JDK 21 image to compile the source and produce a
   WAR file via `mvn install`.
2. **Runtime stage** — starts fresh from a lightweight `tomcat:10-jdk21` image, strips
   out Tomcat's default sample apps, and copies in *only* the compiled WAR (renamed to
   `ROOT.war` so the app is served at `/` instead of a sub-path).

This means the shipped image contains no source code, no Maven, and no JDK build
tools — smaller attack surface and smaller image size.

## CI/CD Pipeline (GitHub Actions)

The workflow (`.github/workflows/main.yml`) runs on every push to `main` or `develop`
and is split into four jobs:

- **Build** — checks out the code, runs `mvn install`, and uploads the resulting WAR
  as a build artifact.
- **Testing** — runs unit tests and Checkstyle analysis on `main`; skips heavier
  checks on other branches to keep feedback fast during development.
- **Security_Scan** — runs a Trivy filesystem scan for OS and library
  vulnerabilities, converts results to SARIF, and uploads them straight into GitHub's
  **Security → Code Scanning** tab so vulnerabilities are tracked over time (not just
  a one-off downloadable report).
- **Build_And_Push_ECR** — runs only after Testing and Security_Scan succeed. Builds
  the Docker image from the multi-stage Dockerfile, tags it with both the commit SHA
  (for traceability/rollback) and `latest`, and pushes both tags to Amazon ECR.

## Secrets Management

AWS credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) are stored as
**GitHub Environment secrets** scoped to a `production` environment, rather than
plain repository secrets. This means:
- They're never stored in the repo itself and aren't exposed if the repo is public.
- The publish job explicitly opts in with `environment: production`, and environment
  protection rules (reviewers, wait timers, etc.) can be layered on later without
  changing the workflow logic.

## Running Locally

```bash
# Build the image
docker build -f Docker-files/app/multistage/Dockerfile -t vprofile-app .

# Run it
docker run -p 8080:8080 vprofile-app
```

The app will be available at `http://localhost:8080/`.

