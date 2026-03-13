# Architecture

```
User
  ↓
Ingress Controller
  ↓
Service
  ↓
Pods (ReplicaSet managed by Deployment)
  ↓
Flask Containers
```
