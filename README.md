# Utilizing Kustomize in ArgoCD (Step-by-Step Guide)

## Overview

How to structure a Kubernetes application using **Kustomize** and deploy it using **ArgoCD** with environment-specific overlays (dev and prod).

By the end of this walkthrough, you will:

* Understand Kustomize base and overlay concepts
* Deploy different configurations per environment using ArgoCD
* Apply GitOps best practices with ArgoCD + Kustomize

---

## Prerequisites

Ensure the following are available before proceeding:

* A running Kubernetes cluster (EKS, kind, minikube, etc.)
* ArgoCD installed and accessible
* `kubectl` installed and configured
* `kustomize` installed (optional, but recommended for local validation)
* A Git repository (GitHub, GitLab, etc.)

---

## Repository Structure

Create the following directory structure in your Git repository:

```
my-app/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── patch.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch.yaml
```

---

## Step 1: Define the Base Configuration

The **base** contains common Kubernetes manifests shared across all environments.

### base/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: nginx:latest
          ports:
            - containerPort: 80
```

### base/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
```

### base/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

---

## Step 2: Create the Development Overlay

The **dev overlay** customizes the base configuration for the development environment.

### overlays/dev/patch.yaml

This patch modifies the number of replicas and adds an environment label.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  template:
    metadata:
      labels:
        environment: dev
```

### overlays/dev/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - path: patch.yaml
    target:
      kind: Deployment
      name: my-app
```

---

## Step 3: Create the Production Overlay

The **prod overlay** applies production-grade settings.

### overlays/prod/patch.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  template:
    metadata:
      labels:
        environment: prod
```

### overlays/prod/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - path: patch.yaml
    target:
      kind: Deployment
      name: my-app
```

---

## Step 4: Validate Kustomize Locally (Recommended)

Before integrating with ArgoCD, validate each overlay locally.

### Development

```bash
kustomize build overlays/dev
```

### Production

```bash
kustomize build overlays/prod
```

Ensure the rendered manifests reflect the correct replica count and labels.

---

## Step 5: Create an ArgoCD Application (Dev Environment)

Define an ArgoCD `Application` manifest that points to the **dev overlay**.

### argocd-app-dev.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-dev
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/<your-org>/<your-repo>.git
    targetRevision: main
    path: my-app/overlays/dev

  destination:
    server: https://kubernetes.default.svc
    namespace: dev

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it:

```bash
kubectl apply -f argocd-app-dev.yaml
```

---

## Step 6: Create an ArgoCD Application (Prod Environment)

Repeat the same process for production.

### argocd-app-prod.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-prod
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/<your-org>/<your-repo>.git
    targetRevision: main
    path: my-app/overlays/prod

  destination:
    server: https://kubernetes.default.svc
    namespace: prod

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it:

```bash
kubectl apply -f argocd-app-prod.yaml
```

---

## Step 7: Verify in ArgoCD UI

In the ArgoCD UI, you should now see:

* `my-app-dev` deployed with **1 replica** in the `dev` namespace
* `my-app-prod` deployed with **3 replicas** in the `prod` namespace

Any Git change pushed to the overlays will automatically sync to the cluster.

![ArgoCD Applications](kustomize-apps.png)

---

## How ArgoCD and Kustomize Work Together

* ArgoCD detects `kustomization.yaml` automatically
* It runs `kustomize build` internally
* The rendered manifests are applied to the cluster
* Git becomes the single source of truth (GitOps)


