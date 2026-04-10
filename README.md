# DevOps CI/CD Assignment

## Overview
This project demonstrates a simple DevOps pipeline using a Flask application. The goal was to automate testing, containerization, and deployment using modern DevOps tools.

## Application
The application is a simple Flask web app with two endpoints:
- `/` → Returns a welcome message
- `/health` → Returns OK (used for system health checks)

## Technologies Used
- Python (Flask)
- Pytest (for testing)
- Docker (for containerization)
- GitHub Actions (for CI/CD)

## CI/CD Pipeline
The pipeline is triggered on every push to the main branch and performs the following steps:
1. Checks out the code
2. Installs dependencies
3. Runs automated tests
4. Builds a Docker image

## Dockerization
The application is containerized using Docker to ensure it runs consistently across environments.

## Security Consideration
A security vulnerability was identified where sensitive information could be hardcoded in the application. This was resolved by using environment variables instead of storing secrets in the code.

## How to Run Locally
```bash
pip install flask pytest
python app.py
