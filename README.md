# DevOps CI/CD Demo (Jenkins + Docker + AWS EC2)

This repository contains a minimal static website deployed in a Docker container.
Jenkins builds the image and runs the container on each push to `main`.

## Files
- `Dockerfile`: Uses `nginx:alpine` and copies the website files into the container.
- `index.html`: Demo webpage.
- `Jenkinsfile`: CI/CD pipeline to build and deploy on the Jenkins agent/EC2.

## Local build (optional)
```bash
docker build -t cicd-nginx:local .
docker run -d --name cicd-nginx -p 8080:80 cicd-nginx:local
# Open http://localhost:8080
```
