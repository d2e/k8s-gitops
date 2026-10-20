# Kubernetes Platform Architecture Specification

This document details the complete end-to-end architecture of the Kubernetes platform managed by this GitOps repository.

---

## 1. High-Level Architecture

The platform is designed around cloud-native, declarative principles where the entire cluster state is defined as code in Git, reconciled by **Argo CD**, secured with **Keycloak Single Sign-On**, exposed via Kubernetes **Gateway API (Envoy Gateway)**, and monitored with **Prometheus, Grafana, and Vector**.

```mermaid
flowchart TB
    subgraph Client["Workstation / Browser"]
        U["Platform User\n(devops / admin)"]
    end

    subgraph VIP["Bare-Metal L2 Network (MetalLB)"]
        LB["MetalLB VIP: 10.97.0.210"]
    end

    subgraph Ingress["Ingress & Gateway Layer (Gateway API v1)"]
        EG["Envoy Gateway Proxy\n(envoyproxy/gateway:v1.9.2)"]
        BTP["BackendTrafficPolicies\n(Unlimited SSE/WebSocket Streaming)"]
        EG --> BTP
    end

    subgraph IAM["Identity & Access Management (IAM)"]
        KC["Keycloak 26 (OIDC Provider)\nRealm: 'k8s'"]
        PG[("PostgreSQL 16\n(Persistent PVC)")]
        KC --- PG
    end

    subgraph GitOps["GitOps Engine (Argo CD)"]
        GH[("GitHub Repository\nd2e/k8s-gitops.git")]
        ARGO["Argo CD Controller & Server\n(Self-Healing & Auto-Pruning)"]
        GH -.->|Reconciles Every 3m| ARGO
    end

    subgraph Observability["Observability & Logging"]
        PROM["Prometheus\n(TSDB 24h Retention)"]
        GRAF["Grafana\n(Dashboards & Explore)"]
        VEC["Vector Agent\n(Rust DaemonSet on All Nodes)"]
        AM["Alertmanager"]
        PROM --- GRAF
        PROM --- AM
    end

    subgraph SecurityGov["Security, Policies & Governance"]
        KYV["Kyverno Admission Controller\n(ClusterPolicies)"]
        NETPOL["Calico NetworkPolicies"]
        QUOTA["ResourceQuotas & LimitRanges"]
    end

    %% Client traffic
    U -->|http://argocd.local| LB
    U -->|http://grafana.local| LB
    U -->|http://keycloak.local| LB

    LB --> EG

    %% Ingress to Backends
    BTP -->|HTTPRoute /| ARGO
    BTP -->|HTTPRoute /| GRAF
    BTP -->|HTTPRoute /| KC

    %% SSO Authentication Flow
    ARGO -.->|OIDC Backchannel Auth| KC
    GRAF -.->|OAuth Backchannel Auth| KC

    %% GitOps management
    ARGO ==>|Deploys & Reconciles| Observability
    ARGO ==>|Deploys & Reconciles| SecurityGov
    ARGO ==>|Deploys & Reconciles| IAM
```

---

## 2. Infrastructure & Physical Topology

The cluster runs on Ubuntu Linux host virtualized using **Canonical Multipass** and provisioned via **Kubespray**:

| Node | Role | vCPU | RAM | Disk | IP Address | Primary Workloads |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`k8s-control`** | Control Plane + Etcd | 2 | 6 GB | 20 GB | `10.97.0.141` | kube-apiserver, etcd, Envoy Gateway, Argo CD, Postgres, Prometheus |
| **`k8s-worker1`** | Worker | 4 | 8 GB | 25 GB | `10.97.0.125` | Keycloak, Grafana, Alertmanager, Vector Agent, Dex, Redis |

* **Container Runtime**: `containerd`
* **Kubernetes Version**: `v1.31+`
* **Storage Provider**: `local-path` StorageClass (Rancher dynamic local volume provisioner)

---

## 3. Networking & Traffic Routing

### Ingress & Load Balancing
* **MetalLB (Layer 2)**:
  * IP Address Pool: `10.97.0.210 - 10.97.0.220` (Subnet `10.97.0.0/24`)
  * Primary Ingress VIP: `10.97.0.210`
* **Gateway API Implementation**: **Envoy Gateway v1.9.2**
  * `GatewayClass`: `eg`
  * `Gateway`: `eg-gateway` in namespace `envoy-gateway-system`
  * HTTPRoutes configured:
    * `argocd.local` $\to$ `argocd-server:80`
    * `grafana.local` $\to$ `platform-monitoring-grafana:80`
    * `keycloak.local` $\to$ `keycloak:80`

### Real-Time Streaming & Long-Lived Connections
To prevent Envoy's default 15-second upstream timeout (`504 Gateway Timeout`) on Server-Sent Events (SSE) and WebSockets:
* Defined `timeouts.request: 0s` on `HTTPRoute` rules.
* Attached **`BackendTrafficPolicy`** resources configuring `requestTimeout: 0s` and `maxStreamDuration: 0s` for Argo CD live application streaming and Grafana live dashboards.

### Intra-Cluster Split-Horizon DNS
CoreDNS includes a static `hosts` block mapping `10.97.0.210` to `argocd.local`, `grafana.local`, and `keycloak.local`. This allows internal pod-to-pod OIDC token discovery (`http://keycloak.local/...`) to resolve seamlessly from inside worker pods.

---

## 4. GitOps Architecture (Argo CD App-of-Apps)

The cluster platform is 100% self-hosted and reconciled from this Git repository.

