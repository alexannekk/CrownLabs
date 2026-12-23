# Instance Operator

The Instance Operator reconciles CrownLabs `Instance` resources and manages the Kubernetes resources required by their environments. The reconciliation loop is located in the `controller.go` file.

## APIs and CRDs

The Instance Operator implements the backend logic necessary to spawn new environments starting from a predefined template. The operator relies on two Kubernetes Custom Resource Definitions (CRDs) which implement the basic APIs:

- **Template** defines the size of the execution environment (e.g.; Virtual Machine), its base image and a description.
- **Instance** defines an instance of a certain template. The manipulation of those objects triggers the reconciliation logic in the operator, which creates/destroy associated resources (e.g.; Virtual Machines).

## Environment Flows Architecture

The following diagrams show the *container-based* and *VM-based* environment flows separately. In both, the Instance references a Template and the Instance Controller reconciles the Instance and its environment. 

### Container-based Environment

For a container-based environment, the Instance Controller reconciles a `Deployment`, which manages the environment Pod. Persistent container environments additionally get a PVC mounted by the Deployment. 

```mermaid
flowchart LR

InstanceController["Instance Controller"]:::ControllerStyle
Template["Template"]:::CustomResourceStyle
InstanceCR["`Instance CR
    _instance: bar_`"]:::CustomResourceStyle
Gateway["Gateway"]:::ResourceStyle

subgraph EnvContainer["`Instanced Environment _(container-based)_`"]
    direction TB
    Deployment["Deployment"]:::ResourceStyle
    ContainerPod["Environment Pod"]:::PodStyle
    Service["Service"]:::ResourceStyle
    HTTPRoute["HTTPRoute"]:::ResourceStyle

    subgraph PersistentContainer["Persistent storage"]
        ContainerPVC["PVC"]:::ResourceStyle
    end
end

InstanceController -. reconciles .-> InstanceCR
InstanceController -. creates .-> Deployment
InstanceCR -. references .-> Template
InstanceCR -. includes ...-> EnvContainer
Deployment -. manages .-> ContainerPod
Deployment -->|mounts| ContainerPVC
Service -->|routes to| ContainerPod
HTTPRoute -->|routes to| Service
HTTPRoute -. attaches to .-> Gateway

classDef ControllerStyle stroke:#FF8000,rx:12,ry:12,fill:none
classDef CustomResourceStyle stroke:#FF0000,rx:12,ry:12,fill:none
classDef ResourceStyle stroke:#808080,rx:12,ry:12,fill:none
classDef PodStyle fill:#00008B,stroke:#000066,color:#FFFFFF,rx:12,ry:12
classDef EnvironmentStyle stroke:#A865B5,rx:12,ry:12,fill:none,stroke-dasharray:8
classDef PersistentStyle stroke:#808080,rx:12,ry:12,fill:none,stroke-dasharray:8

class EnvContainer EnvironmentStyle
class PersistentContainer PersistentStyle
```

### VM-based Environment

