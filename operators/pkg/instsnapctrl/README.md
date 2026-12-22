# CrownLabs InstanceSnapshot Controller

The InstanceSnapshot controller creates a reusable copy of a VM disk through a CDI `DataVolume` clone. It runs in the main `operator` process and watches namespaced `InstanceSnapshot` resources (`crownlabs.polito.it/v1alpha2`) and their owned DataVolumes. The resulting DataVolume and PVC have the same name and namespace as the snapshot.

The implementation is in [controller.go](controller.go), with admission checks in the [snapshot webhook](../controller/instancesnapshot/webhook/validator.go) and [instance webhook](../controller/instance/webhook/validator.go).

## Snapshot API

Create the resource in the destination namespace, referencing the source Instance and its environment explicitly:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: InstanceSnapshot
metadata:
  name: ubuntu-lab-snapshot
  namespace: crownlabs-public-snapshots
  labels:
    crownlabs.polito.it/tenant: mario
spec:
  instanceRef:
    name: ubuntu-lab
    namespace: tenant-mario
  environment: desktop
  imageName: ubuntu-lab
  description: Base disk for the laboratory
```

For ordinary users, `crownlabs.polito.it/tenant` must be present and equal the authenticated username. Ownership is recorded in this label, replacing the former `spec.tenantRef` field. The source namespace is required by the webhook and has no default. `imageName` and `description` are optional; they become annotations on the DataVolume and do not determine its name.

The entire `spec`, including the descriptive fields, is immutable after creation. The CRD enforces spec immutability, and the validating webhook also prevents changes to the tenant label. These update restrictions apply even to users in the bypass groups. See the [API types](../../api/v1alpha2/instancesnapshot_types.go) and [CRD schema](../../deploy/crds/crownlabs.polito.it_instancesnapshots.yaml).

## Reconciliation and artifacts

The source must have an existing disk PVC and a Template with exactly one environment. Use that environment's name in `spec.environment`. Stop the Instance and wait for its VirtualMachineInstance to disappear before taking the snapshot.

1. The controller adds `instancesnapshot.crownlabs.polito.it/finalizer` using a metadata patch, preserving the immutable spec, and initializes an empty phase to `Pending`.
2. It resolves the source Instance and Template, then checks `Instance.spec.running` and the presence of the source VirtualMachineInstance. A running Instance or a remaining VMI causes reconciliation to retry; these checks happen in the controller, not at snapshot admission.
3. It creates a DataVolume in the snapshot's namespace with `spec.source.pvc` pointing to the source disk. The clone copies the source PVC's storage request, storage class, access modes and volume mode. CDI performs the clone, including cross-namespace data movement when needed.
4. While the DataVolume is non-terminal, the snapshot becomes `Processing`. On CDI `Succeeded`, the controller labels the artifact PVC `crownlabs.polito.it/snapshot-artifact=true` and marks the snapshot `Completed`. On CDI `Failed`, it marks the snapshot `Failed`.

An existing DataVolume at the destination must already be controlled by this snapshot; otherwise the snapshot fails with `ArtifactNotOwned`. Completed and failed snapshots are terminal and are not retried automatically. A new attempt requires a new InstanceSnapshot resource.

Successful status includes the artifact reference and storage size:

```yaml
status:
  phase: Completed
  artifact:
    dataVolumeRef:
      name: ubuntu-lab-snapshot
      namespace: crownlabs-public-snapshots
    volumeSize: 20Gi
