# Lab Queue Service

A simple Python service for managing a lab queue, containerized with Docker and Docker Compose. Data is persisted in a shared volume.

## Prerequisites
- Docker & Docker Compose

## Quick Start
1. Copy the environment file:
   ```bash
   cp .env.example .env


## Build and start the services:
docker compose up --build -d

## Testing
Automated Tests: Run pytest part2/tests/ (or from within the part2 directory).

Manual Testing: Use the Postman collection located in part2/postman/ to test the /health, /join, and /next endpoints.

## CI/CD (GitHub Actions)
ci.yml: Runs linting, tests, builds the Docker image, pushes it to ghcr.io, and deploys the static site to GitHub Pages on pushes to main.

deploy.yml: Allows manual deployment of a specific old Git tag to GitHub Pages without creating a new commit.