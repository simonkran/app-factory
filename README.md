# app-factory

Kubernetes platform built on **Kro** (abstractions), **Kyverno** (policy enforcement), and **FluxCD** (GitOps delivery). Provides a self-service developer experience where teams get isolated namespaces synced from their own Git repositories.

## Architecture

```
Kro ResourceGroups          Kyverno Policies           FluxCD
(make best practices easy)  (make bad practices         (GitOps delivery)
                             impossible)
┌──────────────┐            ┌──────────────────┐       ┌──────────────┐
│   Tenant     │──creates──▶│ Namespace        │◀──────│ GitRepository│
│              │            │ + labels         │       │              │
│   Application│──creates──▶│ Deployment       │◀──────│ Kustomization│
│              │            │ Service          │       │              │
│              │            │ Ingress          │       └──────────────┘
│              │            │ HPA, PDB         │
│              │            │ NetworkPolicy    │
│              │            │ ServiceMonitor   │
└──────────────┘            └──────────────────┘
                                    ▲
                            Kyverno validates all
                            generated resources
```

**Key principle:** Kro-generated resources comply with Kyverno policies automatically. Teams using raw YAML must satisfy policies manually, creating a natural incentive to use the abstractions.

## Repository Structure

```
app-factory/
├── bootstrap/              # Flux bootstrap and platform sync configs
├── infrastructure/         # Kyverno and Kro Helm installations
│   ├── kyverno/
│   └── kro/
├── policies/               # Kyverno ClusterPolicies
├── resource-groups/        # Kro ResourceGroup definitions
├── tenants/                # Tenant onboarding resources
│   └── examples/
└── tenant-template/        # Template for new team repositories
    └── kubernetes/
        ├── base/
        └── overlays/
            ├── dev/
            ├── uat/
            └── production/
```

## Bootstrap Order

Resources are deployed in dependency order via FluxCD Kustomizations:

1. **infrastructure** - Kyverno + Kro controllers
2. **policies** - Kyverno ClusterPolicies (depends on infrastructure)
3. **resource-groups** - Kro ResourceGroup definitions (depends on infrastructure)
4. **tenants** - Tenant onboarding resources (depends on policies + resource-groups)

## Onboarding a New Team

1. Create a Tenant resource in `tenants/`:

```yaml
apiVersion: v1alpha1
kind: Tenant
metadata:
  name: my-team
spec:
  name: my-team
  gitRepoUrl: https://github.com/my-org/my-team-apps
  gitBranch: main
  gitPath: ./kubernetes/overlays/dev
  syncInterval: 5m
```

2. The Tenant ResourceGroup automatically creates:
   - A namespace (`my-team`) with tenant labels
   - A FluxCD GitRepository pointing to the team's repo
   - A FluxCD Kustomization syncing manifests into the namespace

3. The team uses the `tenant-template/` as a starting point for their repository.

## Deploying an Application

Teams deploy services using the Application abstraction in their own repositories:

```yaml
apiVersion: platform.yourorg.io/v1alpha1
kind: Application
metadata:
  name: api-service
spec:
  image: myregistry.azurecr.io/api-service:v1.2.3
  replicas: 3
  port: 8080
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "1000m"
  ingress:
    enabled: true
    host: api.myteam.yourorg.io
    tls: true
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPU: 80
```

This generates: Deployment, Service, Ingress, HPA, PDB, CiliumNetworkPolicy, and optionally a ServiceMonitor.

### Using Raw YAML

Teams can mix Kro abstractions with raw Kubernetes YAML in the same namespace for cases that need custom configuration (StatefulSets, complex init containers, custom volumes, etc.). Raw YAML must still comply with Kyverno policies.

## Kyverno Policies

All policies start in **Audit** mode and can be switched to **Enforce** after a grace period.

| Policy | Type | Description |
|--------|------|-------------|
| `require-resource-limits` | validate + mutate | Requires memory/CPU requests and limits on all containers |
| `restrict-image-registries` | validate | Only allows images from approved Azure Container Registry |
| `enforce-security-context` | validate | Requires runAsNonRoot, drops capabilities, read-only rootfs |
| `require-labels` | validate | Requires `team`, `app`, `environment` labels on workloads |
| `validate-ingress-hostnames` | validate | Enforces domain patterns per environment |

### Policy Exceptions

Teams can request exceptions via PolicyException resources in their repos, scoped to specific resources and policy rules. Exceptions require platform team PR approval.

## Multi-Environment Setup

Use separate Tenant resources per environment pointing to different overlay paths:

- **Dev cluster**: `gitPath: ./kubernetes/overlays/dev`
- **UAT cluster**: `gitPath: ./kubernetes/overlays/uat`
- **Prod cluster**: `gitPath: ./kubernetes/overlays/production`

Overlays patch environment-specific values (image tags, replicas, hostnames, resource limits).

## Customization

Before deploying, update these placeholders:

- `myregistry.azurecr.io` - your Azure Container Registry hostname
- `yourorg.io` - your organization's domain for ingress hostnames
- `my-org` - your GitHub organization name
- `letsencrypt-prod` - your cert-manager ClusterIssuer name
- Kyverno/Kro Helm chart versions in `infrastructure/`
