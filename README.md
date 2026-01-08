# 3-Tier DevOps Web Application

This project demonstrates a **3-tier web application architecture** implemented using modern DevOps practices.  
The application is containerized using Docker, deployed on a local Kubernetes cluster using Minikube, integrated with CI using GitHub Actions, and monitored using Prometheus and Grafana.

The project focuses on hands-on experience with **containerization, orchestration, CI pipelines, and monitoring**.

---

## 🏗 Architecture Overview

**Request Flow**

User → NodePort Service → Kubernetes Deployment → Pods  
                ↓  
           Prometheus → Grafana  
             ↓  
         GitHub Actions (CI)

---

## 🛠 Technologies Used

- Python (Flask)
- Docker
- Kubernetes (Minikube)
- GitHub Actions (CI)
- Prometheus
- Grafana
- Helm
- Git & GitHub
- Linux / Git Bash (Windows)

---

## 📁 Project Structure

devops-3tier-project/
│
├── app/
│ ├── app.py
│ └── Dockerfile
│
├── k8s/
│ ├── deployment.yaml
│ └── service.yaml
│
├── .github/
│ └── workflows/
│ └── ci.yml
│
├── monitoring/
│ └── README.md
│
├── .gitignore
└── README.md
