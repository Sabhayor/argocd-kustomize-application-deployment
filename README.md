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

# Resources

* [ArgoCD and Helm](https://argo-cd.readthedocs.io/en/stable/operator-manual/helm/)
* [ArgoCD and Kustomize](https://argo-cd.readthedocs.io/en/stable/operator-manual/kustomize/)

---

# Secrets Management and Best Practices in ArgoCD

## Objective

Develop a comprehensive understanding of managing secrets securely in Kubernetes and ArgoCD, emphasizing integration with external secret managers.

---

## Understanding Secret Management in Kubernetes

### Kubernetes Secrets Overview

* Kubernetes **Secrets** are used to store and handle sensitive information such as passwords, OAuth tokens, and SSH keys.
* Learn how Kubernetes stores secrets, how to create and manage them, and how secrets can be injected into Pods.

---

### Creating and Using Kubernetes Secrets

Practice creating a secret manually via `kubectl`:

```bash
kubectl create secret generic my-secret --from-literal=password=mypassword
```

* Learn how to reference these secrets in Pod configurations.
* Understand limitations and security considerations:

  * Secrets are **base64 encoded**, not encrypted.
  * Anyone with cluster access may decode them.

---

## Using External Secret Managers

### Why External Secret Managers?

* Kubernetes Secrets are only base64 encoded by default.
* External secret managers provide:

  * Encryption at rest and in transit
  * Fine-grained access control policies
  * Automated secret rotation
  * Audit logging

---

### Integrating with HashiCorp Vault

Steps:

1. Set up a Vault server or use a managed Vault service.
2. Store secrets in Vault.
3. Configure Vault policies for access control.
4. Use **argocd-vault-plugin** to integrate Vault with ArgoCD.
5. Configure ArgoCD to replace placeholders in manifests with secrets fetched from Vault.

---

### Integrating with AWS Secrets Manager

Steps:

1. Store secrets in AWS Secrets Manager.
2. Use IAM roles and policies to control access.
3. Integrate with ArgoCD using:

   * A Kubernetes operator (e.g., External Secrets Operator), or
   * Custom tooling to fetch secrets from AWS Secrets Manager.

---

## Additional Best Practices

* **Secret Rotation**: Regularly rotate secrets and automate rotation using external secret managers.
* **Least Privilege Access**: Grant only the minimum permissions required.
* **Audit Trails**: Enable auditing to track secret access and changes.

---


## Customizing Resource Management and Sync Policies in ArgoCD

### Resource Management

#### Understanding Resource Ignore Policies

* Specify resources that ArgoCD should ignore during synchronization.
* Useful for:

  * Resources managed outside ArgoCD
  * Temporary exclusions

**Example: Ignore differences for a specific resource type**

```yaml
resource.ignoreDifferences: |
  group: networking.k8s.io
  kind: Ingress
  jsonPointers:
    - /metadata/annotations
```

**Explanation**:

* ArgoCD ignores differences in the `annotations` field of all `Ingress` resources.

---

#### Using `resource.customizations`

* Customize how ArgoCD interprets and manages Kubernetes resources.
* Supports:

  * Custom health checks
  * Custom actions on updates

**Example: Custom health check for a custom resource**

```yaml
resource.customizations: |
  custom.io/MyResource:
    health.lua: |
      hs = {}
      if obj.status ~= nil then
        if obj.status.condition == "Healthy" then
          hs.status = "Healthy"
          hs.message = obj.status.message
        else
          hs.status = "Degraded"
          hs.message = obj.status.message
        end
      end
      return hs
```

**Explanation**:

* This Lua script sets the health status of `MyResource` based on its `condition` field.

---

### Sync Policies

#### Setting Up Sync Policies

* ArgoCD supports multiple sync strategies:

  * **Automated Sync**
  * **Manual Sync**

---

#### Automated Sync

* Automatically applies Git changes to the cluster.
* Supports self-healing and pruning.

**Example: Enable automated sync**

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Explanation**:

* Enables automatic synchronization.
* `selfHeal`: Reverts manual changes made in the cluster.
* `prune`: Deletes resources removed from Git.

---

#### Manual Sync

* Requires manual approval to apply changes.
* Preferred for controlled or production environments.

---

### Self-Healing and Pruning

* **Self-Healing**: Restores cluster state to match Git.
* **Pruning**: Removes obsolete resources no longer defined in Git.

---

## Additional Considerations

* **Balance Automation and Control**: Choose sync strategies based on risk and change frequency.
* **Resource-specific Policies**: Different resources may require different management approaches.

---

## Resources

* ArgoCD Resource Management: [Resource Customization](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_customizations/)
* ArgoCD Sync Policy Documentation: [Synchronization Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)

---

## Additional References

* [Resource Management in ArgoCD](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/)
* [Sync Policy Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
