## GitOps Kubernetes Architecture

```mermaid
flowchart LR
A[Developer] --> B[Git Repository]
B --> C[ArgoCD]
C --> D[Kubernetes Cluster]
D --> E[Application Pods]
B --> F[Helm Charts]
F --> C
```
