# Workspace Controller

The Workspace Controller reconciles `Workspace` resources, which represent collections of related Templates (for example, the Templates for an academic course). Its implementation starts in [reconciler.go](reconciler.go).

## API and CRDs

- [`workspace_types.go`](../../../api/v1alpha1/workspace_types.go) — Workspace API type.
- [Workspace CRD](../../../deploy/crds/crownlabs.polito.it_workspaces.yaml).
- [`crownjob_types.go`](../../../api/v1alpha2/crownjob_types.go) and [CrownJob CRD](../../../deploy/crds/crownlabs.polito.it_crownjobs.yaml).

## Reconciliation

The controller creates or updates the resources associated with a Workspace:

- A namespace for Workspace resources.
- A ClusterRoleBinding that lets Workspace managers interact with its Instances.
- RoleBindings that let Workspace users view available Templates and managers edit them.
- Keycloak roles that let Tenants subscribe to the Workspace.

```mermaid
flowchart LR

Keycloak["Keycloak"]
WorkspaceController["Workspace Controller"]:::ControllerStyle
WorkspaceCR["`Workspace CR
    _workspace: abc_`"]:::CustomResourceStyle
subgraph WorkspaceNS["`Workspace Namespace: _workspace-abc_`"]
    subgraph TemplateFoo["`Template: _foo_`"]
        EnvContainer["`Environment 1
            _(container-based)_`"]:::EnvironmentStyle
        EnvVM["`Environment 2
            _(vm-based)_`"]:::EnvironmentStyle
    end

    TemplateOther["`Another Template
        _(does nothing if not referenced in an instance)_`"]
end

WorkspaceController -- reconciles --> WorkspaceCR
WorkspaceCR --> WorkspaceNS
WorkspaceController -- creates roles --> Keycloak

classDef ControllerStyle stroke:#FF8000,rx:12,ry:12,fill:none
classDef TemplateStyle stroke:#0A6522,rx:12,ry:12,fill:none
classDef CustomResourceStyle stroke:#FF0000,rx:12,ry:12,fill:none
classDef EnvironmentStyle stroke:#A865B5,rx:12,ry:12,fill:none
classDef WorkspaceNSStyle stroke:#0A6522,rx:12,ry:12,fill:none,stroke-dasharray:8

class WorkspaceNS WorkspaceNSStyle
class TemplateFoo,TemplateOther TemplateStyle
```

It also manages Workspace auto-enrollment and subscription status. When a Workspace is deleted, the controller removes it from subscribed Tenants, deletes its Keycloak roles and managed subresources, then removes its finalizer.

