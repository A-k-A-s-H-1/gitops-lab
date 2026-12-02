# GitOps Lab 🚀

Welcome to the **GitOps Lab** repository! This project is designed for experimenting with and demonstrating **GitOps** workflows using **Argo CD**, **Kubernetes**, and **Helm**.

---

## 📂 Repository Structure

```tree
.
├── .github/workflows/       # CI/CD pipelines (GitHub Actions)
├── apps/                    # Source application code and manifests
│   ├── ci-demo/             # Sample web application with Dockerfile & K8s deployment
│   ├── nginx/               # Raw Nginx Kubernetes manifests
│   └── nginx-chart/         # Custom Helm chart for Nginx
├── application.yaml         # Argo CD Application configuration
├── ci-demo-application.yaml # Argo CD Application for CI Demo
├── nginx-dev.yaml           # Nginx development environment manifest
├── nginx-prod.yaml          # Nginx production environment manifest
├── nginx-helm-application.yaml # Argo CD Helm Application configuration
└── nginx-lab-appset.yaml    # Argo CD ApplicationSet configuration
```

---

## 🛠️ Tech Stack

- **Argo CD**: Continuous deployment & GitOps controller
- **Kubernetes**: Container orchestration
- **Helm**: Package management for Kubernetes
- **GitHub Actions**: Automated CI/CD pipelines

---

## 🚀 Getting Started

1. **Deploy Argo CD Applications:**
   Apply any of the Argo CD application manifests to your cluster to initiate GitOps reconciliation:
   ```bash
   kubectl apply -f application.yaml
   kubectl apply -f nginx-helm-application.yaml
   ```

2. **Explore Applications:**
   Check the `apps/` directory for sample deployments and Helm charts.
