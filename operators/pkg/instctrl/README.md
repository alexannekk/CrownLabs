# Instance Operator

The Instance Operator reconciles CrownLabs `Instance` resources and manages the Kubernetes resources required by their environments.

## Environment Architectures

The following diagrams show the *container-based* and *VM-based* environment flows separately. In both, the Instance references a Template and the Instance Controller reconciles the Instance and its environment. 

### Container-based environment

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

### VM-based environment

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

### Gateway API & Exposition Flags

The Instance Operator exposes VM and container instances through Gateway API `HTTPRoute` resources:

#### Runtime Configuration Flags
The Instance Operator behavior is configured through the following runtime command-line flags:
* `--gateway-api-refs-values`: Specifies the target Gateway reference in `<gateway-namespace>/<gateway-name>` format (e.g., `crownlabs-production/crownlabs-main`). The parser requires exactly one slash and non-empty namespace and name; it trims surrounding whitespace. It does not check whether the referenced namespace or Gateway exists in the cluster.

#### Exposition Enablement Mechanics
To manage the exposure state of services dynamically without destroying or recreating the underlying workloads, CrownLabs uses toggle mechanisms:
* **For WebSSH Bastion**: Controlled via the Helm chart parameter `webssh.expositionEnabled` (which acts as the `exposition enable` flag). Enabling or disabling it toggles the generation of the `HTTPRoute` resource, allowing or blocking external SSH access while the Bastion daemon pods remain running.
* **For Instances (VMs/Containers)**: When `running` is `false`, the operator removes the environment's exposition objects (`HTTPRoute` and `Service`). The effect on the workload itself depends on the environment type and persistence setting; for example, a persistent VM is stopped, while a non-persistent VM is not deleted by this toggle.

#### Modular Refactoring: GUI Exposition Functions
To abstract the HTTP route management, all internal GUI exposure path helper functions use the `Exposition` naming:
* `ExpositionGUIPath`: returns the path of the route targeting the environment GUI vnc or Standalone.
* `ExpositionGUICleanPath`: returns the clean path without regex.
* `ExpositionGuiStatusURL`: composes the instance GUI status URL.
* `ExpositionGuiStatusInstanceURL`: composes the root instance URL.

#### Controller & Reconciler Logic
`HTTPRoute` resources are created and reconciled as part of Instance reconciliation, but the Instance controller does not watch them. Its builder watches `Instance`, owns `Deployment`, `VirtualMachine`, `PersistentVolumeClaim`, and `Service` resources, and explicitly watches `VirtualMachineInstance` resources.

#### Exposition Accepted Status (`expositionAccepted`)
The Instance Custom Resource Definition (CRD) includes the boolean status field `expositionAccepted` under each environment in `.status.environments[].expositionAccepted`.
* **Accepted**: For HTTPRoute, the operator dynamically reads the Gateway's parent binding status to check if it has been accepted by the Gateway controller (using the `RouteConditionAccepted` condition).
* **Troubleshooting**: A status of `false` does not necessarily mean a platform failure. For example, in environments connecting via WebSSH Bastion where a public URL is absent, `false` is acceptable. However, if a public URL is present and `expositionAccepted` remains `false`, it indicates a listener mismatch, missing labels, or configuration issue that requires troubleshooting.

#### Dynamic Environment IP Resolution
To maintain an accurate internal state, the Instance Operator dynamically resolves the actual IP address of the underlying Pod or Virtual Machine Instance (VMI).
This IP is stored in the `Instance` status (`status.environments[].ip`).
During reconciliation, the operator filters out Pods that are terminating (`DeletionTimestamp != nil`) or in a terminal phase (`Failed`/`Succeeded`).
This guarantees that the IP exposed in the status always points to the active workload, which is crucial for routing SSH connections through the Bastion and for reliable activity tracking via Prometheus.


## APIs/CRDs

The Instance Operator implements the backend logic necessary to spawn new environments starting from a predefined template. The operator relies on two Kubernetes Custom Resource Definitions (CRDs) which implement the basic APIs:

- **Template** defines the size of the execution environment (e.g.; Virtual Machine), its base image and a description. This object is created by managers and read by users, while creating new instances.
- **Instance** defines an instance of a certain template. The manipulation of those objects triggers the reconciliation logic in the operator, which creates/destroy associated resources (e.g.; Virtual Machines).

## Persistent Feature

The Instance Operator enables the creation of persistent Virtual Machines (VM), i.e., VMs that can be stopped and restarted, deleted and recreated while keeping all the modifications done on the VM image disk.
In order to use this feature, [the CDI operator](../../../infrastructure/virtualization/README.md) has to be installed.

Provided that the CDI Operator has been deployed, the Instance Operator spawns a persistent VM similarly to a normal (i.e. non-persistent) one. To this end, the selection about which kind of VM is wanted, i.e. persistent or not, is performed looking at the corresponding field in the `template` spec. In the same way you can choose the size of the persistent disk that the VM will have.

Focusing on the resources created by the controller, it is worth highlighting that in the persistent case the Instance Operator instantiates a KubeVirt VirtualMachine object instead of a simple VirtualMachineInstance one. Indeed, this design choice allows to delegate the start and stop process of a VM to KubeVirt itself. Hence, a persistent VM can be easily stopped and started again modifying the `running` field of the Instance resource (optionally through the graphical user interface).

The Instance controller does not watch DataVolumes or filter their events with a predicate. During reconciliation of a persistent VM environment, it creates the DataVolume and VirtualMachine; CDI watches the DataVolume and manages the associated PVC and image import.
The PVC represents a request for a PersistentVolume (PV). In other words thanks to the PVC a persistent disk is created and reserved for the VM.

The CDI import process loads the selected image into the PVC and can take several minutes, depending on the image size. KubeVirt uses the DataVolume-backed storage for the VM.

N.B. The process of creating a persistent VirtualMachine can take, as said, a bit more time with the respect to a normal one (5-10 mins). However when you restart the VM you will not have to wait such time.

## Attachable storage

The Instance Operator can mount two types of AttachableVolumes to the running instance, that are the user's personal storage (aka `MyDrive`) and `SharedVolume`s. 

The Instance Operator mounts or not the user's personal storage inside an Environment, based on the `MountMyDriveVolume` flag inside each Environment that can be found in an Instance Resource.

The Instance Operator, also, mounts all SharedVolumes mentioned inside an Environment, based on the `SharedVolumeMounts` array inside each Environment that can be found in an Instance Resource.

This operation is performed both for Containers and VirtualMachines. 
In both cases, for SharedVolumes, the Instance Operator creates a PVC (known as "mirror PVC") in the tenant's namespace, that will be used to refer to the original PVC without moving it from the workspace namespace (as `Pod`s cannot refer to PVC across namespaces).

But more specifically:
- for Containers, the mirror PVCs are directly mounted on the `Pod` as `VolumeMount`.
- for Virtual Machines, the mirror PVCs are attached to the `Pod`: then, to use them in the VM, cloud-init is used to add the mount point to the VM's `/etc/fstab` file and the machine tries to mount it using the virtio Filesystem.

## Instance Activity Tracking

Last-activity tracking is handled by the separate Instance Automation Operator, not by `instctrl`. For running instances, that controller can query Prometheus for Nginx, WebSSH, and SSH activity and update the `crownlabs.polito.it/last-activity` annotation. It refreshes activity before applying inactivity policies and schedules randomized requeues using its configured minimum and maximum intervals. If Prometheus is unavailable or a query fails, the error is logged and returned for reconciliation retry; the failure is not silently ignored. See the [inactivity and expiration documentation](../../docs/inactivity-expiration-instance.md) for details.

## Build from source

Use the Go version declared in `go.mod` and build the operator with:

```bash
go build ./cmd/instance-operator/main.go
```

