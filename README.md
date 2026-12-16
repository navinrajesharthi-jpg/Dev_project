
# Azure AWS Docker CI/CD Project

## Project Overview
Automated web application deployment using
GitHub, Azure DevOps, Docker and AWS EC2.

## Tools Used
- AWS EC2 Ubuntu
- Git and GitHub
- Azure DevOps Pipelines
- Docker
- Nginx
- Jenkins

## CI Pipeline
1. GitHub checkout
2. Source code validation
3. Docker image build
4. Docker image push to Docker Hub

## CD Pipeline
1. Connect to AWS EC2 through SSH
2. Pull Docker image
3. Stop old container
4. Deploy new container
5. Verify application

## Application URL
http://EC2-PUBLIC-IP:8080
# Dev_project
