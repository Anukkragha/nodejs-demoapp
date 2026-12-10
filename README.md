
# Node.js CI/CD Pipeline using GitHub Actions and Docker

## Objective
To automate testing, building, and publishing a Node.js application using a CI/CD pipeline.

## Technologies Used
- Node.js
- GitHub
- GitHub Actions
- Docker
- Docker Hub

## Project Structure
- app.js - Node.js application
- app.test.js - Application test
- Dockerfile - Docker image configuration
- .github/workflows/main.yml - CI/CD workflow

## CI/CD Pipeline
1. Developer pushes code to the main branch.
2. GitHub Actions automatically starts the workflow.
3. The application is tested using Node.js.
4. Docker builds an image after tests pass.
5. The image is pushed to Docker Hub.

## Run Locally
npm install
npm start

## Run Tests
npm test

## Docker Commands
docker build -t nodejs-demoapp .
docker run -p 3000:3000 nodejs-demoapp

## Docker Hub
Image: YOUR_DOCKERHUB_USERNAME/nodejs-demoapp:latest