The controller's `TargetLabel` determines which Workspaces it manages. The main operator's runtime flags and local-run instructions are documented in the [Tenant Controller documentation](../tenant/README.md#main-operator-runtime).

The Workspace Controller does not manage the lifecycle of Templates themselves, because Templates are intended to be reusable across multiple Workspaces, and their management is decoupled from the Workspace lifecycle. 

## Workspace resource quotas

Each Workspace sets the resource allowance for Instances created from its Templates in `spec.quota`. The fields are:

| Field | Type | Meaning |
| --- | --- | --- |
| `instances` | integer | Maximum concurrent Instances counted for this Workspace. |
| `cpu` | integer | CPU cores. |
| `memory` | Kubernetes quantity | Memory, for example `16Gi`. |
| `disk` | Kubernetes quantity | Persistent disk capacity, for example `20Gi`. |
| `otherResources` | map of resource names to Kubernetes quantities | Extended resources such as `nvidia.com/gpu` or `amd.com/gpu`. |

For example, a Workspace with the following quota:

```yaml
apiVersion: crownlabs.polito.it/v1alpha1
kind: Workspace
metadata:
  name: test
spec:
  prettyName: CrownLabs workspace dedicated to testing
  quota:
    cpu: 10
    instances: 3
    memory: 64Gi
    disk: 15Gi
    otherResources:
      nvidia.com/gpu: "1"
      amd.com/gpu: "1"
```

The Instance admission webhook checks an Instance against the quota of the Workspace that owns its Template; see [Instance quota validation](../../../README.md#instance-admission-webhook). The Tenant's namespace-level Kubernetes `ResourceQuota` is a separate aggregate safety barrier: it sums the quotas of the Tenant's subscribed Workspaces and Personal Workspace. See [Tenant aggregate quotas](../tenant/README.md) and the Instance Controller's [provisioning retry behavior](../../instctrl/README.md).

Quota admission uses the declared resource specifications of the Template environments, summed for the Instance being admitted and the other running Instances in the same Workspace. It does not measure live resource consumption. `ResourceSpec` uses an integer for CPU and Kubernetes `resource.Quantity` values for memory, disk, and extended resources; see the shared [quota API type](../../../api/common/quota.go) and the Kubernetes [`Quantity` documentation](https://pkg.go.dev/k8s.io/apimachinery/pkg/api/resource#Quantity).

Subsequent admission checks use the current `spec.quota`; the Tenant controller recomputes the namespace aggregate during Tenant reconciliation. Reducing a Workspace quota does not stop or resize existing Instances, so their usage may temporarily exceed the new Workspace limit until that Instance is terminated and recreated, or manually resized.

### Adding an extended resource

`otherResources` accepts Kubernetes extended-resource names without hardcoding vendor-specific keys in the quota model. If physical accelerator scheduling is required, install the vendor's device plugin so Kubernetes advertises the resource on eligible nodes, then verify the node allocatable resources:

```bash
kubectl get nodes -o jsonpath='{.items[*].status.allocatable}'
```

CrownLabs can still account for a configured logical quota without a physical device plugin, but an Instance requesting that resource will not have a schedulable device.

Administrators can assign a resource in Workspace `spec.quota.otherResources` or Tenant `spec.personalWorkspace.otherResources`:

```yaml
otherResources:
  intel.com/gaudi: "1"
```

Kubernetes resource names can contain `/` and `.`, unlike GraphQL field names. The qlkube middleware normalizes them to camelCase (for example, `intel.com/gaudi` to `intelComGaudi`); the frontend's `getOriginalK8sKey` helper maps them back when comparing quota values.

Template resource options in the frontend are configured through `VITE_APP_CUSTOM_RESOURCES`, a JSON map from Kubernetes resource name to display name:

```env
VITE_APP_CUSTOM_RESOURCES={"nvidia.com/gpu":"NVIDIA GPU","amd.com/gpu":"AMD GPU","intel.com/gaudi":"Intel Gaudi TPU"}
```

These options are currently static and are not filtered to resources allocated to the selected Workspace. A future UI improvement could show only resources with a positive quota in that Workspace.

## Workspace job configuration and CrownJob API

The Job API lets a user run a batch job from an Instance ("Run job"): the job copies the Instance environment, runs once, and ends. It is represented by optional `jobOptions` fields in Workspace and a `job` section in Template, together with the namespaced `CrownJob` resource (`crownlabs.polito.it/v1alpha2`), one object per run. The API server stores and validates these resources; this package does not contain a controller that runs CrownJobs.

A Workspace enables jobs by defining `jobOptions`:

- `priority` (0–10000, default `100`) sets the Workspace queue priority. When jobs from several Workspaces are waiting for shared resources, Kueue admits the higher-priority job first. The operator creates one `WorkloadPriorityClass` per Workspace, named `workspace-<workspace-name>`; this affects queue ordering, not Pod priority.
- `queueLimits` is required and defines the limits and requests of the Workspace job queue:
  - `limits` is required and must include at least one resource; it is the maximum concurrent resource usage of all Workspace jobs.
  - `requests` reserves resources for the queue; the operator checks that requests do not exceed limits.
  - `jobLimits` defines the maximum run time (`maxRunTime`) and resources (`resources`) for one job.
  - `perUser` defines each member's limits.
- `overrideWindows` changes selected limits on specified days and times. Each field set in `overrides` (`limits`, `requests`, `jobLimits`, `perUser`) replaces that whole field from `queueLimits`; omitted fields retain their defaults. `limits` is required in `queueLimits`, but not in `overrides`.

Days and times in an override window use UTC and do not follow daylight-saving time (for example, 20:00 in Rome is 19:00 UTC in winter and 18:00 UTC in summer). A window covers `[start, end)`: `start` is included, `end` is excluded, and `end` may be `"24:00"`. Windows cannot cross midnight, so a night needs two windows, such as `"20:00"`–`"24:00"` and `"00:00"`–`"06:00"`. Quote YAML times. Durations are positive values of at most four digits followed by `m`, `h`, or `d` (for example, `30m`, `6h`, `2d`); `never` is not valid.

Example Workspace queue configuration:

```yaml
apiVersion: crownlabs.polito.it/v1alpha1
kind: Workspace
metadata:
  name: ml
spec:
  prettyName: Machine Learning
  quota:
    cpu: 16
    memory: "32Gi"
    instances: 4
  jobOptions:
    priority: 100
    queueLimits:
      limits:
        cpu: "16"
        memory: "64Gi"
        nvidia.com/gpu: "2"
      jobLimits:
        maxRunTime: 6h
        resources:
          cpu: "8"
          memory: "32Gi"
          nvidia.com/gpu: "1"
      perUser:
        resources:
          nvidia.com/gpu: "1"
        maxActiveJobs: 2
    overrideWindows:
      - days: [Mon, Tue, Wed, Thu, Fri]
        start: "19:00"
        end: "24:00"
        overrides:
          limits:
            cpu: "32"
            memory: "128Gi"
            nvidia.com/gpu: "4"
```

The operator reports queue provisioning in `Workspace.status.conditions` as `QueueReady`, also exposed in the `Queue Ready` column of `kubectl get workspaces`. `True` means the queue exists and its requests fit in job capacity; `False` includes a reason and message if the queue could not be created or grown (for example, if total queue requests exceed job capacity). The Workspace itself is still created when queue provisioning fails.

`maxRunTime` and `resources` share the `JobLimits` type. They can be set in Workspace `queueLimits.jobLimits` and inline in a Template's `job` section, with the same validation. A job's `maxRunTime` starts when its Pod starts, so setup (such as mounting the disk or downloading the image) counts toward the limit. In a Template, the operator uses the smaller `maxRunTime` from the Template and Workspace. A resource listed in `resources` (such as `cpu`, `memory`, or `nvidia.com/gpu`) replaces that Instance resource for the job, with requests equal to limits; unlisted resources retain the Instance values. Setting an extended resource to zero (for example, `nvidia.com/gpu: 0`) means the job does not request it, even if the Instance does.

A Template enables "Run job" with a `job` section. Its `environmentName` must identify a persistent environment of type `Container` or `Standalone`. Jobs change only the container arguments, not the image entrypoint. The `args` and `editable` fields determine which arguments are used:

| `editable` | `args` used | `args` absent | `args` supplied as a list |
| --- | --- | --- | --- |
| `false` | Template `args` only | Container `startupArgs`, or image CMD | The supplied list as-is |
| `true` | CrownJob `args` only | Container `startupArgs`, or image CMD | The supplied list as-is |

- Container arguments come from the environment's `startupArgs`, or otherwise the image CMD.
- A list replaces the arguments as-is; an empty list supplies no args, so Kubernetes uses the image CMD.
- With `editable: true`, the operator does not read Template `args`; they are only the default shown by the dashboard and available for the user to restore.
- A CrownJob may set `args` (including an empty list) only if its Template's `job` section is `editable`; the operator validates this.

The job image must be prepared to run its arguments and can detect a job through `CROWNLABS_JOB=true`.

Example Template:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: Template
metadata:
  name: pytorch-gpu
  namespace: workspace-ml
spec:
  prettyName: PyTorch (GPU)
  description: JupyterLab with PyTorch
  workspace.crownlabs.polito.it/WorkspaceRef:
    name: ml
  environmentList:
    - name: jupyter-env
      environmentType: Standalone
      image: harbor.crownlabs.polito.it/crownlabs-standalone/jupyterlab:1.0.0
      persistent: true
      resources:
        cpu: 4
        memory: 8G
        disk: 20G
        reservedCPUPercentage: 50
  job:
    environmentName: jupyter-env
    args: ["python", "train.py"]
    resources:
      nvidia.com/gpu: 1
    maxRunTime: 4h
```

A CrownJob is created in the namespace of its Instance, named by `spec.instance`. `spec.prettyName` is optional. The dashboard uses `metadata.generateName: <instance-name>-`, so the API server appends a random suffix (for example, `pytorch-gpu-x7k2p-4mz9q`); with kubectl, use `kubectl create` because `kubectl apply` requires a name.

`spec.args` selects the job container arguments as follows:

| `spec.args` | Arguments used |
| --- | --- |
| absent | Unchanged: environment `startupArgs`, or otherwise image CMD |
| `[]` | No args; Kubernetes uses the image CMD |
| a list | That list, as-is |

`spec.args` may be set (including to `[]`) only if the Template's `job` section is `editable`; the operator checks this. Like `InstanceSnapshot`, a CrownJob's `spec` is immutable: delete and recreate it to change a run. `spec.maxRunTime` is counted from Pod start, including setup. The status reports `phase`, `reason`, `message`, `queuePosition`, `deadline`, and `runFolder`; `deadline` is the Pod start time plus the maximum run time.

Example CrownJob:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: CrownJob
metadata:
  generateName: pytorch-gpu-x7k2p-
  namespace: tenant-mario
spec:
  instance: pytorch-gpu-x7k2p
  prettyName: Training, 3 epochs
  maxRunTime: 1h
```
