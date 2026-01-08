# Monitoring Setup

This folder documents the monitoring implementation used in the 3‑Tier DevOps project.  
Monitoring is implemented using **Prometheus and Grafana**solution** in a Kubernetes environment.

---

## 🛠 Tools Used

- Prometheus – Metrics collection
- Grafana – Metrics visualization and dashboards
- Helm – Package management for Kubernetes
- Kubernetes – Monitored cluster and workloads

---

## 📊 What Is Monitored

- Pod CPU and memory usage
- Pod restart counts
- Application availability
- Kubernetes cluster health

These metrics help ensure application reliability, performance visibility, and faster troubleshooting.

---

## ⚙️ Installation Method

The monitoring stack was installed using Helm:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack