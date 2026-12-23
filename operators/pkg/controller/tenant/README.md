# Tenant Controller

The Tenant Controller reconciles `Tenant` resources, which represent CrownLabs users and their workspace subscriptions. Its entrypoint is in [reconciler.go](reconciler.go).

## API and CRDs

- [`tenant_types.go`](../../../api/v1alpha2/tenant_types.go) — Tenant API type.
- [Tenant CRD](../../../deploy/crds/crownlabs.polito.it_tenants.yaml).

## Reconciliation and managed resources

Reconciliation is triggered by changes to a Tenant and by changes to resources managed by the controller. A rescheduler also periodically requests reconciliation after a delay between `--reschedule-min` and `--reschedule-max` (one and seven days by default). Reconciliation steps run sequentially: some errors abort the current run, while Keycloak status or role-sync errors are recorded and later steps may still be attempted. When `--wait-user-verification` is enabled (the default), an unverified or unverifiable user causes resource provisioning to be skipped.

For each Tenant, the controller:

- Updates Tenant labels with the user's first and last name.
- Creates or updates the tenant namespace and its labels, combining static labels configured at startup with labels derived from the Tenant.
- Creates an aggregate `ResourceQuota`, RoleBindings, a ClusterRole and a ClusterRoleBinding, plus NetworkPolicies that allow access to the user's own Instances and deny access to other users' Instances.
- Synchronizes workspace subscriptions: reports subscriptions to nonexistent Workspaces in Tenant status and adds labels for existing subscriptions.
- Creates or updates the corresponding Keycloak user and assigns roles for subscribed Workspaces.
- Deletes managed resources when the Tenant is deleted.

### Aggregate Tenant ResourceQuota

The controller computes the quota for the Tenant namespace by summing the quotas of the Tenant's existing subscribed Workspaces and the optional `spec.personalWorkspace` quota. Configured operator caps can limit the aggregate CPU, memory, and Instance count. See the [aggregation implementation](../../forge/resourcequota.go) and [`ResourceSpec` API type](../../../api/common/quota.go).

The default operator caps are 10 Instances, 25 CPU cores, and 50 GB of memory per Tenant; they can be changed with `--cap-instance`, `--cap-cpu`, and `--cap-memory-giga`. A cap limits the aggregate allowance and does not change the values declared in each Workspace.