VM environments use a cloud-init `Secret`. For a non-persistent VM, the Instance Controller creates the VMI directly; for a persistent VM, it creates a `VirtualMachine`, which creates and manages the VMI. Persistent VM storage is provided by a [DataVolume](https://github.com/kubevirt/containerized-data-importer/blob/main/doc/datavolumes.md) backed by a PVC. CDI (*Containerized Data Importer*) Controller watches the DataVolume and manages importing the selected VM image into that storage, using an importer Pod.

```mermaid
flowchart LR

InstanceController["Instance Controller"]:::ControllerStyle
CDI["CDI Operator"]:::ControllerStyle
Template["Template"]:::CustomResourceStyle
InstanceCR["`Instance CR
    _instance: bar_`"]:::CustomResourceStyle
Gateway["Gateway"]:::ResourceStyle

subgraph EnvVM["`Instanced Environment _(VM-based)_`"]
    direction TB
    Secret["Cloud-init Secret"]:::ResourceStyle
    VMI["VMI"]:::ResourceStyle
    VirtLauncherPod["Virt-Launcher Pod"]:::PodStyle
    Service["Service"]:::ResourceStyle
    HTTPRoute["HTTPRoute"]:::ResourceStyle

    subgraph PersistentVM["Persistent VM resources"]
        direction TB
        VM["VirtualMachine"]:::ResourceStyle
        DV["DataVolume"]:::ResourceStyle
        Importer["Importer Pod"]:::ResourceStyle
        PVC["PVC"]:::ResourceStyle
    end
end

InstanceController -. reconciles .-> InstanceCR

InstanceCR -. references .-> Template
InstanceCR -. includes .-> EnvVM
InstanceController -. creates (persistent case) .-> VM
InstanceController -. creates (non-persistent case) .-> VMI
VM -. creates .-> VMI
VMI -. runs in .-> VirtLauncherPod
Service -->|routes to| VirtLauncherPod
HTTPRoute -->|routes to| Service
HTTPRoute -. attaches to .-> Gateway
VM -->|uses as disk| DV
DV -->|backed by| PVC
Importer -->|imports image into| PVC
CDI -. watches ..-> DV
CDI -. creates .-> Importer

classDef ControllerStyle stroke:#FF8000,rx:12,ry:12,fill:none
classDef CustomResourceStyle stroke:#FF0000,rx:12,ry:12,fill:none
classDef ResourceStyle stroke:#808080,rx:12,ry:12,fill:none
classDef PodStyle fill:#00008B,stroke:#000066,color:#FFFFFF,rx:12,ry:12
classDef EnvironmentStyle stroke:#A865B5,rx:12,ry:12,fill:none,stroke-dasharray:8
classDef PersistentStyle stroke:#808080,rx:12,ry:12,fill:none,stroke-dasharray:8

class EnvVM EnvironmentStyle
class PersistentVM PersistentStyle
```

Managed resources are associated with the Instance using [owner references](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) where applicable.

## Reconciliation Status

### Namespace selection

The Instance controller reconciles an Instance only when its namespace matches the configured label selector:

- The `--namespace-whitelist` flag defaults to `production=true` when running the operator directly.
- The Helm chart configures `configurations.generic.whitelistLabels` (default: `crownlabs.polito.it/operator-selector=production`) and passes it to the operator.

If the namespace does not match, reconciliation is skipped.

### Instance phase and retries

Each reconciliation follows this path:

`Instance → reconcile each environment → update environment phases → calculate Instance status.phase`

The controller derives each environment's phase from its Deployment, VM, or VMI status; VM image provisioning can appear as `Importing`, followed by `Starting`, `Running`, and eventually `Ready`. See [statusinspection.go](./statusinspection.go).

An Instance can have environments in different phases, so its phase is a summary, not an average. The controller applies the following rules in priority order; a partially ready Instance can report `Running`, while failures take precedence over quota or readiness:

| Priority | Instance `status.phase` | Condition |
| --- | --- | --- |
| 1 | `Failed` | At least one environment is `Failed` or `CreationLoopBackoff`. |
| 2 | `ResourceQuotaExceeded` | At least one environment has this phase due to the reached resource quota limitations, and none is `Failed` or `CreationLoopBackoff`. |
| 3 | `Ready` | Every environment is ready. |
| 4 | `Running` | At least one environment is `Ready` or `Running`. |
| 5 | `Starting` | At least one environment is `Starting` or `Importing`. |
| 6 | `Stopping` | At least one environment is stopping. |
| 7 | `Off` | The environment list is non-empty and every environment is off. |
| — | `Unset` | The environment list is empty or none of the rules above matches. |

Errors take two paths:

- **Resource quota:** mark the affected environment `ResourceQuotaExceeded` and retry reconciliation after one minute. If another environment has failed, the aggregate Instance phase is still `Failed`.
- **Other reconciliation errors:** except for Kubernetes conflicts, mark all environment phases `CreationLoopBackoff`; the aggregate phase becomes `Failed`.

## Exposition through Gateway API

The Instance Operator exposes VM and container environments through Kubernetes Services and Gateway API `HTTPRoute` resources in the same namespace of the Instance. For the broader proxy architecture and routing configuration, see the [Gateway deployment documentation](../../../deploy/crownlabs/gateway.md).

### Configuration and namespace attachment

The `--gateway-api-refs-values` flag selects the target Gateway using the `<namespace>/<name>` format (for example, `crownlabs-production/crownlabs-main`). Its parser trims surrounding whitespace and requires exactly one slash with non-empty components; it validates the format but does not check whether the Gateway exists.

The Tenant Operator parses configured key-value pairs at startup and applies the resulting common labels during namespace reconciliation. For Instance `HTTPRoute` resources to attach, the `crownlabs.polito.it/gw-access` label must match the Gateway listener's `allowedRoutes` namespace selector. Configure the labels through [`tenantNamespaceCommonLabels`](../../deploy/operator/values.yaml).

### Service and Route lifecycle

For each running environment, the controller first ensures a headless Service (`clusterIP: "None"`) and then creates or updates the associated `HTTPRoute`. Each route has a single parent Gateway reference and one rule. The rule matches a path prefix (for example, `/instance/<instance-uid>/<env-name>`), forwards traffic to the environment Service, and sets request and backend-request timeouts that default to `3600s`. Depending on the environment, it also applies filters such as URL rewriting or native VNC request-header modification.

After reconciling the route, the controller reads the Gateway's `Accepted` condition from its status and records the result in `.status.environments[].expositionAccepted`. An `expositionAccepted` value of `false` is expected when no public URL is configured, for example when an environment is accessed only through the WebSSH Bastion. If a public URL is expected, a persistent `false` may indicate a listener-selector or Gateway configuration mismatch.

When an Instance is stopped, it removes the Service first and then the `HTTPRoute`. This toggle controls exposure, not the eventual deletion of the workload. See the [exposition.go](exposition.go) source file for implementation details.

The Bastion has its own `webssh.expositionEnabled` toggle. It controls creation of the Bastion's `HTTPRoute` while its daemon Pods remain running.

> **Note**: The controller reconciles `HTTPRoute` resources during Instance reconciliation but does not watch them. It owns `Deployment`, `VirtualMachine`, `PersistentVolumeClaim`, and `Service` resources, and explicitly watches `VirtualMachineInstance` resources. For a route change, it does not implement a separate create-before-destroy handover between old and new routes.

### Headless Services

Environment Services are headless, so DNS resolves to the selected environment Pod rather than a virtual ClusterIP. If the Pod IP changes, DNS follows the selected endpoint without requiring a Service configuration rewrite. The controller stores the resolved active Pod or VMI address in `.status.environments[].ip` and filters out Pods that are terminating or in a terminal phase.

Existing Services retain their previous ClusterIP configuration: the controller only sets the Service spec at creation, and Kubernetes does not allow changing an allocated ClusterIP to `"None"` in place.


### GUI route helpers

The `Exposition`-named helpers keep route paths and status URLs consistent:

- `ExpositionGUIPath`: path to an environment's GUI VNC or Standalone route.
- `ExpositionGUICleanPath`: clean route path without regex.
- `ExpositionGuiStatusURL`: instance GUI status URL.
- `ExpositionGuiStatusInstanceURL`: root instance URL.

## Instance Services Public Exposure

The Instance services public-exposure feature makes services running inside an Instance (for example, a web server in a VM) reachable from outside the cluster. It creates a Kubernetes `Service` of type `LoadBalancer`, mapping a public port to each requested target port. A LoadBalancer controller, such as Cilium LB-IPAM or MetalLB, assigns and advertises the IP.

### Reconcile flow

- A user updates the Instance CR (for example using `kubectl apply -f instance-spec.yaml`) or submits the request through the frontend.
- The feature is enforced only if the referenced Template has `spec.allowPublicExposure: true`, the Instance is running, and the Template has exactly one environment. Otherwise, the exposure Service and status are removed.
- For an eligible Instance with a non-empty `spec.publicExposure.ports`, the controller creates or updates a `LoadBalancer` Service and assigns an IP from the configured pool. Explicit external ports are honored; a `port: 0` request is assigned the first available port starting at `49152`.
- The operator updates `status.publicExposure` and creates the corresponding `NetworkPolicy`. Status is set to `Provisioning` while waiting for the LoadBalancer IP, then to `Ready` when an IP is reported.
- The controller watches owned Services and reconciles the Instance when the LoadBalancer controller updates the Service status.

### Implementation reference

- `publicexposure.go` — entry point (`EnforcePublicExposure`) and Service creation, update, deletion, and status handling.
- `ip_manager.go` — IP/port allocation (`BuildPrioritizedIPPool`, `FindBestIPAndAssignPorts`, `UpdateUsedPortsByIP`, `tryAssignPorts`, `splitPorts`).
- `networkpolicy.go` — creation and removal of the `NetworkPolicy` for an active public exposure.
- `../utils/ip.go` — parsing IP pools (CIDRs, ranges, and single IPs) via `ParseIPPool`; the utility currently targets IPv4.
- `../forge/loadbalancers.go` — LoadBalancer Service metadata, names, labels, and annotations.

### IP and port allocation

The IP pool is configured through Helm and passed to the operator as `PublicExposureOpts.IPPool`. Entries can be single IPs, ranges, or CIDRs; parsing is implemented in `../utils/ip.go`.

Before allocation, the operator scans matching public-exposure LoadBalancer Services and records their annotated IPs and public ports in a `usedPortsByIP` map (`ip_manager.go::UpdateUsedPortsByIP`). It prioritizes IPs already in use to encourage reuse, then unused pool IPs; an Instance's current IP is preferred when it remains in the configured pool.

Explicit external ports are allocated before automatic ones. For `port: 0`, the allocator selects the first available port from `49152` through `65535`. The chosen IP is requested using the configured annotation key, while Instance status reports the actual IP provided by the LoadBalancer controller.

### Helm configuration

The current defaults target Cilium LB-IPAM:

```yaml
configurations:
  publicExposure:
    ipPool:
      - "130.192.77.93-130.192.77.95"
    commonAnnotations: "lbipam.cilium.io/sharing-key=crownlabs-pe,lbipam.cilium.io/sharing-cross-namespace=*"
    commonLabels: "lb-ipam.cilium.io/pool=public"
    loadBalancerIPsKey: "lbipam.cilium.io/ips"
```

With Cilium LB-IPAM, a sharing key is scoped to one namespace. Cross-namespace sharing must be enabled on all Services sharing an IP; the current comma-separated configuration supports `*` for this setting. Do not include addresses of LoadBalancer Services that cannot be shared (such as the SSH bastion) in the pool. The operator only accounts for its own public-exposure Services when checking IP and port allocations, so pin the bastion to an address outside the pool (for example, `lbipam.cilium.io/ips: "130.192.77.92"` in `bastion.serviceAnnotations`).

For MetalLB (for example, on a local kind cluster), configure:

```yaml
configurations:
  publicExposure:
    ipPool:
      - "172.18.0.240-172.18.0.249"
      - "172.18.0.250/30"
    commonAnnotations: "metallb.universe.tf/allow-shared-ip=pe"
    loadBalancerIPsKey: "metallb.universe.tf/loadBalancerIPs"
```

Common labels and annotations are enforced on every reconciliation, so changes are propagated to existing Services. A compatible LoadBalancer controller must be installed and configured to handle the selected annotation and IP pool.

### API constraints and runtime example

Kubernetes CRD validation enforces field constraints such as port ranges and supported protocols. `ValidatePublicExposureRequest` additionally rejects duplicate requested ports and duplicate target ports. Invalid requests set `status.publicExposure.phase` to `Error` with an explanatory message. When changing a request, a formerly automatic port can be reassigned to a new explicit request, and the automatic mapping may receive a different port.

The [Instance CRD](../../deploy/crds/crownlabs.polito.it_instances.yaml) defines `spec.publicExposure` and `status.publicExposure`; `spec.allowPublicExposure` is defined by the [Template CRD](../../deploy/crds/crownlabs.polito.it_templates.yaml). Public-exposure Helm settings are in [`values.yaml`](../../deploy/instance-operator/values.yaml), and the [deployment template](../../deploy/instance-operator/templates/deployment.yaml) passes the `--public-exposure-loadbalancer-ips-key` annotation key.

Example request:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: Instance
metadata:
  name: example-instance
spec:
  ...
  publicExposure:
    ports:
      - name: web
        protocol: TCP
        targetPort: 80
        port: 0        # Assign an external port automatically
      - name: ssh
        protocol: TCP
        targetPort: 22
        port: 2222     # Request this external port
```

Example status after successful reconciliation (the automatically assigned port and IP depend on availability):

```yaml
status:
  ...
  publicExposure:
    externalIP: 172.18.0.241
    phase: Ready
    message: "Public exposure completed successfully."
    ports:
      - name: web
        port: 49152
        protocol: TCP
        targetPort: 80
      - name: ssh
        port: 2222
        protocol: TCP
        targetPort: 22
```

## Persistent Environments

### Persistent VMs

The Instance Operator enables the creation of persistent Virtual Machines (VM), i.e., VMs that can be stopped and restarted, deleted and recreated while keeping all the modifications done on the VM image disk.
In order to use this feature, the [CDI operator](https://github.com/kubevirt/containerized-data-importer) has to be installed.

Provided that the CDI Operator has been deployed, the Instance Operator spawns a persistent VM similarly to a normal (i.e. non-persistent) one. To this end, the selection about which kind of VM is wanted, i.e. persistent or not, is performed looking at the corresponding field in the `template` spec. In the same way you can choose the size of the persistent disk that the VM will have.

Focusing on the resources created by the controller, it is worth highlighting that in the persistent case the Instance Operator instantiates a KubeVirt VirtualMachine object instead of a simple VirtualMachineInstance one. Indeed, this design choice allows to delegate the start and stop process of a VM to KubeVirt itself. Hence, a persistent VM can be easily stopped and started again modifying the `running` field of the Instance resource (optionally through the graphical user interface).

The Instance controller does not watch DataVolumes or filter their events with a predicate. During reconciliation of a persistent VM environment, it creates the DataVolume and VirtualMachine; CDI watches the DataVolume and manages the associated PVC and image import.
The PVC represents a request for a PersistentVolume (PV). In other words thanks to the PVC a persistent disk is created and reserved for the VM.

The CDI import process loads the selected image into the PVC and can take several minutes, depending on the image size. KubeVirt uses the DataVolume-backed storage for the VM.

N.B. The process of creating a persistent VirtualMachine can take, as said, a bit more time with the respect to a normal one (5-10 mins). However when you restart the VM you will not have to wait such time.

### Attachable Storage

The Instance Operator can mount two types of AttachableVolumes to the running instance, that are the user's personal storage (aka `MyDrive`) and `SharedVolume`s. 

The Instance Operator mounts or not the user's personal storage inside an Environment, based on the `MountMyDriveVolume` flag inside each Environment that can be found in an Instance Resource.

The Instance Operator, also, mounts all SharedVolumes mentioned inside an Environment, based on the `SharedVolumeMounts` array inside each Environment that can be found in an Instance Resource.

This operation is performed both for Containers and VirtualMachines. 
In both cases, for SharedVolumes, the Instance Operator creates a PVC (known as "mirror PVC") in the tenant's namespace, that will be used to refer to the original PVC without moving it from the workspace namespace (as `Pod`s cannot refer to PVC across namespaces).

But more specifically:
- for Containers, the mirror PVCs are directly mounted on the `Pod` as `VolumeMount`.
- for Virtual Machines, the mirror PVCs are attached to the `Pod`: then, to use them in the VM, cloud-init is used to add the mount point to the VM's `/etc/fstab` file and the machine tries to mount it using the virtio Filesystem.

## Node selection

Kubernetes chooses a physical node for each VM or container instance by default. Placement can be controlled by adding labels to physical nodes and configuring the Template's top-level `spec.nodeSelector`.

### Label physical nodes

For example, inspect the labels on a worker node:

```yaml
apiVersion: v1
kind: Node
metadata:
  annotations:
    projectcalico.org/IPv4Address: 192.168.24.25/26
creationTimestamp: "2021-04-29T16:33:48Z"
labels:
  beta.kubernetes.io/arch: amd64
  cpumanager: "false"
  crownlabs.polito.it/gpu-available: "true"
  crownlabs.polito.it/node-size: big
  crownlabs.polito.it/node-name: worker-2
```

Here, `gpu-available` indicates whether a GPU is available, while `node-size` and `node-name` are labels with arbitrary values. 

### Configure the Template

For example, inspect the `vscode-rust` Template in the `workspace-sid` namespace. The relevant part of the output is:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: Template
metadata:
  name: vscode-rust
  namespace: workspace-sid
spec:
  allowPublicExposure: false
  cleanup:
    deleteAfterCreation: 30d
  nodeSelector: {}
  environmentList:
  - containerStartupOptions:
      contentPath: /vscode/workspace
      enforceWorkdir: false
    disableControls: false
    environmentType: Standalone
    guiMode: Web
    image: crownlabs/vscode-rust:v0.2.0
    mode: Standard
    mountMyDriveVolume: false
    name: vscode-environment
    persistent: true
```

An empty `nodeSelector` enables users to choose among any labels available on physical nodes. For example, an Instance can be placed using the `gpu-available`, `node-size`, or `node-name` labels shown above.

If instances must run only on nodes with a particular characteristic, list the permitted labels in the Template instead:

```yaml
spec:
  nodeSelector:
    crownlabs.polito.it/gpu-available: "true"
```

The Template selector determines which labels are applied to the workload:

| Template `spec.nodeSelector` | Instance placement |
| --- | --- |
| Not set | The Instance cannot select a target node. |
| Empty (`{}`) | The Instance can select using labels present on physical nodes. |
| Contains labels | The Instance can run only on nodes matching those labels. |

```mermaid
flowchart TD
    A{"Template has<br/>node selector?"} -->|NO| B["Instance cannot select the<br/>target execution node"]
    A -->|YES| C{"Is the node selector<br/>empty?"}
    C -->|NO| D["Instance can be executed<br/>only on the nodes with the<br/>label specified in the<br/>template selector"]
    C -->|YES| E["Instance can be executed<br/>based on any label present<br/>on the physical nodes"]
```

The [`NodeSelectorLabels` helper](../forge/containers.go#L472) implements this behavior for container and VM workloads.

## Instance Activity Tracking

Last-activity tracking and inactivity policies are handled by the Instance Automation Operator, not by this Operator. See the [Instance Automation Operator documentation](../instautoctrl/README.md#instance-inactive-termination-controller).

## Build from Source

Use the Go version declared in `go.mod` and build the operator with:

```bash
go build ./cmd/instance-operator/main.go
```

