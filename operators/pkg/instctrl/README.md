# Instance Operator

The Instance Operator reconciles CrownLabs `Instance` resources and manages the Kubernetes resources required by their environments. The reconciliation loop is located in the `controller.go` file.

## APIs and CRDs

The Instance Operator implements the backend logic necessary to spawn new environments starting from a predefined template. The operator relies on two Kubernetes Custom Resource Definitions (CRDs) which implement the basic APIs:

- **Template** defines the size of the execution environment (e.g.; Virtual Machine), its base image and a description. This object is created by managers and read by users, while creating new instances.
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

## Exposition through Gateway API

The Instance Operator exposes VM and container instances through Gateway API `HTTPRoute` resources:

### Runtime Configuration Flags
The Instance Operator behavior is configured through the following runtime command-line flags:
* `--gateway-api-refs-values`: Specifies the target Gateway reference in `<gateway-namespace>/<gateway-name>` format (e.g., `crownlabs-production/crownlabs-main`). The parser requires exactly one slash and non-empty namespace and name; it trims surrounding whitespace. It does not check whether the referenced namespace or Gateway exists, it only validates the format.

The Tenant Operator also adds configured common labels to tenant namespaces. The `crownlabs.polito.it/gw-access` label must match the Gateway listener's `allowedRoutes` namespace selector for the Instance Operator's `HTTPRoute` resources to attach. These labels are configured through [`tenantNamespaceCommonLabels`](../../deploy/operator/values.yaml).

### Exposition Enablement Mechanics
To manage the exposure state of services dynamically without destroying or recreating the underlying workloads, CrownLabs uses toggle mechanisms:
* **For WebSSH Bastion**: Controlled via the Helm chart parameter `webssh.expositionEnabled` (which acts as the `exposition enable` flag). Enabling or disabling it toggles the generation of the `HTTPRoute` resource, allowing or blocking external SSH access while the Bastion daemon pods remain running.
* **For Instances (VMs/Containers)**: When `running` is `false`, the operator removes the environment's exposition objects (`HTTPRoute` and `Service`). The effect on the workload itself depends on the environment type and persistence setting; for example, a persistent VM is stopped, while a non-persistent VM is not deleted by this toggle.

### GUI Exposure Helpers
To abstract the HTTP route management, all internal GUI exposure path helper functions use the `Exposition` naming:
* `ExpositionGUIPath`: returns the path of the route targeting the environment GUI vnc or Standalone.
* `ExpositionGUICleanPath`: returns the clean path without regex.
* `ExpositionGuiStatusURL`: composes the instance GUI status URL.
* `ExpositionGuiStatusInstanceURL`: composes the root instance URL.

### Controller & Reconciler Logic
`HTTPRoute` resources are created and reconciled as part of Instance reconciliation, but the Instance controller does not watch them due to the dynamic nature of Gateway API bindings. Nevertheless, its builder watches `Instance`, owns `Deployment`, `VirtualMachine`, `PersistentVolumeClaim`, and `Service` resources, and explicitly watches `VirtualMachineInstance` resources.

### Route Acceptance Status (`expositionAccepted`)
The Instance CRD includes the boolean status field `expositionAccepted` under each environment in `.status.environments[].expositionAccepted`.
* **Accepted**: For HTTPRoute, the operator dynamically reads the Gateway's parent binding status to check if it has been accepted by the Gateway controller (using the `RouteConditionAccepted` native condition).
* **Troubleshooting**: A status of `false` does not necessarily mean a platform failure. For example, in environments connecting via WebSSH Bastion where a public URL is absent, `false` is acceptable. However, if a public URL is present and `expositionAccepted` remains `false`, it indicates a listener mismatch, missing labels, or configuration issue that requires troubleshooting.