```

`volumeSize` is a Kubernetes quantity copied from the DataVolume PVC storage request. It describes the provisioned disk request, not a compressed image size. The DataVolume also carries the `crownlabs.polito.it/image-name`, `crownlabs.polito.it/snapshot-description` and `crownlabs.polito.it/snapshot-tenant` annotations when the corresponding values are available.

On deletion, the finalizer requests deletion of the referenced DataVolume only if it is controlled by that snapshot, then removes itself. An absent artifact is accepted; an unowned DataVolume is left untouched. CDI/Kubernetes handle the dependent PVC cleanup. A failed clone is retained until the snapshot is deleted so it can be inspected.

## Access control

Kubernetes RBAC controls creation in the destination namespace. The snapshot webhook additionally validates the tenant label, permission to publish into the public namespace, and permission to read the source namespace. Ordinary tenants can read sources in:

| Source namespace | Access |
| --- | --- |
| Their own tenant namespace | Allowed. |
| An enrolled workspace namespace | Allowed for users and managers; candidate or failing memberships are excluded. |
| The configured public snapshot namespace | Allowed. |
| Another tenant or an unrelated workspace | Denied. |

Workspace managers do not gain access to the private namespaces of their workspace's tenants. Namespace access is shared with LocalVM validation through `forge.TenantCanReadNamespace`.

Publishing to the public namespace also requires membership in `snapshotPublisherGroup`. The umbrella chart binds this group to `crownlabs-publish-instance-snapshots` through a namespaced RoleBinding; that role grants only `create`, not read, update or delete. The existing view and management roles provide their respective permissions through normal RBAC aggregation.

Membership in `snapshotWebhookBypassGroups` skips the snapshot webhook's creation checks for tenant ownership, source access and publisher membership. It does not grant Kubernetes RBAC permissions. An empty `snapshotPublisherGroup` prevents ordinary users from publishing publicly; bypass users still follow their RBAC permissions.

## Public snapshot namespace

The public snapshot catalog uses `crownlabs-public-snapshots` by default. The Go default is defined by `forge.DefaultPublicSnapshotNamespace` in [namespace.go](../forge/namespace.go) and can be overridden with `--snapshot-public-namespace`.

For Helm deployments, set `configurations.snapshotPublicNamespace` in the operator chart, or `operator.configurations.snapshotPublicNamespace` in the umbrella chart. Both charts explicitly configure the same default in their values. This value is passed to the operator's snapshot and instance admission checks and determines the namespace of the public snapshot publisher RoleBinding.

Volumes in this namespace can be read by every tenant. Publishing remains controlled by `snapshotPublisherGroup` and `webhook.deployment.snapshotWebhookBypassGroups`; the namespace setting does not change those permissions.

## Configuration and deployment

The controller is enabled by `configurations.features.instanceSnapshot` in the operator chart, or `operator.configurations.features.instanceSnapshot` in the umbrella chart. Both charts and the binary default to enabling the controller. Admission checks require the webhook server and validating webhook configuration as well:

```yaml
# Umbrella chart values
operator:
  configurations:
    features:
      instanceSnapshot: true
      instance: true
      webhooks: true
    snapshotPublicNamespace: crownlabs-public-snapshots
    snapshotPublisherGroup: kubernetes:image-publisher
  webhook:
    enableValidating: true
    deployment:
      snapshotWebhookBypassGroups: system:masters,kubernetes:admin
```

The umbrella chart already enables these webhooks. The standalone operator chart defaults `features.webhooks` and `webhook.enableValidating` to `false`, so enable both when deploying it directly. The publisher RoleBinding and user-facing ClusterRoles are supplied by the umbrella chart.

| CLI flag | Binary default | Helm default |
| --- | --- | --- |
| `--enable-instancesnapshot` | `true` | `true` |
| `--snapshot-public-namespace` | `crownlabs-public-snapshots` | `crownlabs-public-snapshots` |
| `--snapshot-publisher-group` | Empty | `kubernetes:image-publisher` |
| `--snapshot-webhook-bypass-groups` | `system:masters` | `system:masters,kubernetes:admin` |

Install the updated InstanceSnapshot CRD before upgrading the operator, and ensure CDI and the storage backend support the required PVC cloning. Provision the destination namespace and label it to match `configurations.targetLabel`: the validating webhook configurations select namespaces using that label. The public namespace setting alone does not create or label the namespace. Clients using the former `spec.tenantRef` field must switch to the tenant label; restart qlkube after applying CRD changes if GraphQL clients consume the schema.

## Starting instances from a snapshot

Use a completed artifact as a Template environment with `environmentType: LocalVM` and `image: <artifact-namespace>/<artifact-name>`. For the example above, the image is `crownlabs-public-snapshots/ubuntu-lab-snapshot`. The instance controller creates a new DataVolume cloned from that PVC.

The instance webhook validates LocalVM sources on Instance creation and when changing a stopped Instance to running:

- The source reference must contain a namespace and PVC name, and the PVC must exist.
- The requesting tenant must be allowed to read the namespace. Outside the public catalog, the PVC must also carry `crownlabs.polito.it/snapshot-artifact=true`.
- The Template environment's `resources.disk` must be at least the larger of the source PVC's storage request and reported capacity. Missing or non-positive source sizes are rejected.

The bypass groups skip namespace and artifact-label authorization checks, but PVC existence and disk-size checks still apply, including for public images.

## Checking and troubleshooting snapshots

Inspect the snapshot, its events, and its DataVolume/PVC in the destination namespace:

```bash
kubectl get isnap -n crownlabs-public-snapshots
kubectl describe isnap ubuntu-lab-snapshot -n crownlabs-public-snapshots
kubectl get datavolume,pvc ubuntu-lab-snapshot -n crownlabs-public-snapshots
```

| Symptom or event | Meaning |
| --- | --- |
| `Pending` with running-Instance/VMI errors in operator logs | Stop the source VM and wait for its VMI to disappear. |
| `Processing` | Inspect the DataVolume's CDI status and events for clone progress or storage problems. |
| `SourceInstanceDeleted` / `TemplateNotFound` | The referenced Instance or its Template was not found; the snapshot is `Failed`. |
| `MultiEnvTemplateNotAllowed` | The Template has zero or multiple environments; the snapshot is `Failed`. |
| `ArtifactNotOwned` | The target or cleanup reference points to a DataVolume not owned by this snapshot. |
| `SnapshotFailed` / `SnapshotCompleted` | CDI reported failure, or the clone succeeded and the artifact PVC was labeled. |

`status.conditions` is part of the API but is not populated by the current controller; use `status.phase`, Kubernetes events and operator logs to diagnose progress.
