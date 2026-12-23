# CrownLabs Operators

This folder contains the different components that constitute the server-side of the CrownLabs business logic. Specifically, they are either Kubernetes operators or stand-alone components which interact with Kubernetes resources.

## The business components

Crownlabs has several components, mostly operators, which may need to be configured with appropriate labels and/or other information in order to achieve the intended behaviour. These components include:

### CrownLabs Operator

The main operator manages the majority of the CrownLabs platform's core resources, including tenants, workspaces, shared volumes, and cross-namespace PVC provisioning. Its controllers are implemented in the `operator` package.

- **Tenant Controller**: creates tenant namespaces, permissions, personal storage, and corresponding Keycloak users; see the [Tenant Controller README](pkg/controller/tenant/README.md).
- **Workspace Controller**: manages workspace namespaces and permissions, and creates the corresponding Keycloak roles; see the [Workspace Controller README](pkg/controller/workspace/README.md).
- **Instance Admission Webhook**: validates Instance quotas and volume sources; see [Instance Admission Webhook](#instance-admission-webhook).
- **Shared Volume Controller**: reconciles `SharedVolume` resources and provisions their persistent storage.
- **PMP Controller (PVC Mirror Provisioner)**: provisions PVCs that mirror storage from another namespace.
- **Instance Snapshot Controller**: creates reusable disk snapshots by cloning instance volumes; see the [InstanceSnapshot Controller documentation](pkg/instsnapctrl/README.md) for details.
- **Image List Updater**: synchronizes image catalogs from container registries and public snapshots into `ImageList` resources.

### Instance Operator

The instance operator creates and manages VM and container instances, including the Kubernetes resources needed to run and access them. Its controller is implemented in the `instctrl` package.

- **Instance Controller**: creates and manages the environment for VM and container instances; see the [Instance Controller documentation](pkg/instctrl/README.md) for details.

### Instance Automation Controller

This controller automates instance lifecycle management and exam workflows. Its controllers are implemented in the `instautoctrl` package. More details are available in the [Instance Automation Operator documentation](pkg/instautoctrl/README.md).

- **Expiration Controller**: deletes instances when their configured lifetime expires.
- **Inactivity Controller**: pauses or deletes instances that have been unused for the configured period.
- **Submission Controller**: automates the submission of exam files.
- **Termination Controller**: automates instance termination for exams.

### Bastion Operator and SSH access

The Bastion chart bundles the SSH access components and their controller. Its controller is implemented in the `sshctrl` package.

- **SSH Bastion**: provides the SSH service used to connect to instances.
- **Bastion Controller**: synchronizes tenant SSH keys and tracks forwarded SSH connections for monitoring; see the [SSH bastion documentation](pkg/sshctrl/README.md).

### WebSSH

WebSSH is a standalone WebSocket bridge that lets users connect to instances over SSH from their browser. It is deployed alongside the bastion components.

### Exam Agent

The standalone Exam Agent exposes an API for exam workflows to interact with CrownLabs instances and templates. It is separate from the Instance Automation controllers that schedule exam submissions and terminations.

### CrownMail

CrownMail provides the email templates and SMTP configuration consumed by the CrownLabs Operator and Instance Automation Controller; it is not a standalone executable. Its Helm chart packages these resources as a ConfigMap and Secret for the consuming components.

## Folder structure

The main directories and files are organized as follows:

- `api/`: defines the **contract** between the operators and the Kubernetes API. Its versioned types describe the resources the controllers reconcile, while the shared types are reused across those APIs.

  ```text
  api/
  ├── common/    # Describes shared quota, resource, and job-limit structures
  ├── v1alpha1/  # Describes Workspace and ImageList resources
  └── v1alpha2/  # Describes Tenant, Template, Environment, Instance, InstanceSnapshot, etc.
  ```

- `build/`: contains the recipes for building container images consumed by the deployment charts. These contexts keep image-specific dependencies and setup separate from the Go application code.

- `cmd/`: contains the **entrypoints** for CrownLabs components. Each entry point loads its configuration, initializes the required clients and controllers or services, and starts the corresponding executable using implementation packages from `pkg/`.

  ```text
  cmd/
  ├── bastion-operator/     # Entry point for the Bastion Operator
  ├── examagent/            # Entry point for the Exam Agent
  ├── instance-automation/  # Entry point for the Instance Automation controllers
  ├── instance-operator/    # Entry point for the Instance Operator
  ├── operator/             # Entry point for the main CrownLabs Operator
  └── webssh/               # Entry point for the WebSSH component
  ```

- `deploy/`: packages the components for Kubernetes installation. Its charts configure the executables, and its CRDs establish the API types defined in `api/`; the parent CrownLabs chart composes these deployment units.

  ```text
  deploy/
  ├── bastion/  # Deployment chart for the Bastion and WebSSH components
  ├── crds/
  ├── crownmail/  # Deployment chart for the CrownMail component
  ├── exam-agent/  # Deployment chart for the Exam Agent
  ├── instance-operator/  # Deployment chart for the Instance Operator and Instance Automation controllers
  └── operator/  # Deployment chart for the main CrownLabs Operator
  ```

- `docs/`: supplements the component documentation with design and operational guidance. Use it to understand configuration choices and how platform behavior is implemented.

- [`hack/`](hack/README.md): supports code generation and repository maintenance. Its templates are consumed by the generation targets defined in the root `Makefile`.

- `pkg/`: contains the business logic used by the executables in `cmd/`. It is split into focused packages so controllers, resource construction, and shared services can be developed and tested independently.

  ```text
  pkg/
  ├── activity/              # Activity tracking and logging
  ├── clcontext/             # CrownLabs context management
  ├── controller/
  │   ├── common/            # Shared controller helpers
  │   ├── instance/          # Admission validation; reconciliation is in pkg/instctrl/
  │   ├── instancesnapshot/  # Admission validation; reconciliation is in pkg/instsnapctrl/
  │   ├── pmp/               # PVC mirror provisioning
  │   ├── sharedvolume/      # Reconciles SharedVolume resources
  │   ├── tenant/            # Reconciles Tenant resources
  │   └── workspace/         # Reconciles Workspace resources
  ├── examagent/
  ├── forge/                 # Helpers for building resources and related configuration
  ├── imagelist/             # ImageList updater
  ├── instautoctrl/          # Expiration, inactivity, submission, and termination reconcilers
  ├── instctrl/              # Instance reconciler
  ├── instsnapctrl/          # InstanceSnapshot reconciler
  ├── sshctrl/               # Bastion SSH key and connection tracking controller
  ├── storage/
  ├── utils/                 # Shared utility functions and helpers for the various packages
  └── webssh/
  ```

- `samples/`: provides concrete manifests that demonstrate how to create and configure the custom resources defined in `api/`. They are useful when exploring the APIs or preparing resources for a development cluster.

- `tests/`: supplies Kubernetes resource fixtures for tests that need to exercise integration with external resource types. Most Go tests live alongside the implementation they cover in `pkg/`.

- Root build and project files: coordinate the developer workflow, dependency management, and Kubebuilder metadata used by code generation and builds.

  ```text
  go.mod
  go.sum
  Makefile
  PROJECT
  ```

## How to deploy

To simplify the overall deployment and the configuration of the different components, CrownLabs leverages an **Helm** chart.
More details about the chart and the entire deployment process are available in the [CrownLabs deployment guide](../deploy/crownlabs/README.md).

The following instructions, instead focus on the deployment of a **single operator**, for development/testing purposes.

### Pre-requirements (not exhaustive)

Before deploying an operator, make sure that your Kubernetes cluster meets the necessary requirements. This includes having the appropriate version of Kubernetes installed and ensuring that the cluster has sufficient resources to run the operator and its managed components.

Each operator may have additional requirements. For instance, the instance-operator requires **KubeVirt** to be installed and properly configured, as it relies on KubeVirt for managing virtual machines within the Kubernetes cluster.

### Install the CRDs

Before deploying the CrownLabs operators, it is necessary to install the different required CRDs. This can be done manually:

```bash
kubectl apply -f deploy/crds
```

or through the Makefile:

```bash
make install
```

### Deploy the CrownLabs operators

Thanks to the modularity of the Helm charts, it is possible to deploy each operator independently.
The following guide focuses on the **instance-operator**, but it can be trivially adapted to the other components.

First, it is necessary to configure the different parameters (e.g. number of replicas, URLs, credentials, ...), depending on the specific set-up.
In particular, this operation can be completed creating a copy of the [default configuration](deploy/instance-operator/values.yaml), and customizing it with the suitable values.
It is suggested not to edit the configuration in-place, to avoid checking it out inadvertently in the versioning system.

Then, it is possible to proceed with the deployment/upgrade of the instance-operator:

```bash
# Get the version to be deployed (e.g. the latest commit on master)
git fetch origin master
VERSION=$(git show-ref -s origin/master)

# Perform the instance-operator installation/upgrade
helm upgrade crownlabs-instance-operator deploy/instance-operator \
  --install --create-namespace \
  --namespace crownlabs-instance-operator \
  --values path/to/configuration.yaml \
  --set image.tag=${VERSION}
```

## Instance Admission Webhook

The main operator's Instance admission webhook synchronously validates resource availability when an Instance is created or resumed. It also validates Instance volume sources. Its implementation is in [`validator.go`](pkg/controller/instance/webhook/validator.go); the webhook is registered by [`cmd/operator/instance.go`](cmd/operator/instance.go) when webhooks are enabled.

### Workspace and personal-workspace quotas

For each new Instance, the webhook loads its Template and checks the quota of the Workspace that owns that Template. For Personal Workspace Templates, it instead checks the requesting Tenant's `spec.personalWorkspace` quota. On update, it runs these checks when a paused Instance is being resumed; ordinary updates and pauses do not trigger quota validation.

The usage calculation starts with the Instance being admitted, then adds each other running Instance in the same Tenant namespace that belongs to the same Workspace. Suspended Instances are excluded. For those Instances, the webhook sums the declared resource specifications of all environments in their Templates; it compares Instance count, CPU, memory, disk, and each requested extended resource against the Workspace quota. This is quota accounting from Template declarations, not a measurement of live consumption. If a requested extended resource is absent from `otherResources`, its quota is treated as zero.

This per-Workspace check allows the same Tenant to use separate allowances for different Workspaces, in addition to the Personal Workspace allowance. The quota fields and Workspace example are documented in [Workspace resource quotas](pkg/controller/workspace/README.md#workspace-resource-quotas); the Personal Workspace field and the Tenant-wide aggregate quota are documented in [the Tenant Controller README](pkg/controller/tenant/README.md#aggregate-tenant-resourcequota).

### Admission and namespace-wide safety net

The validating webhook configuration intercepts `CREATE` and `UPDATE` requests for `Instance` resources in namespaces matching the operator's configured `targetLabel`, with `failurePolicy: Fail`. Quota validation runs on creation and when an update resumes a paused Instance; ordinary updates and pauses skip the quota check. A rejection fails the API request before the change is persisted. See [`k8s-webhook-config-validating.yaml`](deploy/operator/templates/k8s-webhook-config-validating.yaml).

The webhook's per-Workspace check and Kubernetes `ResourceQuota` serve different purposes. All of a Tenant's Instances share one namespace, so the Tenant controller creates a namespace-wide `ResourceQuota` by summing the Tenant's subscribed Workspace quotas and Personal Workspace quota. Kubernetes enforces this aggregate limit on resource requests, limits, storage, Instance count, and extended resources. Its Instance count includes paused objects, unlike the Workspace admission check. The aggregate quota is a namespace-wide safety barrier, not a replacement for the more specific Workspace admission check; see [Tenant aggregate quotas](pkg/controller/tenant/README.md#aggregate-tenant-resourcequota).

The Instance Operator separately handles Kubernetes quota failures that occur during environment provisioning, including failures reported while creating a PVC, Deployment, or VMI. It marks the affected environment `ResourceQuotaExceeded` and retries after one minute. This is runtime recovery, not another admission validation; see [Instance phase and retries](pkg/instctrl/README.md#instance-phase-and-retries).

See the [Instance API type](api/v1alpha2/instance_types.go), [Tenant API type](api/v1alpha2/tenant_types.go), and [Workspace API type](api/v1alpha1/workspace_types.go).

## CrownLabs Image List Updater

The CrownLabs Image List Updater synchronizes images from container registries and completed public snapshots into cluster-scoped `ImageList` custom resources (`crownlabs.polito.it/v1alpha1`). Each configured source writes its own catalog, identified by `imageListName`.

The updater runs inside the main operator, performs an initial update at startup, and then refreshes the catalogs periodically. Enable it through `configurations.features.imageList` in the operator chart, or `operator.configurations.features.imageList` in the umbrella chart. The umbrella chart enables the feature by default; the standalone operator chart disables it. Both configure a 600-second interval. The Harbor sources are present in both charts; the public snapshot source is added in the umbrella chart. See [Integration with the Operator](#integration-with-the-operator) for the configuration and CLI flags.

### Architecture

The Image List Updater is composed of:

1. **Update Method** (`(*BackgroundUpdater).Update(ctx)`) - Reloads the configuration file and processes each source in sequence. A failed source is logged without stopping the remaining sources; the cycle returns an error if any source fails. A mutex prevents overlapping update cycles.

2. **Periodic Scheduler** (`StartScheduler(ctx)`) - Manages automatic updates at a configurable interval:
   - Runs inside the operator when enabled
   - Prevents concurrent updates with mutex protection
   - Performs initial update on startup, then periodic updates

3. **Configuration System** - Reads source configurations from the `image-lists-sources` ConfigMap containing:
   - Registry URLs and authentication credentials
   - Source types and namespaces for snapshot catalogs
   - Target ImageList resource names

4. **Processing Pipeline**:
   - **Registry sources**: A `Requestor` retrieves image names and tags, and `ProcessImageList` converts them into `ImageListItem` entries. It removes `latest` tags and excludes images without another tag.
   - **Public snapshots**: `PublicSnapshotImageListSource` reads typed snapshot artifacts and produces `ImageListItem` entries directly, preserving local artifact names and volume metadata without registry tag processing.
   - **Saver**: Creates or replaces the catalog's spec, including `registryName`, `projectBaseName` and `images`. A successful empty result persists `images: []` to clear stale entries.

`ProcessSingleRegistryConfigWithItems` returns the processed items after saving them, without querying the source twice or reading the updated ImageList back from the Kubernetes client cache.

### Supported Sources

| Configuration `type` | Implementation | Source |
| --- | --- | --- |
| `docker` | `DockerImageListRequestor` | Docker Registry HTTP API V2. |
| `harbor` | `HarborImageListRequestor` | Harbor REST API v2; requires `project`. |
| `instancesnapshot` | `InstanceSnapshotImageListRequestor` | Legacy registry exports: reads completed snapshots and their export Jobs in `namespace`. Also accepts `instancesnapshots` and `instanceSnapshot`. |
| `public-snapshots` | `PublicSnapshotImageListSource` | Local CDI artifacts referenced by completed snapshots in `namespace`. |

Use `public-snapshots` for the CDI snapshot controller. The legacy `instancesnapshot` source expects export Jobs and cannot discover these local artifacts.

### Local snapshot catalogs

The `public-snapshots` source reads `InstanceSnapshot` resources (`crownlabs.polito.it/v1alpha2`) and publishes their `status.artifact.dataVolumeRef` references. The snapshot controller creates the CDI DataVolume/PVC artifacts; the updater only catalogs them and does not query export Jobs, registries, DataVolumes or PVCs.

#### Source configuration

Add a source to `configurations.imageList.registries` (under `operator` in the umbrella chart). In Helm values, omit `namespace` to inherit `configurations.snapshotPublicNamespace`:

```yaml
- name: snapshots-workspace
  type: public-snapshots
  imageListName: public-local-snapshots
```

This source is defined in the umbrella chart's [values.yaml](../deploy/crownlabs/values.yaml), alongside the Harbor sources. The operator subchart retains its Harbor defaults and provides the ConfigMap template. `name` identifies the source in logs; `imageListName` is the name of the generated Kubernetes resource and is independent of the artifact namespace. Configure the public namespace once through `operator.configurations.snapshotPublicNamespace` (or `configurations.snapshotPublicNamespace` in the operator chart); it defaults to `crownlabs-public-snapshots`. Helm fills in any missing or empty `namespace` on `public-snapshots` sources before writing the ConfigMap. An explicit source namespace is preserved and must be kept aligned with the public access configuration.

For `public-snapshots`, the configuration file consumed by the Go updater must contain `namespace`, which supplies the saved `spec.registryName`; raw configuration files must set it explicitly. The public namespace flag defaults to `forge.DefaultPublicSnapshotNamespace` when running the binary directly, but does not fill in source configuration files. `projectBaseName` is empty and omitted from the serialized spec. Registry fields (`url`, `registryName`, `project`, `username`, `password`) are not used. Assign a distinct `imageListName` to each source so that catalogs do not overwrite one another.

ImageLists are cluster-scoped and readable by every authenticated user. Only publish the public namespace through this source; private and workspace catalogs must be queried through namespaced InstanceSnapshots with the appropriate access checks. The source does not verify that its namespace matches `snapshotPublicNamespace`.

#### Image names and versions

The snapshot controller gives the DataVolume/PVC the same name as the InstanceSnapshot. For resources named `<image-name>-YYYYMMDD-HHmmss`, the catalog splits the final valid date/time suffix into a version and groups artifacts by the remaining prefix. Images are sorted alphabetically and versions by descending timestamp string. For example, snapshots `ubuntu-lab-20260924-103000` and `ubuntu-lab-20260925-090001` produce:

```yaml
apiVersion: crownlabs.polito.it/v1alpha1
kind: ImageList
metadata:
  name: public-local-snapshots
spec:
  registryName: crownlabs-public-snapshots
  images:
    - name: ubuntu-lab
      versions:
        - "20260925-090001"
        - "20260924-103000"
      versionDetails:
        - version: "20260925-090001"
          volumeSize: "20Gi"
        - version: "20260924-103000"
          volumeSize: "10Gi"
```

The suffix is copied from the resource name; it is not derived from `creationTimestamp` or converted to UTC. Sorting therefore follows the encoded timestamps, which may reflect the creator's local time. Only the final suffix is parsed, so image names may contain hyphens and dates. The prefix in the public namespace defines a catalog image even when snapshots come from different source instances; `spec.imageName` does not override artifact identity.

The updater only splits names when `status.artifact.dataVolumeRef.name` matches the snapshot name and the suffix is a real date/time. Older/custom names, invalid dates and different artifact names retain the full artifact name with `versions: []`. If an unversioned artifact coexists with dated versions of the same image, `versions` also contains `""` as the last choice. Duplicate choices are removed.

#### Volume capacity metadata

`versionDetails` is an optional list of metadata keyed by `version`. The public source copies positive `status.artifact.volumeSize` values into `volumeSize` as Kubernetes quantity strings, for example `"20Gi"`. This is the volume capacity, not the compressed size of a registry image.

- Match details by `version`, not by array index: missing, zero and negative sizes produce no metadata entry, while the image version remains available.
- Unversioned artifacts use `version: ""`, including when `versions` is empty.
- Duplicate references to the same artifact produce one entry with the largest reported positive capacity.
- Catalogs without `versionDetails` remain valid. Docker, Harbor and legacy snapshot sources continue to publish names and versions without this metadata.

The API definition and schema are in [imagelist_types.go](api/v1alpha1/imagelist_types.go) and the [ImageList CRD](deploy/crds/crownlabs.polito.it_imagelists.yaml).

#### Frontend and GraphQL consumers

For this catalog, build a `LocalVM` environment whose `image` points to the source PVC:

| Selected version | Environment `image` |
| --- | --- |
| Non-empty version | `registryName + "/" + name + "-" + selectedVersion` |
| Empty version, or `versions: []` | `registryName + "/" + name` |

For the example above, selecting `20260925-090001` yields `crownlabs-public-snapshots/ubuntu-lab-20260925-090001`. Keep this catalog separate from Docker/Harbor catalogs in the frontend because registry tags and local PVC versions use different image references.

After qlkube reloads the updated CRD schema, consumers can query the metadata alongside the existing fields:

```graphql
query publicSnapshotCatalog {
  itPolitoCrownlabsV1alpha1ImageList(name: "public-local-snapshots") {
    spec {
      registryName
      images {
        name
        versions
        versionDetails {
          version
          volumeSize
        }
      }
    }
  }
}
```

The frontend does not list all ImageLists: it fetches only the ones it uses, each one by name, with the [imageList query](../frontend/src/graphql-components/query/imageList.query.graphql), which also requests `versionDetails`. The name of the public catalog is read from `VITE_APP_CROWNLABS_IMAGELIST_PUBLIC_SNAPSHOTS`, set by the frontend Helm chart; see [Frontend image lists](../deploy/crownlabs/README.md#frontend-image-lists) for how the chart chooses it.

#### Refresh behavior and permissions

Only snapshots with `status.phase: Completed`, no deletion timestamp, a non-empty artifact name and an artifact namespace matching the configured namespace are included. An empty source clears stale entries; a failed snapshot list request leaves the existing catalog intact. Additions and deletions are reflected at the next successful refresh. The updater trusts snapshot status and does not check whether the referenced PVC still exists.

The public source needs read access to InstanceSnapshots and get/list/watch/create/update access to ImageLists. It does not need snapshot status writes, Job access or DataVolume permissions. The existing operator ClusterRole already grants the necessary access.

#### Upgrading and checking the catalog

Apply the updated ImageList CRD before upgrading the operator so Kubernetes accepts `versionDetails`:

```bash
# Run from the repository root.
kubectl apply -f operators/deploy/crds/crownlabs.polito.it_imagelists.yaml
```

Configure the public source and deploy the operator, then restart qlkube to reload the schema. After the startup refresh, inspect the catalog with:

```bash
kubectl get imagelist public-local-snapshots -o yaml
```

For an empty catalog, check the configured namespace and the snapshots' phase, deletion timestamp and artifact references. If metadata is missing, check `status.artifact.volumeSize` and confirm the updated CRD is installed. If updates fail, inspect the operator's `imagelist-updater` logs for the source name and target ImageList.

### Architecture and Extensibility

The Image List Updater uses a modular interface-based design that allows easy extension with new registry types:

#### Requestor Interface

Docker, Harbor and legacy registry exports use the `Requestor` interface below. The public snapshot source instead returns typed `[]clv1alpha1.ImageListItem` entries directly through the dedicated path in `public_snapshots.go`.

```go
type Requestor interface {
	// Initialize sets up the requestor with authentication credentials and registry URL
	Initialize(username, password, registryURL string) (bool, error)
	
	// GetImageList retrieves the list of images from the registry
	GetImageList(ctx context.Context) ([]map[string]interface{}, error)
}
```

**Key responsibilities:**
- `Initialize`: Validates credentials and prepares the requestor for API calls
- `GetImageList`: Fetches images from the registry and returns them in a normalized format

#### Saver Interface

The storage layer uses a `Saver` interface for creating/updating ImageList resources:

```go
type Saver interface {
  // CreateOrUpdateImageList creates or updates the Kubernetes ImageList resource with images from a registry
  CreateOrUpdateImageList(registryName, projectBaseName string, images []clv1alpha1.ImageListItem) error
}
```

#### Adding a New Registry Type

To add support for a new registry type:

1. **Create a new requestor struct** in `pkg/imagelist/requestors.go`:
   ```go
   type MyCustomRegistryRequestor struct {
       url         string
       username    string
       password    string
       client      *http.Client
       initialized bool
       log         logr.Logger
   }
   ```

2. **Implement the Requestor interface**:
   ```go
   func (r *MyCustomRegistryRequestor) Initialize(username, password, registryURL string) (bool, error) {
       // Validate credentials and setup
       return true, nil
   }
   
   func (r *MyCustomRegistryRequestor) GetImageList(ctx context.Context) ([]map[string]interface{}, error) {
       // Query registry API and return images
   }
   ```

3. **Create a constructor function**:
   ```go
   func NewMyCustomRegistryRequestor(log logr.Logger) *MyCustomRegistryRequestor {
       return &MyCustomRegistryRequestor{
           client:      &http.Client{},
           initialized: false,
           log:         log,
       }
   }
   ```

4. **Update both processing functions**, `ProcessSingleRegistryConfig` and `ProcessSingleRegistryConfigWithItems`, in `pkg/imagelist/agent.go` to instantiate your requestor when the registry type matches:
   ```go
   case "mycustom":
       requestor = NewMyCustomRegistryRequestor(log)
   ```

5. **Optional: Share configuration** using `RequestersSharedData` map for per-registry settings (e.g., project names):
   ```go
   RequestersSharedData["custom_project_name"] = regConfig.Project
   ```

### Integration with the Operator

The Image List Updater is integrated into the main operator controller and can be enabled via Helm values or command-line flags:

**Via Helm values** (operator chart; nest under `operator` in the umbrella chart):

```yaml
configurations:
  features:
    imageList: true
  snapshotPublicNamespace: crownlabs-public-snapshots
  imageList:
    configFile: /etc/config/registries.yaml
    updateInterval: 600  # seconds
    registries:
      - name: public-snapshots
        type: public-snapshots
        imageListName: public-local-snapshots
```

The example configures only the public catalog. Include the Docker/Harbor entries in `registries` as well to keep those sources enabled: a Helm list override replaces the default list.

**Via command-line flags:**

```bash
--enable-imagelist=true
--image-list-config-file=/etc/config/registries.yaml
--image-list-update-interval=600
```

The binary defaults to `--enable-imagelist=false` and a 300-second interval; a non-positive interval also falls back to 300 seconds. The umbrella chart enables the feature by default, while the standalone operator chart disables it; both configure a 600-second interval. Set the feature flag to `true` to enable updates; when using the operator chart directly, add a `public-snapshots` entry to `configurations.imageList.registries` to include the public catalog.

Use `configurations.features.imageList` to enable or disable updates (under `operator` in the umbrella chart). Omitting `configurations.imageList` from an override file retains the chart's default source list. The feature flag controls ConfigMap generation and the configuration/interval arguments; the optional ConfigMap volume mount is separately conditional on the presence of `configurations.imageList`.

### Registry Configuration (ConfigMap)

The chart renders `configurations.imageList.registries` as a YAML array in the `registries` key of the `image-lists-sources` ConfigMap, mounted at `/etc/config/registries.yaml`. When running the binary directly, provide the same array in the file passed through `--image-list-config-file`. The file must contain at least one source and is reloaded at each update cycle.

```yaml
- name: dockerhub
  type: docker
  url: https://registry.hub.docker.com
  registryName: docker.io
  imageListName: imagelist-docker
  username: ""
  password: ""

- name: harbor
  type: harbor
  url: https://harbor.example.com
  registryName: harbor.example.com
  imageListName: imagelist-harbor
  project: crownlabs-container-disks
  username: admin
  password: password

- name: snapshots-workspace
  type: public-snapshots
  namespace: crownlabs-public-snapshots
  imageListName: public-local-snapshots
```

### Usage

The operator initializes the updater through `imagelist.Initialize` and runs `imagelist.StartScheduler(ctx)` as a manager runnable. Other components can refresh an individual source with `ProcessSingleRegistryConfigWithItems`, passing an existing context, Kubernetes client and logger:

```go
import "github.com/netgroup-polito/CrownLabs/operators/pkg/imagelist"

config := imagelist.RegistryConfig{
    Name:          "public-snapshots",
    Type:          "public-snapshots",
    Namespace:     "crownlabs-public-snapshots",
    ImageListName: "public-local-snapshots",
}
items, err := imagelist.ProcessSingleRegistryConfigWithItems(ctx, &config, k8sClient, log)
```

`items` contains the processed catalog after a successful save. `ProcessSingleRegistryConfig` provides the same operation when only an error result is needed. Direct calls do not acquire the background updater's mutex; callers must coordinate concurrent writes to the same ImageList.
