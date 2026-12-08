# Phase 7 – GitOps Migration of Existing Platform Workloads

## 1. Overview

This phase extends the GitOps implementation from Phase 6 by preparing and migrating existing Kubernetes workloads to Argo CD management.

The objective is to establish Git as the source of truth for Kubernetes application configuration while preserving the existing platform, workloads, Helm installations, persistent volumes, and monitoring data.

The migration is performed incrementally to minimize operational risk.

### Goals

- Extend the Argo CD AppProject to support the platform namespaces.
- Manage Prometheus alert rules through Git.
- Prepare the Demo API Helm chart for Argo CD management.
- Migrate selected existing resources to Argo CD.
- Prepare monitoring and logging Helm configurations for future GitOps migration.
- Preserve existing Helm installations and persistent data.
- Document the GitOps workflow and migration boundaries.

## 2. Existing Platform Architecture

The platform runs on a local Kubernetes cluster using Kind and Docker Desktop.

| Component | Namespace | Management |
|---|---|---|
| Argo CD | argocd | Argo CD installation |
| Demo API | demo-app | Helm chart / Argo CD migration |
| Prometheus | monitoring | Helm |
| Grafana | monitoring | Helm |
| Alertmanager | monitoring | Helm |
| Loki | logging | Helm |
| Alloy | logging | Helm |
| GitOps Demo | gitops-demo | Argo CD |

The GitHub repository is the source of truth for version-controlled Kubernetes configuration.

**Repository:** `https://github.com/lk22/demo-kubernetes-observability-platform.git`

**Branch:** `main`

**Kubernetes context:** `kind-monitoring-platform`

## 3. GitOps Architecture

The intended workflow is:

1. Kubernetes manifests and Helm values are maintained in Git.
2. Changes are committed and pushed to the `main` branch.
3. Argo CD monitors the configured repository paths.
4. Argo CD compares the desired state in Git with the live Kubernetes state.
5. Changes are synchronized after the configured sync policy permits it.
6. Health and synchronization status are visible in the Argo CD dashboard.

GitOps provides a declarative and auditable deployment workflow.

## 4. Argo CD Project Configuration

The existing Argo CD project is extended to allow deployments to the platform namespaces.

Configuration file:

`infrastructure/argocd/projects/platform-gitops.yaml`

The project allows the following destinations:

- `gitops-demo`
- `demo-app`
- `monitoring`
- `logging`

The project also restricts permitted resource types through resource allowlists.

The configuration should only be expanded when additional resource types are required.

This follows the principle of least privilege and avoids granting unnecessary cluster-wide permissions.

### PrometheusRule permissions

Prometheus alert rules use the custom resource:

`monitoring.coreos.com/v1`

The AppProject must therefore allow:

```yaml
namespaceResourceWhitelist:
  - group: monitoring.coreos.com
    kind: PrometheusRule
```

This allows Argo CD to manage PrometheusRule resources in an authorized destination namespace.

## 5. Prometheus Alert Rules Migration

Prometheus alert rules are maintained as Kubernetes manifests in Git.

Configuration directory:

`infrastructure/kubernetes/monitoring/alerts/`

Primary manifest:

`prometheus-rules.yaml`

The alert rules cover:

- High HTTP error rate.
- High request latency.
- Kubernetes pod crash loops.
- Pods not becoming ready.
- High CPU usage.
- High memory usage.

The rules are installed as PrometheusRule custom resources and selected by the Prometheus Operator configuration.

### Validation

Validate the manifest against the Kubernetes API before applying or synchronizing it:

```bash
kubectl apply --dry-run=server \
  -f infrastructure/kubernetes/monitoring/alerts/prometheus-rules.yaml
```

Inspect existing alert rules:

```bash
kubectl get prometheusrules -n monitoring
```

Inspect the platform rules:

```bash
kubectl describe prometheusrule platform-alerts -n monitoring
```

### Migration safety

Before synchronizing the Argo CD Application, verify that the manifest corresponds to the existing PrometheusRule resource.

Do not create a second resource containing duplicate alert definitions.

Review the Argo CD diff before synchronization.

## 6. Demo API GitOps Migration

The Demo API was originally deployed using a Helm chart.

Chart location:

`infrastructure/helm/demo-api/`

The chart contains the Kubernetes templates and values required to render the API deployment.

Argo CD can use Helm charts as a source. In this setup, Helm is used to render Kubernetes manifests, while Argo CD manages synchronization and reconciliation.

This is different from a traditional Helm installation.

### Existing release

The original Helm release is named:

`demo-app`

Namespace:

`demo-app`

The Argo CD Application must use the same release name when rendering the chart:

```yaml
source:
  repoURL: https://github.com/lk22/demo-kubernetes-observability-platform.git
  targetRevision: main
  path: infrastructure/helm/demo-api
  helm:
    releaseName: demo-app
    valueFiles:
      - values.yaml
```

### Chart validation

Before migration, validate the chart:

```bash
helm lint infrastructure/helm/demo-api
```

Render the chart:

```bash
helm template demo-app infrastructure/helm/demo-api \
  --namespace demo-app \
  --values infrastructure/helm/demo-api/values.yaml \
  > /tmp/demo-api-gitops.yaml
```

Inspect existing resources:

```bash
kubectl get deployment,service -n demo-app
```

Check the service endpoints:

```bash
kubectl get endpoints demo-app -n demo-app
```

Compare the rendered manifests with the existing live resources before synchronization.

Important fields to verify:

- Deployment selectors.
- Pod labels.
- Service selectors.
- Container image and tag.
- Container ports.
- ServiceMonitor labels and selectors.
- Namespace.
- Replica count.

### Important Helm ownership consideration

Argo CD does not manage a traditional Helm release lifecycle in the same way as `helm install` or `helm upgrade`.

When Argo CD renders a Helm chart, it manages the resulting Kubernetes resources through its Application.

The original Helm release metadata may remain in the cluster after migration.

Therefore:

- Do not run `helm upgrade` against the migrated release.
- Do not run `helm uninstall` as part of the migration.
- Do not delete Helm release secrets.
- Keep the chart and values in Git.
- Review Argo CD diffs before synchronization.
- Keep a backup of the existing Helm values and manifests.

Any future cleanup of the old Helm release metadata must be planned separately.

## 7. Monitoring and Logging Preparation

The monitoring and logging stacks are more complex than the Demo API.

They contain multiple components, custom resources, persistent storage, and dependencies.

For that reason, the first migration stage focuses on configuration management and validation rather than immediately transferring every resource to Argo CD.

### Monitoring

Main directory:

`infrastructure/helm/monitoring/`

Components include:

- Prometheus.
- Grafana.
- Alertmanager.
- Node Exporter.
- kube-state-metrics.
- Prometheus Operator.

Inspect the installed release:

```bash
helm list -n monitoring
```

Export the current user-supplied values:

```bash
helm get values monitoring -n monitoring \
  > /tmp/monitoring-values-current.yaml
```

Export the complete values, including chart defaults, for comparison:

```bash
helm get values monitoring -n monitoring -a \
  > /tmp/monitoring-values-all.yaml
```

Compare the current configuration with the version-controlled values:

```bash
diff -u infrastructure/helm/monitoring/values.yaml \
  /tmp/monitoring-values-current.yaml
```

Review differences carefully. Chart defaults and user-supplied values are not equivalent.

### Logging

Main directory:

`infrastructure/helm/logging/`

Components:

- Loki.
- Alloy.

Inspect the releases:

```bash
helm list -n logging
```

Export their values:

```bash
helm get values loki -n logging -a \
  > /tmp/loki-values-current.yaml

helm get values alloy -n logging -a \
  > /tmp/alloy-values-current.yaml
```

Review the repository files and verify that no credentials or private secrets are committed.

Future GitOps migration of monitoring and logging must account for chart versions, CRDs, persistent volume claims, existing resources, and application dependencies.

## 8. Sync Policy and Migration Safety

During migration, the preferred approach is to start with manual synchronization.

The following settings are appropriate for controlled migration:

```yaml
syncPolicy:
  automated:
    enabled: false
    prune: false
    selfHeal: false
```

After a resource has been safely adopted and validated, automatic synchronization and self-healing can be enabled where appropriate.

Example:

```yaml
syncPolicy:
  automated:
    enabled: true
    selfHeal: true
    prune: false
```

### Why pruning is disabled

Pruning allows Argo CD to delete resources that are no longer defined in Git.

This can be dangerous during migration, especially when existing Helm-managed resources are involved.

Keeping pruning disabled reduces the risk of accidental deletion.

Pruning should only be considered after resource ownership, dependencies, and deletion behavior have been explicitly reviewed.

### Self-healing

Self-healing allows Argo CD to reconcile manual changes made directly to Kubernetes.

Once enabled, Git should be treated as the authoritative configuration source.

Changes should therefore be committed to Git rather than applied manually to managed resources.

## 9. Validation and Operational Commands

### Argo CD Applications

```bash
kubectl get applications -n argocd
```

Inspect a specific Application:

```bash
kubectl describe application demo-api -n argocd
```

Inspect the Argo CD project:

```bash
kubectl describe appproject platform-gitops -n argocd
```

### Demo API

```bash
kubectl get pods -n demo-app
kubectl get deployment -n demo-app
kubectl get services -n demo-app
kubectl get endpoints demo-app -n demo-app
```

