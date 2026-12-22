# Instance Operator

Based on [Kubebuilder 2.3](https://github.com/kubernetes-sigs/kubebuilder.git), the operator implements the environment creation logic of CrownLabs.

The next picture shows the general architecture of the Instance Operator.
On the left you can see the controller (in blue) and the two CRDs used to describe the desired status (in green) and better detailed below.
On the right you can see the set of resources that are created for each environment.
It is divided into two parts, one representing the components that are created only in the persistent case (that will be analyzed in the _Persistent Feature_ section), while the other one is the set of resources created in both scenarios (i.e. the VirtualMachine Instance itself and the components useful to connect to it, e.g. secret, service, and HTTPRoute).

```mermaid
flowchart LR
    %% Styling
    classDef blue fill:#5eb5ff,stroke:#111111,stroke-width:1.5px,color:#111111,rx:4,ry:4;
    classDef green fill:#a8f05a,stroke:#111111,stroke-width:1.5px,color:#111111,rx:4,ry:4;
    classDef orange fill:#ffb25e,stroke:#111111,stroke-width:1.5px,color:#111111,rx:4,ry:4;
    classDef gray fill:#c6c6c6,stroke:#111111,stroke-width:1.5px,color:#111111,rx:4,ry:4;
    classDef red fill:#f05454,stroke:#111111,stroke-width:1.5px,color:#111111,rx:4,ry:4;

    %% External nodes
    InstOp["Instance Operator"]:::blue
    Template["Template"]:::green
    Instance["Instance"]:::green

    %% Environment subgraph
    subgraph Env["Environment"]
        direction TB

        subgraph Persistent["Persistent"]
            direction TB
            CDI["CDI Operator"]:::blue
            DV["Datavolume"]:::green
            Importer["Importer Pod"]:::orange
            PVC["PVC"]:::gray
            VM["VM"]:::gray
        end

        Ingress["Ingress"]:::gray
        Secret["Secret"]:::gray
        Service["Service"]:::gray

        OAuth["Oauth2-proxy components"]:::gray
        OAuthDeploy["Oauth2-proxy deployment"]:::gray
        OAuthIngress["Oauth2-proxy Ingress"]:::gray
        OAuthService["Oauth2-proxy Service"]:::gray

        VMI["VMI"]:::red
    end

    %% Relationships
    InstOp -->|Watch| Instance
    Instance -->|Refers to| Template

    InstOp -.->|"Watch / Create (persistent case)"| DV
    InstOp -->|Creates| VM
    InstOp -->|Creates| Ingress
    InstOp -->|Creates| Secret
    InstOp -->|Creates| Service
    InstOp -->|Creates| OAuth
    InstOp -.->|"Create (non persistent case)"| VMI

    Instance -->|Spawns| Env

    CDI -->|Watch| DV
    CDI -->|Creates| Importer
    DV -->|"Import Image"| PVC
    Importer --- DV
    PVC -->|"Give Storage"| VM

    VM -->|Creates| VMI

    OAuth --> OAuthDeploy
    OAuth --> OAuthIngress
    OAuth --> OAuthService

    %% Subgraph borders
    style Env fill:#ffffff,stroke:#111111,stroke-width:1.5px,rx:25,ry:25,color:#111111
    style Persistent fill:#ffffff,stroke:#111111,stroke-width:1.2px,stroke-dasharray:4 4,rx:20,ry:20,color:#111111
```

Upon the creation of an *Instance*, the operator triggers the creation of the following components:
* Kubevirt VirtualMachine Instance and the logic to access the noVNC instance inside the VM (i.e. Service and HTTPRoute)
* A [DataVolume](https://github.com/kubevirt/containerized-data-importer/blob/main/doc/datavolumes.md) (only in case of persistent VMs). It wraps a Persistent Volume Claim (PVC), and takes care of initializing it with the content of the selected VM image through an importer pod.

All those resources are bound to the Instance life-cycle via the [OwnerRef property](https://kubernetes.io/docs/concepts/workloads/controllers/garbage-collection/)

### Gateway API & Exposition Flags

The Instance Operator exposes VM and container instances through Gateway API `HTTPRoute` resources:

#### Runtime Configuration Flags
The Instance Operator behavior is configured through the following runtime command-line flags:
* `--gateway-api-refs-values`: Specifies the target Gateway reference in `<gateway-namespace>/<gateway-name>` format (e.g., `crownlabs-production/crownlabs-main`). The operator parses this string to extract the target namespace and name to populate the `parentRef` field of the `HTTPRoute`. Note that this is a **strictly syntactic parser**: it only validates the format (the presence of the slash separator) but performs no semantic checks. It does not verify if the specified namespace or Gateway actually exist in the cluster. This avoids hardcoding internal names and guarantees maximum flexibility and decoupling from the Gateway's lifecycle.

#### Exposition Enablement Mechanics
To manage the exposure state of services dynamically without destroying or recreating the underlying workloads, CrownLabs uses toggle mechanisms:
* **For WebSSH Bastion**: Controlled via the Helm chart parameter `webssh.expositionEnabled` (which acts as the `exposition enable` flag). Enabling or disabling it toggles the generation of the `HTTPRoute` resource, allowing or blocking external SSH access while the Bastion daemon pods remain running.
* **For Instances (VMs/Containers)**: Controlled via the `running` field in the `InstanceSpec`. For non-persistent environments, when `running` is set to `false`, the operator tears down the exposition objects (`HTTPRoute` and `Service`) to make the instance unreachable, while preserving the environment specification so it can be re-exposed later without data loss.

#### Modular Refactoring: GUI Exposition Functions
To abstract the HTTP route management, all internal GUI exposure path helper functions use the `Exposition` naming:
* `ExpositionGUIPath`: returns the path of the route targeting the environment GUI vnc or Standalone.
* `ExpositionGUICleanPath`: returns the clean path without regex.
* `ExpositionGuiStatusURL`: composes the instance GUI status URL.
* `ExpositionGuiStatusInstanceURL`: composes the root instance URL.

#### Controller & Reconciler Logic
The support for Gateway API resources (such as `HTTPRoute`) was implemented by extending the pre-existing reconciliation builder (`ctrl.NewControllerManagedBy(mgr)` in `SetupWithManager`) rather than introducing a separate Gateway-API builder.
When `--gateway-api-mode` is enabled, Gateway API resources are conditionally registered to the controller builder (`bld.Owns(&gatewayv1.HTTPRoute{})`).
This establishes a controller reference, ensuring that any modifications to the exposed resources in the cluster automatically trigger a reconciliation loop in the operator to restore the correct deployment state.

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

It is important to notice that the Instance Operator has to watch not only Instance resources but also the DataVolumes associated to them. In other words when an Instance or a DataVolume is modified, the controller is triggered and it starts a reconcile process in order to achieve a consistent state in the cluster. Since only one specific change in the DataVolume is important (i.e., when the status Phase becomes Succeeded) and a lot of changes in the Instance do not need controller actions (e.g., those affecting the status) a [Predicate](https://sdk.operatorframework.io/docs/building-operators/golang/references/event-filtering/) has been used. That function acts before the reconcile, working as a filter and letting the reconcile function be called only in the cases explained before.

Focusing now on the operator workflow, once the Instance is deployed, the controller starts creating a DataVolume, which triggers the CDI controller that generates two resources: the PVC and the importer pod.
The PVC represents a request for a PersistentVolume (PV). In other words thanks to the PVC a persistent disk is created and reserved for the VM.

The aim of the importer pod is to extract an image (in this case from a docker registry where it is saved) and load it inside the PVC. This process, depending on the size of the image, can take some minutes. Once the import is completed, the Phase of the DataVolume becomes Succeeded and the Instance Operator wakes up so that all the other resources are created.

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

To provide a consistent and up-to-date view of instance utilization, the Instance Operator performs a periodic, lightweight check on all running instances.
This feature queries Prometheus to retrieve the latest usage metrics (evaluating traffic from Nginx, WebSSH, and direct SSH connections) and updates the `crownlabs.polito.it/last-activity` annotation on the Instance resource accordingly. 

Key aspects of this feature include:
- **Universal tracking:** The activity of all instances is monitored, regardless of whether inactivity or cleanup policies are configured in their respective templates.
- **Randomized reconciliation (Jitter):** To prevent "thundering herd" effects on Prometheus when a large number of instances are running, the operator schedules the next activity check at a randomized interval defined by the `minLastActivityRequeueTime` and `maxLastActivityRequeueTime` Helm parameters.
- **Non-blocking behavior:** If Prometheus is unreachable or queries fail, the operator silently skips the activity update without disrupting the core reconciliation flow of the instance.

This mechanism acts as a reliable source of truth for the instance's last activity, which can then be safely consumed by the Instance Automation Operator (or other external tools) for lifecycle management.

## Build from source

The Instance Operator requires Golang 1.16 and `make`. To build the operator:

```bash
go build ./cmd/instance-operator/main.go
```

