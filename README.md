# Argo-Flow

A simple GitOps project using **Kubernetes** and **Argo CD** to automate application deployments.

![Project Screenshot](assets/img.png)

## How It Works

- Kubernetes manifests are stored in the `dev/` directory.
- Argo CD monitors this GitHub repository.
- Changes pushed to the `main` branch are automatically synced to the Kubernetes cluster.
- Automated sync, self-healing, and pruning are enabled.



## Project Structure

```text
Argo-Flow/
├── application.yaml
└── dev/
    ├── deployment.yaml
    └── service.yaml
```

## Tech Stack

- Kubernetes
- Argo CD
- GitOps
- NGINX
- YAML

## Deployment

Apply the Argo CD Application:

```bash
kubectl apply -f application.yaml
```

Check application status:

```bash
kubectl get applications -n argocd
```

Check deployed resources:

```bash
kubectl get pods,svc -n nginx-demo
```

## GitOps Workflow

1. Update Kubernetes manifests in the repository.
2. Push changes to the `main` branch.
3. Argo CD detects the changes.
4. Argo CD automatically syncs the desired state with the Kubernetes cluster.

## Purpose

To understand and implement GitOps-based continuous delivery using Kubernetes and Argo CD.