Test the health endpoint:

```bash
kubectl run curl-test \
  -n demo-app \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  --rm -it \
  -- curl -i http://demo-app:8002/health
```

Expected result:

```text
HTTP/1.1 200 OK
```

### Monitoring

```bash
kubectl get pods -n monitoring
kubectl get prometheusrules -n monitoring
```

### Logging

```bash
kubectl get pods -n logging
```

### Argo CD controller logs

```bash
kubectl logs deployment/argocd-application-controller \
  -n argocd
```

## 10. Troubleshooting

| Problem | Investigation |
|---|---|
| Application is OutOfSync | Inspect the resource diff in Argo CD |
| Application is Missing | Verify the Application manifest and namespace |
| Git repository cannot be accessed | Verify repository URL, branch, and repository visibility |
| PermissionDenied | Check AppProject source, destination, and resource allowlists |
| Demo API pods fail to start | Inspect pod events and container logs |
| Service has no endpoints | Compare Service selectors with pod labels |
| PrometheusRule is not accepted | Verify the CRD and resource permissions |
| Self-healing does not occur | Verify the Application sync policy |
| Monitoring or logging becomes unhealthy | Inspect Helm releases, pods, PVCs, and application logs |

Useful commands:

```bash
kubectl get applications -n argocd

kubectl get pods -n argocd

kubectl get pods -n demo-app

kubectl describe application demo-api -n argocd

kubectl get prometheusrules -n monitoring

helm list -A
```

## 11. Security and Data Protection

The migration must preserve the existing platform data.

The following rules apply:

- Do not delete existing Kubernetes namespaces.
- Do not delete persistent volume claims.
- Do not uninstall existing Helm releases during migration.
- Do not commit credentials, passwords, or tokens to Git.
- Keep GitHub repository credentials out of manifests.
- Restrict Argo CD project permissions to the resources required.
- Review resource diffs before synchronization.
- Keep backups of important Helm values and manifests.

Secret management should be addressed in a dedicated security improvement phase.

## 12. Repository Structure

The relevant repository structure is:

```text
kubernetes-observability-platform/
├── infrastructure/
│   ├── argocd/
│   │   ├── projects/
│   │   │   └── platform-gitops.yaml
│   │   ├── applications/
│   │   │   ├── gitops-demo.yaml
│   │   │   ├── prometheus-alerts.yaml
│   │   │   └── demo-api.yaml
│   │   └── bootstrap/
│   │       └── gitops-demo/
│   ├── helm/
│   │   ├── monitoring/
│   │   ├── demo-api/
│   │   └── logging/
│   └── kubernetes/
│       └── monitoring/
│           └── alerts/
│               └── prometheus-rules.yaml
└── docs/
    ├── phase-5-monitoring-and-alerting.md
    ├── phase-6-gitops-argocd.md
    └── phase-7-gitops-migration.md
```

## 13. Definition of Done

Phase 7 is considered complete when the applicable migration and validation tasks have been verified.

- [x] Argo CD AppProject supports the required platform namespaces.
- [x] Required resource permissions are configured.
- [x] Prometheus alert rules are version-controlled.
- [x] Prometheus alert rules are managed by Argo CD, if migrated.
- [x] Demo API Helm chart passes validation.
- [x] Demo API migration has been reviewed and completed, if included in this migration.
- [x] Demo API health endpoint returns HTTP 200.
- [x] Prometheus and Grafana remain operational.
- [x] Loki and Alloy remain operational.
- [x] Monitoring and logging values are reviewed.
- [x] No secrets are committed to Git.
- [x] Argo CD Application synchronization status is reviewed.
- [x] Existing Helm releases and persistent data are preserved.
- [x] Phase 7 documentation is committed and pushed to GitHub.

## 14. Git Commit

Add the documentation:

```bash
git add docs/phase-7-gitops-migration.md
```

Commit:

```bash
git commit -m "Document GitOps migration of platform workloads"
```

Push:

```bash
git push origin main
```

## 15. Next Phase

The next phase is:

**Phase 8 – CI/CD Pipeline with GitHub Actions**

The planned pipeline will include:

1. Automated Python tests.
2. Docker image build.
3. Container image tagging.
4. Container image vulnerability scanning.
5. Publishing images to GitHub Container Registry (GHCR).
6. Updating the GitOps configuration with the new image version.
7. Argo CD synchronization and deployment.

The intended workflow is:

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   +--> Run Tests
   |
   +--> Build Docker Image
   |
   +--> Scan Image
   |
   v
GitHub Container Registry
   |
   v
Update GitOps Configuration
   |
   v
Argo CD
   |
   v
Kubernetes Cluster
```

This will establish an automated CI/CD and GitOps deployment workflow for the observability platform.
