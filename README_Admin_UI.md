# Kubernetes Dashboard Setup Guide

This guide provides step-by-step instructions for setting up the Kubernetes Dashboard with an admin user and accessing it securely.

---

## 📦 1. Add Kubernetes Dashboard Repository

```bash
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
```

## 🚀 2. Deploy Kubernetes Dashboard using Helm

```bash
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard \
  --create-namespace --namespace kubernetes-dashboard
```

## 🔐 3. Create a Simple User for Authentication

### Step 1: Create `admin-user.yml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
```

### Step 2: Create `cluster-role-binding.yml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: admin-user
    namespace: kubernetes-dashboard
```

### Step 3: Apply YAML Files

```bash
kubectl apply -f admin-user.yml
kubectl apply -f cluster-role-binding.yml
```

## 🔑 4. Generate Token for Admin UI Login

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

> **Note:** This is a short-lived token.

## 🕒 5. Generate Long-Lived Token

Create a `token.yml` file:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
  annotations:
    kubernetes.io/service-account.name: "admin-user"
type: kubernetes.io/service-account-token
```

Then run:

```bash
kubectl get secret admin-user -n kubernetes-dashboard -o jsonpath="{.data.token}" | base64 -d
```

> **Note:** If an error occurs, consult ChatGPT or tools like DeepShick for help.

## 🌐 6. Port Forward the Dashboard

```bash
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
```

Access the dashboard at [https://localhost:8443](https://localhost:8443)

---

Enter the copied token to log in.

---