The resulting Kubernetes `ResourceQuota` applies namespace-wide hard limits to CPU and memory requests/limits, requested storage, the CrownLabs Instance count, and configured extended resources. The Instance count uses `count/instances.crownlabs.polito.it` and includes all Instance objects in the namespace, including paused Instances. This differs from the per-Workspace admission check, which counts only running Instances and checks the new or resumed Instance against its own Workspace quota. See [Workspace quota fields](../workspace/README.md#workspace-resource-quotas) and [Instance quota validation](../../../README.md#workspace-and-personal-workspace-quotas).

An example Tenant manifest is shown below:

```yaml
apiVersion: crownlabs.polito.it/v1alpha2
kind: Tenant
metadata:
  name: s343940
spec:
  firstName: John
  lastName: Doe
  personalWorkspace:
    cpu: 4
    memory: 8Gi
    instances: 2
    disk: 10Gi
    otherResources:
      nvidia.com/gpu: "0"
```

For example, if a Tenant is subscribed to Workspaces with CPU quotas of 10 and 8 cores and has a Personal Workspace quota of 4 cores, the aggregate CPU allowance is 22 cores, subject to the configured cap. Updating a quota changes the corresponding hard limit, but does not evict or resize resources that are already running. A lower aggregate limit can therefore leave current usage above the new limit; Kubernetes will reject subsequent resource creation that exceeds it.

### Personal storage

When the tenant namespace exists, the controller creates the user's backing PVC in the configured shared namespace. Once the PVC is bound, it creates a mirror PVC in the tenant namespace and runs PVC provisioning.

The backing PVC is created in the shared namespace configured by `--mydrive-pvcs-namespace`, so it survives temporary deletion of the tenant namespace (for example, during inactivity cleanup). Deleting the Tenant resource explicitly deletes its backing PVC. The requested size is configured by `--mydrive-pvcs-size` (default `1Gi`); the storage class is configured by `--mydrive-pvcs-storage-class-name`.

### Workspace notifications

With `--enable-workspace-notifications`, the operator emails a tenant when they become a `user` or `manager` of a Workspace, and when they are removed from it. It uses the `tenant_workspace_added_notification.yaml` and `tenant_workspace_removed_notification.yaml` templates from [CrownMail](../../utils/mail/README.md).

Candidates are not notified until their request is approved; rejected requests do not trigger notifications. Base Workspaces configured through `--base-workspaces` are never notified. Tenants are notified only after verifying their email address in Keycloak, regardless of `--wait-user-verification`, and then about all their current Workspaces. When the Keycloak webhook is configured, `admin.USER-UPDATE` and `access.CUSTOM_REQUIRED_ACTION` events trigger a Tenant reconciliation; see the [Keycloak setup documentation](../../../Keycloak.md). Without those events, verification is detected at the next Tenant reconciliation, for example after the first frontend login updates `spec.lastLogin` or at a periodic requeue (`--reschedule-min`/`--reschedule-max`, one to seven days by default). Without Keycloak, tenants are notified anyway. Deleting a Workspace removes it from its tenants, which triggers a removal email.

Each notified Workspace is tracked by a Tenant annotation named `notified-workspace.crownlabs.polito.it/<workspace>`. Its value is the time the addition was recorded in RFC 3339 format, for example `2026-11-18T10:30:00Z`.

- The annotation is created after the addition email is sent and deleted after the removal email is sent. Re-adding the Tenant then sends a new email.
- A failed email leaves the annotation unchanged and is retried at the next reconciliation without affecting Tenant readiness.
- An annotation for a Workspace the Tenant no longer belongs to is treated as a removal: the annotation is deleted and a removal email is sent. To mark a Workspace as already notified (for example, during a bulk import), set its annotation in the same request that adds the subscription, or keep notifications disabled for the first reconciliation.
- Annotations are maintained even while notifications are disabled, so enabling notifications does not send emails for earlier changes. In that case, the value is prefixed with `dry-run:`, such as `dry-run:2026-11-18T10:30:00Z`; the timestamp records when the addition was detected.
- Workspaces without an annotation are treated as new, including for Tenants created before notifications were introduced. To avoid emailing everyone on first rollout, deploy with notifications disabled, let the controller record current subscriptions, and enable notifications afterwards.

## Keycloak

The controller manages Tenant users and their Workspace roles in Keycloak. It requires a dedicated Keycloak client with appropriate authorization; see the [Keycloak setup documentation](../../../Keycloak.md).

## Main operator runtime

The Tenant and Workspace controllers run in the main operator binary. From the `operators/` module root, a local run can be started with:

```bash
go run cmd/operator/main.go \
  --target-label=crownlabs.polito.it/operator-selector=local \
  --keycloak-url="${KEYCLOAK_URL}" \
  --keycloak-realm="${KEYCLOAK_REALM}" \
  --keycloak-client-id="${KEYCLOAK_CLIENT_ID}" \
  --keycloak-client-secret="${KEYCLOAK_CLIENT_SECRET}" \
  --keycloak-roles-client-id="${KEYCLOAK_TARGET_CLIENT}" \
  --enable-tenant=true \
  --enable-workspace=true \
  --enable-webhooks=false \
  --mydrive-pvcs-size="${MYDRIVE_PVCS_SIZE}" \
  --mydrive-pvcs-storage-class-name="${MYDRIVE_PVCS_STORAGE_CLASS}" \
  --mydrive-pvcs-namespace="${MYDRIVE_PVCS_NAMESPACE}"
```

Relevant operator arguments include:

- `--target-label`: `key=value` label selector used by controllers to select managed resources.
- `--tenant-namespace-common-labels`: comma-separated `key=value` labels added to tenant namespaces.
- `--keycloak-url`, `--keycloak-realm`, `--keycloak-client-id`, `--keycloak-client-secret`, and `--keycloak-roles-client-id`: Keycloak connection and role configuration.
- `--enable-tenant`, `--enable-workspace`, `--enable-instance`, and `--enable-webhooks`: enable the corresponding controllers or webhooks.
- `--enable-workspace-notifications`, `--mail-config-dir`, and `--mail-template-dir`: configure Workspace notification email.
- `--wait-user-verification`: whether Tenant resource creation waits for Keycloak email verification.
- `--base-workspaces`: comma-separated Workspaces enforced for every Tenant.
- `--mydrive-pvcs-size`, `--mydrive-pvcs-storage-class-name`, and `--mydrive-pvcs-namespace`: configure personal storage.

For local development, set the required environment variables and run `make run-operator` from the `operators/` module root.
