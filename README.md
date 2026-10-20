# Production Kubernetes GitOps Repository

This repository is managed by **Argo CD** following the **App-of-Apps** GitOps pattern.

> 📖 **Full Platform Architecture Document**: See [**ARCHITECTURE.md**](./ARCHITECTURE.md) for detailed diagrams, network topologies, SSO setup, and operational runbooks.

---

## Architecture Layout

```text
gitops/
├── ARCHITECTURE.md                # Complete system architecture specification
├── bootstrap/
│   └── root-app.yaml              # Root App-of-Apps for Argo CD
├── apps/                          # Argo CD Applications
│   ├── 01-governance.yaml         # ResourceQuota & LimitRange
│   ├── 02-security.yaml           # Kyverno ClusterPolicies & Calico NetPol
│   ├── 03-networking.yaml         # Envoy Gateway, HTTPRoutes & BackendTrafficPolicies
│   ├── 04-monitoring.yaml         # kube-prometheus-stack Helm chart (Prometheus/Grafana)
│   ├── 05-logging.yaml            # Datadog Vector Agent Helm chart
│   └── 06-keycloak.yaml           # Keycloak IAM & PostgreSQL StatefulSet
└── platform/                      # Declarative Manifests & Values
    ├── governance/
    ├── security/
    ├── networking/
    ├── cert-manager/
    ├── monitoring/
    ├── logging/
    └── keycloak/
```

---

## Platform Components

| Layer | Technology | Key Capabilities |
| :--- | :--- | :--- |
| **GitOps** | Argo CD 2.x | App-of-Apps pattern, Automated Sync, Prune, and Self-Healing |
| **Ingress / L7** | Envoy Gateway v1.9.2 | Kubernetes Gateway API v1, HTTPRoute, Streaming BackendTrafficPolicy |
| **Load Balancing** | MetalLB | Bare-metal Layer 2 ARP mode advertising VIP `10.97.0.210` |
| **Identity & SSO** | Keycloak 26 + Postgres 16 | Central OIDC provider, unified `devops` user with RBAC mapping |
| **Observability** | Prometheus & Grafana | Metrics collection, 24h retention, pre-loaded Kubernetes dashboards |
| **Log Shipper** | Vector (by Datadog) | High-performance Rust DaemonSet, JSON parsing, VRL transform |
| **Policy Enforcement** | Kyverno | Admission controller enforcing non-root, resource limits, security context |

---

## How Changes Are Applied

1. Push changes to `main` branch.
2. Argo CD automatically polls every 3 minutes (or receives a webhook).
3. Argo CD diffs the cluster against Git and automatically self-heals / prunes.
