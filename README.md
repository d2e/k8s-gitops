# Production Kubernetes GitOps Repository

This repository is managed by **Argo CD** following the **App-of-Apps** GitOps pattern.

---

## Architecture

```text
gitops/
├── bootstrap/
│   └── root-app.yaml              # Root App-of-Apps for Argo CD
├── apps/                          # Argo CD Applications
│   ├── 01-governance.yaml         # ResourceQuota & LimitRange
│   ├── 02-security.yaml           # Kyverno ClusterPolicies & Calico NetPol
│   ├── 03-networking.yaml         # Envoy Gateway & HTTPRoutes
│   ├── 04-monitoring.yaml         # kube-prometheus-stack Helm chart
│   └── 05-logging.yaml            # Datadog Vector Agent Helm chart
└── platform/                      # Declarative Manifests & Values
    ├── governance/
    ├── security/
    ├── networking/
    ├── cert-manager/
    ├── monitoring/
    └── logging/
```

---

## How Changes Are Applied

1. Push changes to `main` branch.
2. Argo CD automatically polls every 3 minutes (or receives a webhook).
3. Argo CD diffs the cluster against Git and automatically self-heals / prunes.