### Environment IP Resolution
To maintain an accurate internal state, the Instance Operator dynamically resolves the actual IP address of the underlying Pod or Virtual Machine Instance (VMI).
This IP is stored in the `Instance` status (`status.environments[].ip`).
During reconciliation, the operator filters out Pods that are terminating (`DeletionTimestamp != nil`) or in a terminal phase (`Failed`/`Succeeded`).
This guarantees that the IP exposed in the status always points to the active workload, which is crucial for routing SSH connections through the Bastion and for reliable activity tracking via Prometheus.

### HTTPRoute Specification

The operator forges each `HTTPRoute` with exactly one parent reference and one rule. The rule contains a path-prefix match, a backend reference to the environment's Service, request and backend-request timeouts (both default to `3600s`), and filters as required by the environment (for example, URL rewriting).

### Headless Services

Environment Services are created as headless Services (`clusterIP: "None"`). Their DNS records resolve to the selected environment Pod rather than a virtual ClusterIP. Existing Services keep their previous ClusterIP configuration: the controller only sets the Service spec on creation, and Kubernetes does not allow changing an allocated ClusterIP to `"None"` in place.

### Service and Route Reconciliation Order

For a running Instance, the controller ensures the environment Service before creating or updating its `HTTPRoute`, then reads the route's `Accepted` condition into `status.environments[].expositionAccepted`. When the Instance is stopped, it removes the Service and then the `HTTPRoute`. The controller does not implement a separate create-before-destroy handover between old and new routes.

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

### API and configuration references

- CRD schemas: [Instance](../../deploy/crds/crownlabs.polito.it_instances.yaml) (`spec.publicExposure` and `status.publicExposure`) and [Template](../../deploy/crds/crownlabs.polito.it_templates.yaml) (`spec.allowPublicExposure`).
- [Helm values](../../deploy/instance-operator/values.yaml): `configurations.publicExposure`.
- [Deployment template](../../deploy/instance-operator/templates/deployment.yaml): passes the `--public-exposure-loadbalancer-ips-key` annotation key.

### IP and port assignment

1. **IP pool:** configured through Helm and passed to the operator as `PublicExposureOpts.IPPool`. Entries can be single IPs, ranges, or CIDRs; parsing is implemented in `../utils/ip.go`.
2. **Existing allocations:** the operator scans matching public-exposure LoadBalancer Services and records their annotated IPs and public ports in a `usedPortsByIP` map (`ip_manager.go::UpdateUsedPortsByIP`).
3. **IP preference:** used IPs are prioritized before unused ones to encourage reuse. An Instance's current IP is moved to the front when it remains in the configured pool.
4. **Port assignment:** explicitly requested ports are considered before automatic ports. Automatic assignments select the first available port from `49152` through `65535`.
5. **Service and status:** the selected IP is requested using the configured annotation key, while the actual IP reported by the LoadBalancer controller is used in Instance status.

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

### Validation and operational notes

- Kubernetes CRD validation enforces field constraints such as port ranges and supported protocols. `ValidatePublicExposureRequest` additionally rejects duplicate requested ports and duplicate target ports. Invalid requests set `status.publicExposure.phase` to `Error` with an explanatory message.
- Explicit ports are allocated before automatic ones. When changing a request, a formerly automatic port can be reassigned to a new explicit request, and the automatic mapping may receive a different port.
- An automatic public port is the first available port in the configured range, not a random selection.

### Runtime example

Example request conforming to the [Instance CRD](../../deploy/crds/crownlabs.polito.it_instances.yaml):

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

The operator creates or updates the corresponding `LoadBalancer` Service and `NetworkPolicy`. The status phase is `Provisioning` while waiting for an IP, `Ready` once an IP is reported, and `Error` if reconciliation fails.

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

## Instance Activity Tracking

Last-activity tracking and inactivity policies are handled by the Instance Automation Operator, not by this Operator. See the [Instance Automation Operator documentation](../instautoctrl/README.md#instance-inactive-termination-controller).

## Build from Source

Use the Go version declared in `go.mod` and build the operator with:

```bash
go build ./cmd/instance-operator/main.go
```