```text
gitops/
├── bootstrap/
│   └── root-app.yaml              # Root App-of-Apps pointing to 'apps/'
├── apps/                          # Child Application Declarations
│   ├── 01-governance.yaml         # ResourceQuotas & LimitRanges
│   ├── 02-security.yaml           # Kyverno Policies & Calico NetPols
│   ├── 03-networking.yaml         # Envoy Gateway, Routes & Policies
│   ├── 04-monitoring.yaml         # Prometheus, Grafana, Alertmanager
│   ├── 05-logging.yaml            # Vector Agent DaemonSet (OTel pipeline)
│   ├── 06-keycloak.yaml           # Keycloak IAM & PostgreSQL DB
│   └── 07-clickhouse.yaml         # ClickHouse Columnar Database (OTel logs)
└── platform/                      # Version-controlled Manifests & Helm Values
    ├── governance/
    ├── security/
    ├── networking/
    ├── cert-manager/
    ├── monitoring/
    ├── logging/
    ├── keycloak/
    └── clickhouse/
```

### Self-Healing & Drift Detection
All applications are configured with:
```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```
Any manual `kubectl` edits or drift in the cluster are detected and automatically reverted back to the committed Git state.

---

## 5. Identity & Access Management (SSO)

Single Sign-On is unified across all web interfaces using **Keycloak**:

* **Backend**: Dedicated PostgreSQL 16 StatefulSet on persistent storage.
* **Realm**: `k8s` (`Kubernetes SSO Platform`).
* **Shared Administrator Account**:
  * **User**: `devops`
  * **Email**: `devops@example.com`
  * **Group**: `admin`
* **Role Mappings**:
  * **Argo CD**: `argocd-rbac-cm` maps Keycloak group `admin` to cluster `role:admin`.
  * **Grafana**: `auth.generic_oauth` JMESPath rule `contains(groups[*], 'admin') && 'Admin' || 'Viewer'` assigns the organization `Admin` role.

---

## 6. Observability & Logging Architecture

### Metrics Stack
* **Prometheus**:
  * Scrapes `kube-state-metrics`, `node-exporter`, cAdvisor, and Envoy Gateway metrics.
  * 24-hour retention backed by persistent volume storage (`local-path`).
* **Alertmanager**:
  * Configured with alerts for node memory pressure, disk exhaustion, and pod crashloops.
* **Grafana**:
  * Pre-loaded with official Kubernetes compute and cluster monitoring dashboards.
  * Authenticated via Keycloak generic OAuth.

### Log Collection & Analytics Stack (OpenTelemetry + ClickHouse)
* **Vector (by Datadog)**:
  * Runs as a lightweight **Rust DaemonSet** on every cluster node.
  * Tunnels into `/var/log/pods` to read all container stdout/stderr.
  * Vector Remap Language (VRL) structures and maps log records into the CNCF **OpenTelemetry (OTel)** log format (`Timestamp`, `TraceId`, `SpanId`, `SeverityText`, `SeverityNumber`, `ServiceName`, `Body`, `ResourceAttributes`, `LogAttributes`).
  * Emits OTel logs directly into ClickHouse via native HTTP batch streaming.
* **ClickHouse (Columnar OLAP Database)**:
  * StatefulSet running in namespace `logging` backed by `local-path` persistent volume storage.
  * Database: `otel`, Table: `otel_logs` (CNCF OpenTelemetry standard schema).
  * High-performance log indexing and SQL query engine.
* **Grafana ClickHouse Integration**:
  * Configured via official `grafana-clickhouse-datasource` plugin.
  * Enables SQL querying, log filtering, and log analytics directly inside the Grafana UI.

---

## 7. Security, Secrets & Governance

1. **HashiCorp Vault Secrets Engine**:
   * Namespace: `vault`.
   * Standalone StatefulSet with persistent storage (`local-path` PVC 2Gi).
   * Web UI enabled at `http://vault.local`.
   * Dynamic and static KV v2 secret engine.
   * Vault Agent Injector mutating webhook for automated sidecar secret injection into Kubernetes pods.
2. **Kyverno Policy Engine**:
   * Rejects privileged containers (`securityContext.privileged: true`).
   * Blocks privilege escalation (`allowPrivilegeEscalation: false`).
   * Enforces non-root execution (`runAsNonRoot: true`).
   * Mandates CPU/Memory requests and limits on all workloads.
3. **Calico NetworkPolicies**:
   * Enforces zero-trust isolation between production workloads.
4. **Namespace Guardrails**:
   * Default `ResourceQuota` and `LimitRange` preventing runaway pod memory leaks from destabilizing the host.

---

## 8. Operations & Access Quick Reference

### Host Setup (`/etc/hosts`)
```text
10.97.0.210 argocd.local grafana.local keycloak.local vault.local
```

### Platform Endpoints & Credentials
| Service | URL | Authentication Method | Primary Credentials |
| :--- | :--- | :--- | :--- |
| **Argo CD** | `http://argocd.local` | Keycloak SSO / Local Fallback | `devops` / `000000` *(Local: `admin` / `000000`)* |
| **Grafana** | `http://grafana.local` | Keycloak SSO / Local Fallback | `devops` / `000000` *(Local: `admin` / `000000`)* |
| **Keycloak Admin** | `http://keycloak.local` | Master Realm Admin | `admin` / `000000` |
| **Vault** | `http://vault.local` | Username/Password or Token | `admin` / `000000` *(Token: `000000`)* |

### Disaster Recovery
Automated etcd database snapshots and PKI certificate backups are managed via:
```bash
/home/dt/project/practice_kube/platform/05-backup-dr/backup-etcd-pki.sh
```
