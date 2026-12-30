# Kubernetes Bootstrap Root App

This repository is structured as an Argo CD app-of-apps bootstrap for a Kubernetes cluster.

Apply `root-app.yaml` to an existing Argo CD installation:

```sh
kubectl apply -f root-app.yaml
```

The root application syncs every child `Application` under `system-apps/`. Child apps either install Helm charts directly or deploy local manifests from `resources/`.

## Layout

- `root-app.yaml` - root Argo CD application for cluster bootstrap.
- `system-apps/` - child Argo CD applications managed by the root app: cluster lifecycle components, Kubernetes addons, and platform management services.
- `system-apps/app-catalog/` - bootstrap application for team-owned application definitions in the external app catalog.
- `resources/` - plain Kubernetes manifests consumed by child apps.
- `argo-values/` - Helm values referenced by chart-based child apps.

## Sync Order

Child applications use Argo CD sync waves for basic dependency ordering:

- wave `0`: Argo CD exposure, AWS Load Balancer Controller, AWS EFS CSI Driver, cert-manager, EBS gp3 StorageClass, External Secrets, Istio base, Jaeger, KEDA, Kyverno, Metrics Server, NVIDIA GPU Operator, AWS EFA DRA driver (DRANET), Prometheus stack
- wave `1`: KEDA HTTP add-on
- wave `5`: KServe CRDs, LeaderWorkerSet, PostgreSQL in `postgres`
- wave `10`: Istiod, dashboard, KServe, MLflow, vLLM
- wave `15`: Bifrost, KServe LLMInferenceService controller, LiteLLM Operator
- wave `20`: Kubernetes Gateway API, Istio gateway
- wave `30`: Kiali

## KEDA

`system-apps/keda/` installs the KEDA chart `2.21.2` into namespace `keda`.
The chart installs the operator, metrics API server, admission webhooks, and
the CRDs needed for `ScaledObject` and `ScaledJob` resources. Workload-specific
scaling rules belong with the workloads that use them.

Verify after syncing:

```sh
kubectl get pods -n keda
kubectl get crd scaledobjects.keda.sh scaledjobs.keda.sh
kubectl get apiservice v1beta1.external.metrics.k8s.io
```

### HTTP add-on

`system-apps/keda/keda-http-add-on.yaml` installs the KEDA HTTP add-on chart
`0.16.0` into the same namespace as KEDA. Its operator, interceptor, and scaler
provide HTTP request-based scaling. To use it for a workload, create an
`InterceptorRoute` and point that workload's ingress or HTTPRoute at the
interceptor proxy service instead of the workload Service.

Verify after syncing:

```sh
kubectl get pods -n keda
kubectl get crd interceptorroutes.http.keda.sh
```

## AWS EFS CSI Driver

`system-apps/aws-efs-csi-driver/` installs the AWS EFS CSI driver chart `5.0.1`
(app `4.0.1`) into `kube-system`. The node DaemonSet tolerates all taints, so
EFS volumes can be mounted by pods on the Karpenter `ml` GPU nodes.

The driver is installed without an IAM role. Model workloads therefore use
static PVs that reference an existing EFS filesystem; static mounts do not
require the CSI controller to call the EFS API. Dynamic access-point
provisioning would require an IAM role with `AmazonEFSCSIDriverPolicy`.

The filesystem must have mount targets in each AZ used by the cluster and its
security group must allow NFS TCP/2049 from the EKS nodes.

Verify after syncing:

```sh
kubectl get csidriver efs.csi.aws.com
kubectl get daemonset efs-csi-node -n kube-system
kubectl get deployment efs-csi-controller -n kube-system
```

## NVIDIA GPU Operator

`system-apps/nvidia-gpu-operator/` installs the NVIDIA GPU Operator chart
`gpu-operator` `v26.7.3` into namespace `gpu-operator`, replacing the standalone
`nvidia-device-plugin` chart. The namespace is labelled
`pod-security.kubernetes.io/enforce=privileged` because the operands need
host access.

The `ml` Karpenter NodeClass uses the EKS-optimized AL2023 NVIDIA AMI, which
already ships the NVIDIA driver and container toolkit. `argo-values/nvidia-gpu-operator-values.yaml`
therefore sets `driver.enabled=false`, `toolkit.enabled=false`, and
`cdi.enabled=false`; the operator manages Node Feature Discovery, the device
plugin, GPU Feature Discovery, the DCGM exporter, and the validator. Operands
tolerate the `nvidia.com/gpu` taint on the `ml` NodePool by default. The DCGM
`ServiceMonitor` is disabled while the Prometheus stack Application is
commented out.

When migrating from `nvidia-device-plugin`, Argo CD prunes that Application but
does not delete its resources (it has no cascade finalizer). Remove them so two
device plugins never run on one GPU node:

```sh
kubectl delete namespace nvidia-device-plugin
```

Verify on a GPU node (GPU nodes are provisioned on demand by Karpenter):

```sh
kubectl get pods -n gpu-operator
kubectl get nodes -o custom-columns='NODE:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
kubectl get clusterpolicy cluster-policy -o jsonpath='{.status.state}'
```

## AWS EFA DRA driver (DRANET)

`system-apps/aws-dranet/` installs the AWS `aws-dranet` chart `1.0.4` (from
`https://aws.github.io/eks-charts`) into `kube-system`. It runs a DaemonSet
that publishes Elastic Fabric Adapter devices as `ResourceSlice` objects
(driver `dra.net`) and creates the `efa.networking.k8s.aws` `DeviceClass`, so
workloads can request EFA through Dynamic Resource Allocation. DRA is GA from
Kubernetes 1.34. Do not run this alongside the EFA device plugin on the same
node.

The chart schedules the DaemonSet only on EFA-capable instance types (its own
`nodeAffinity`). The `ml` NodePool allows any amd64 `g`-family instance with
more than one GPU, and almost all of those are EFA-capable (`g4dn.12xlarge`,
`g5.12xlarge`+, `g6.12xlarge`+, `g6e`, `g7e`). The exceptions are `g3` and
`g4ad`. `argo-values/aws-dranet-values.yaml` adds a toleration for the
`nvidia.com/gpu` taint those nodes carry.

Being EFA-capable is not enough: the instance must launch with EFA interfaces
attached, or DRANET publishes no devices. Karpenter attaches them for DRA
claims only when the `DRAEFA` AWS feature gate is enabled and
`IGNORE_DRA_REQUESTS` is `false`. Both are off in this cluster's Karpenter
(managed outside this repository), and the `ml` EC2NodeClass sets no
`networkInterfaces`. Until one of those changes, `ml` nodes launch with a
single ENA interface and expose no EFA devices.

Verify on an EFA-capable node:

```sh
kubectl get daemonset -n kube-system aws-dranet
kubectl get deviceclass efa.networking.k8s.aws
kubectl get resourceslices --field-selector spec.driver=dra.net
```

## KServe

`system-apps/kserve/` installs the official OCI Helm charts `kserve-crd`,
`kserve-llmisvc-crd`, `kserve-resources`, and `kserve-llmisvc-resources`, all pinned
to `v0.21.0`, into namespace `kserve`.
The root app discovers these applications automatically. cert-manager `v1.21.2`
is included to provision KServe webhook certificates.

The `kserve-crds` Application includes both `LLMInferenceService` and
`LLMInferenceServiceConfig` definitions through `kserve-llmisvc-crd`.
Both CRD charts render the same `ClusterStorageContainer` definition; keeping
them in one multi-source Application avoids competing owners. Argo CD reports
`RepeatedResourceWarning` for that shared definition and uses the last source.
The `kserve-llmisvc` Application installs the LLM controller, webhooks, its
`llmisvc-serving-cert` Certificate, and bundled inference-extension CRDs.
`argo-values/kserve-llmisvc-values.yaml` sets `createSharedResources: false` so
the existing `kserve` Application remains the sole owner of the shared
`inferenceservice-config`, `selfsigned-issuer`, and default storage container.
cert-manager must be healthy to issue the LLM webhook Secret
`llmisvc-webhook-server-cert`.

Gateway-based routing still requires Gateway API and a compatible configured
gateway, which is not enabled by this controller addition. Multi-node
workloads use the LeaderWorkerSet operator (see below). Runtime templates from
`kserve-runtime-configs` are also separate from the controller. See the
[LLMInferenceService installation guide](https://kserve.github.io/website/docs/install/llmisvc-install).

KServe uses `Standard` deployment mode (no Knative dependency). Model services
remain internal by default: ingress creation is disabled in
`argo-values/kserve-values.yaml` because the Gateway and Istio applications in
this repository are currently commented out. Configure ingress before exposing
model endpoints. This addition installs the control plane; model deployments
and serving runtimes are separate configuration.

The [KServe installation guide](https://kserve.github.io/website/docs/admin-guide/kubernetes-deployment)
requires Kubernetes 1.32 or later. Confirm cluster compatibility before syncing.
Server-side apply handles the large CRDs. Sync waves order child Application
creation, but do not by themselves guarantee dependency readiness; the KServe
application retries while cert-manager and the CRDs become available.

After syncing, verify the controllers:

```sh
kubectl get pods -n cert-manager
kubectl get pods -n kserve
kubectl get crd inferenceservices.serving.kserve.io
kubectl get crd llminferenceservices.serving.kserve.io llminferenceserviceconfigs.serving.kserve.io
kubectl rollout status deployment/llmisvc-controller-manager -n kserve
```

## LeaderWorkerSet

`system-apps/lws/` installs the LeaderWorkerSet operator chart `lws` `0.8.0`
(from `registry.k8s.io/lws/charts`) into namespace `lws-system`. The version
matches the one KServe `v0.21.0` is built against. When an
`LLMInferenceService` sets `spec.worker`, the KServe LLM controller creates a
`LeaderWorkerSet` (one leader pod plus worker pods per replica) instead of a
`Deployment`; this is what multi-node tensor/pipeline parallelism runs on.

The controller generates its own webhook certificates (cert-manager is not
required) and writes the `caBundle` into its webhook configurations, so the
Application uses server-side diff to avoid reporting that as drift. It syncs
at wave `5` so the CRD exists before the KServe LLM controller (wave `15`).

Verify after syncing:

```sh
kubectl get pods -n lws-system
kubectl get crd leaderworkersets.leaderworkerset.x-k8s.io
```

## Kubeflow

> **Currently disabled.** `system-apps/kubeflow-platform/kubeflow-platform.yaml`
> is fully commented out (sync wave `10` when enabled) so the cluster can focus
> on LLM serving. Uncomment it to re-enable; the overlay in
> `resources/kubeflow-platform/` is kept intact. Pruning the Application does
> not delete what it already installed (no cascade finalizer), so a cluster
> that already synced it keeps running Kubeflow until it is removed by hand.

`system-apps/kubeflow-platform/` installs the **Kubeflow Community
Distribution**, pinned to tag `26.03.1`, as a single Argo CD Application. This
is the full platform (not standalone components) so that the unified **Kubeflow
Central Dashboard** UI is available.

The Application's source is the in-repo kustomization
`resources/kubeflow-platform/`, which references the upstream
`kubeflow/manifests` paths as remote kustomize bases pinned to `?ref=26.03.1`.
Argo CD renders the kustomization and fetches the remote bases on sync. Pinning
every component to one distribution release keeps versions coherent.

### What is installed

Platform (required by the dashboard):

- **Istio** service mesh + ingress gateway (wired for OAuth2-Proxy auth)
- **Dex** OIDC identity provider and **OAuth2-Proxy** (`m2m-dex-only`)
- Kubeflow namespace, aggregated roles, shared Istio resources, and a default
  user profile namespace (`kubeflow-user-example-com`)

Applications:

- **Central Dashboard** — the unified Kubeflow UI
- **Pipelines** — includes the Pipelines web UI (`ml-pipeline-ui`); uses
  SeaweedFS for S3-compatible artifact storage
- **Trainer** (Training Operator v2)
- **Model Registry** (per-tenant) and **Model Catalog** (cluster singleton),
  with the Model Registry UI surfaced inside the Central Dashboard

### Reused and excluded components

- **cert-manager is reused** from this repo's existing `cert-manager`
  Application. The overlay includes only
  `common/cert-manager/overlays/kubeflow` (the `kubeflow-self-signing-issuer`
  ClusterIssuer plus two NetworkPolicies); the cert-manager controller itself
  is **not** re-installed.
- **KServe is reused** from `system-apps/kserve/`; the distribution's own
  KServe and KServe-UI overlays are excluded.
- **Knative, Katib, Notebooks, Spark, and Workspaces are excluded** — not
  requested. KServe here runs in `Standard` (non-Knative) mode, so Knative is
  not required.

The repo's older standalone Istio Helm Applications
(`system-apps/istio/istio-base.yaml`, `istio-d.yaml`) remain commented out; the
distribution installs its own kustomize-based Istio instead.

### Sync behaviour

The Application uses `ServerSideApply=true` (several Kubeflow CRDs exceed the
client-side apply annotation limit), `SkipDryRunOnMissingResource=true` (custom
resources render before their CRDs are established on the first sync), and a
generous retry (`limit: 20`) because the platform's CRDs and webhooks become
ready asynchronously. Expect the first sync to take several minutes and to
retry a few times before converging.

### Access and credentials

The dashboard sits behind Dex with the default demo credentials
(`user@example.com` / `12341234`). **Change these before exposing the dashboard,
and do not expose it publicly with the defaults.** For a practice cluster,
reach the dashboard by port-forwarding the Istio ingress gateway:

```sh
kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80
# then open http://localhost:8080 and log in via Dex
```

Verify the platform after syncing:

```sh
kubectl get pods -n kubeflow
kubectl get pods -n istio-system
kubectl get pods -n auth            # Dex
kubectl get pods -n oauth2-proxy
kubectl get pods -n kubeflow-system # Trainer / JobSet controllers
kubectl rollout status deployment/centraldashboard -n kubeflow
kubectl rollout status deployment/ml-pipeline-ui -n kubeflow
```
