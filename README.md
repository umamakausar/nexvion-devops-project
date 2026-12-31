# AI-Powered E-Commerce DevOps & Cloud-Native Delivery Platform

A production-style DevOps and cloud-native delivery platform built around the **Nexvion** e-commerce website. This project demonstrates end-to-end DevOps practices — from containerization and CI/CD automation to Kubernetes deployment, monitoring, logging, and cloud deployment on AWS.

## Project Overview

The goal of this project was to take an existing e-commerce application and build a complete DevOps delivery ecosystem around it: automated builds, containerized deployments, infrastructure automation, orchestration, observability, and security checks.

## Technologies Used

| Area | Tools |
| --- | --- |
| Cloud | AWS (EC2, S3) |
| Operating System | Linux (Ubuntu), Bash |
| Version Control | Git, GitHub |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins, GitHub Actions |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Orchestration | Kubernetes, Helm |
| Monitoring | Prometheus, Grafana |
| Logging | ELK Stack |
| Web Server | Nginx |
| Security | DevSecOps practices |

## Repository Structure

```
nexvion-devops-project/
├── .github/workflows/   # CI/CD workflow files
├── k8s/                 # Kubernetes manifests
├── logging/             # Logging (ELK) configuration
├── monitoring/          # Prometheus & Grafana configuration
├── nexvion/             # E-commerce application
├── Dockerfile           # Container image definition
└── README.md
```

## Completed Tasks

- Set up the AWS EC2 environment on Linux (Ubuntu)
- Containerized the e-commerce application using Docker and Docker Compose
- Built and ran the Docker image and deployed the website on EC2 with Nginx
- Created CI/CD pipelines with Jenkins and GitHub Actions for automated build and deployment
- Automated infrastructure provisioning with Terraform
- Managed server configuration with Ansible
- Deployed the application on Kubernetes using Helm charts
- Set up monitoring with Prometheus and Grafana dashboards
- Configured centralized logging with the ELK stack
- Applied DevSecOps security checks in the delivery pipeline

## How It Works

1. Code is pushed to GitHub.
2. The CI/CD pipeline (Jenkins / GitHub Actions) builds and tests the application.
3. A Docker image is built and the application is deployed.
4. Kubernetes (with Helm) runs and manages the containers.
5. Prometheus and Grafana monitor application health, while ELK collects logs.

## Author

**Umama Kausar Shaikh** — DevOps Engineer | AWS Certified Solutions Architect – Associate

- LinkedIn: https://www.linkedin.com/in/umama-kausar-shaikh-493872266
- GitHub: https://github.com/umamakausar
