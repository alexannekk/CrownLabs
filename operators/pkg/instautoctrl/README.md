# Instance Automation Controller

The **Instance Automation Controller** handles all automation tasks related to Instances, covering four main areas: 

1. instance inactivity management;
2. instance expiration handling;
3. instance termination processes; 
4. instance submission workflows.

Each area is covered by a dedicated controller that focuses on a specific aspect of **instance lifecycle management**, ensuring efficient resource utilization and streamlined automation processes.

- Instance Inactive Controller
- Instance Expiration Controller
- Instance Termination Controller
- Instance Submission Controller

The inactivity and expiration controllers help manage unused or expired resources, improving resource utilization while allowing administrators to configure policies, notifications, and annotations. The termination and submission controllers support exam automation by terminating Instances and collecting exam files.

## Instance Inactive Termination Controller

This controller monitors instances and automates actions based on their inactivity status.
If no activity is detected for a period longer than `cleanup.stopAfterInactivity` defined in the associated `Template`:

- **If email notifications are enabled** (`enableInactivityNotifications` is set to `true`), the controller sends warning notifications to the tenant. If the tenant does not access the instance, it is eventually paused (if persistent) or deleted (if non-persistent) after the configured number of alerts are sent.
- **If email notifications are disabled** (`enableInactivityNotifications` is set to `false`), the controller immediately pauses (if persistent) or deletes (if non-persistent) the instance when the timer expires, without sending warning notifications.

Similarly, for persistent instances that are already paused/powered off, a destruction process is handled based on `cleanup.deleteAfterInactivity` (if it is set and different from `never`):

- **If email notifications are enabled**, warning notifications are sent to the tenant before the instance is permanently **destroyed** (deleted) to free up resources.
- **If email notifications are disabled**, the instance is immediately **destroyed** once the powered-off duration exceeds the threshold, without any warning emails.

The powered-off duration is measured from the recorded power-off timestamp, regardless of why the persistent instance was stopped.

The `cleanup.stopAfterInactivity` and `cleanup.deleteAfterInactivity` fields are set to `never` by default, disabling the corresponding inactivity actions when omitted. Running instances can still have their last-activity timestamp refreshed when Prometheus is configured.

However, if desired, default timeouts can be configured at the Helm chart level under the frontend-app configuration (`frontend-app.configuration.defaultTimeouts` parameter, as defined in the `values.yaml` files under `deploy/crownlabs/` and `frontend/deploy/frontend-app/`):

```yaml
defaultTimeouts:
  cleanup:
    stopAfterInactivity: "15d"
    deleteAfterInactivity: "never"
    deleteAfterCreation: "never"
```

These values serve as the default settings for the cleanup options when instances and templates are handled.

### Detailed Behavior

Each reconciliation retrieves the **Instance** identified by its request and its associated **Template**, then determines whether inactivity actions apply to that instance.

Once it realizes that the instance should be monitored, the controller adds several annotations to it.
These include the `crownlabs.polito.it/number-alerts-sent`, which tracks the number of notifications sent to inform the tenant that the instance has been idle for some time and will soon be stopped or deleted.
This number ranges from zero up to a maximum limit defined by `inactiveTerminationMaxNumberOfAlerts`, a custom parameter defined via Helm chart.
This value could be overwritten by the `crownlabs.polito.it/custom-number-alerts` annotation in the associated Template resource. Another annotation is the `crownlabs.polito.it/last-activity`, which records the last time the user accessed the instance via SSH or WebSSH.
When a new email notification is triggered, the controller adds the `crownlabs.polito.it/last-notification-timestamp` to the instance, recording the timestamp of the last sent notification (if the feature is enabled). This annotation is used to determine whether the required interval has elapsed since the previous notification, thereby allowing a new alert to be sent if necessary.
The Helm Chart introduces the `inactiveTerminationNotificationInterval` parameter, which defines the minimum time interval between two consecutive email notifications.
If the interval has passed, a new email is sent; otherwise, the notification is skipped.

Next, the controller checks whether the instance is inactive by comparing its last activity timestamp with the `cleanup.stopAfterInactivity` value specified in the Template.
If the instance is found to be inactive (meaning the remaining time is zero or less), the controller takes action based on whether email notifications are enabled:

- **If email notifications are enabled** (`enableInactivityNotifications` is set to `true`), a series of notification emails are sent to the instance owner. Once the number of alerts reaches a configurable threshold (defined via `inactiveTerminationMaxNumberOfAlerts` in the Chart or via `crownlabs.polito.it/custom-number-alerts` annotation), CrownLabs takes action by pausing the instance if it is persistent, or deleting it if it is non-persistent, followed by a final notification email.
- **If email notifications are disabled** (`enableInactivityNotifications` is set to `false`), CrownLabs immediately takes action (pausing the persistent instance or deleting the non-persistent instance) as soon as the inactivity threshold is exceeded, without sending warning or confirmation emails.
  On the other hand, if the instance is still active (the remaining time is greater than zero), the controller evaluates the remaining time and reschedules the inactivity check when it expires (a one-minute margin is added to the timer to be sure the timer is actually expired).

Finally, if the instance has been paused and the user restarts it, the `crownlabs.polito.it/number-alerts-sent` annotation is reset and the `crownlabs.polito.it/last-activity` annotation is updated.
The controller then evaluates the new remaining time, and the entire monitoring process begins again.
This mechanism relies on the `crownlabs.polito.it/last-running` annotation to detect if the instance has been restarted after being paused.

### Inactivity detection

The controller focuses on one point: understanding if the **Instance** is being used (and it should not be deleted) or it is not being used (and it should be deleted).
An Instance can be accessed by the Crownlabs Frontend or via SSH.
The controller uses **Prometheus** to do this check:

- It uses a custom metric (called **bastion_ssh_connections**) to monitor the SSH accesses. Read [here](../../README.md#bastion-ssh-tracker) for more info on how SSH connections are monitored.
- It uses a custom metric to monitor WebSSH accesses.
- It queries Nginx Ingress Controller request metrics to detect frontend accesses.

Note: a single query on Prometheus cannot return more than **11000 data points**. The `queryStep` Helm parameter controls the resolution of the Prometheus range query used to detect the latest access. Activity refreshes use `maxLastActivityRequeueTime` as their lookback window, so with the default `30s` step and a `6h` lookback the query returns about 720 points per series, well below the Prometheus limit.

The last-activity refresh is performed at the beginning of the inactivity reconciliation, before any action is taken on the instance. Reconciliations are also periodically requeued with a randomized interval between `minLastActivityRequeueTime` and `maxLastActivityRequeueTime` to avoid querying Prometheus for all instances at the same time. If the same instance was checked less than `lastActivityCheckThreshold` ago, the Prometheus query is skipped and the instance is requeued after `lastActivityCheckThreshold`.

If Prometheus is not configured, the controller relies on the activity annotations already present on the Instance. If Prometheus is configured but unavailable, or a health check or activity query fails, the error is logged and returned from reconciliation for retry rather than silently ignored.

When Envoy ALS activity tracking is enabled (`operator.configurations.features.activityTracking: true`), HTTP access logs are also streamed to the unified operator on port `9000` using `als-grpc`. The Prometheus refresh preserves a newer `last-activity` timestamp recorded from ALS instead of moving it backwards. Envoy emits access logs when a stream completes, so long-lived WebSocket connections such as noVNC or WebSSH may not update activity until they close. See the [CrownLabs deployment README](../../../deploy/crownlabs/README.md#instance-activity-tracking-via-envoy-als) for the required `EnvoyProxy` configuration.

After this check, the **crownlabs.polito.it/last-activity** is updated with the most recent timestamp.
If the last access is above the max threshold (defined with the `cleanup.stopAfterInactivity` field in the **Template** resource), the Instance is declared as **inactive** and (if enabled) email notifications start to be sent at regular interval - `inactiveTerminationNotificationInterval` parameter in the Helm chart.
After the maximum time of notifications, the Instance is stopped.

### Watch and Predicates for the reconciler

The **InstanceInactiveTerminationReconciler** is set to watch and react to events related to the following resources in an efficient way:

- **Instances**: if an Instance has been stopped and the user restart is, the reconciler on that Instance must be triggered again to restart the monitoring process. There is a predicate filter (**instanceTriggered**) to let the reconciler reschedule the Instance.
- **Templates**: if the `cleanup.stopAfterInactivity` is set or modified in a template, the associated instances must be reconciled to recalculate the remaining time of the associated instances.
- **Namespaces**: if a `Namespace` is set to be monitored (`label crownlabs.polito.it/instance-inactivity-ignore != true`), all the Instances in that `Namespace` must be reconciled to evaluate their remaining inactivity time. There is a predicate filter (called **inactivityIgnoreNamespace**) to let the reconciler reschedule Instances when a Namespace has to be checked.

### Labels and Annotations

- **crownlabs.polito.it/instance-inactivity-ignore**: `Namespace` label used to ignore the inactivity termination for all the Instances of the entire `Namespace`. Default value (if omitted) is `false`.
- **crownlabs.polito.it/number-alerts-sent**: Instance annotation that stores the number of email notifications sent to the `Tenant`.
- **crownlabs.polito.it/last-notification-timestamp**: Instance annotation that stores the timestamp of the last email notification sent to the `Tenant`.
- **crownlabs.polito.it/last-running**: Instance annotation that stores the previous value of the **Running** field of the Instance. It is used to check whether the `Instances` have been restarted after being paused.
- **crownlabs.polito.it/last-powered-off-timestamp**: Instance annotation that records when the persistent instance was last powered off, as the starting point for `cleanup.deleteAfterInactivity`.
- **crownlabs.polito.it/destruction-alerts-sent**: Instance annotation that stores the number of notifications sent before destroying a powered-off persistent instance.
- **crownlabs.polito.it/last-destruction-notification-timestamp**: Instance annotation that stores when the last destruction warning was sent.
- **crownlabs.polito.it/custom-number-alerts**: Template annotation that stores the override the default `InstanceMaxNumberOfAlerts` in the **InstanceInactiveTerminationReconciler** for a specific template.

## Instance Expiration Controller

This controller verifies whether the instance has exceeded its maximum lifespan, as defined by `cleanup.deleteAfterCreation` in the associated **Template** resource, regardless of recent activity.
If exceeded, the instance and its related resources are deleted.
This provides an activity-independent lifetime limit, for example to remove an exam Instance after the exam has finished.

### Detailed Behavior

Each reconciliation retrieves the requested **Instance** and its associated **Template**. The Instance's maximum lifespan is determined by the Template's `cleanup.deleteAfterCreation` value.

When omitted, this value (`cleanup.deleteAfterCreation`) is set to `never`, meaning the Instance is not scheduled for termination. However, it can be configured with a time interval representing durations in minutes, hours, or days.

When expiration notifications are enabled, the controller sends a warning email after the instance lifespan expires and records the time in the `crownlabs.polito.it/expiring-warning-notification-timestamp` annotation. After the configured `expirationNotificationInterval`, it deletes the Instance and sends a final notification. When expiration notifications are disabled, it deletes the expired Instance immediately without sending emails.

### Watch and Predicates for the reconciler

The **InstanceExpirationReconciler** is set to watch and react to events related to the following resources in an efficient way:

- **Instances**: if an Instance has been stopped and the user restart is, the reconciler on that Instance must be triggered again to restart the monitoring process. There is a predicate filter (**instanceTriggered**) to let the reconciler reschedule the Instance.
- **Templates**: if the `cleanup.deleteAfterCreation` value is set or modified in a template, the associated instances must be reconciled to recalculate the remaining time of the associated instances. There is a predicate filter (**deleteAfterChanged**) to let the reconciler reschedule the Instance to update the new remaining time.
- **Namespaces**: if a `Namespace` is set to be monitored (`ExpirationIgnoreNamespace != true`), all the Instance of that `Namespace` must be reconciled to evaluate the remaining time of the instance. There is a predicate filter (called **expirationIgnoreNamespace**) to let the reconciler reschedule the Instance if a new `Namespace` has to be checked.

### Labels and Annotations

- **crownlabs.polito.it/expiration-ignore**: `Namespace` label used to ignore the expiration for all the Instances of the entire `Namespace`. Default value (if omitted) is `false`.
- **crownlabs.polito.it/expiring-warning-notification-timestamp**: Instance annotation that stores the timestamp of the warning notification sent to the `Tenant`. If it is present, it means that the warning notification has already been sent, therefore the Instance is ready to be deleted after the notification interval.

## Instance Termination Controller

This controller specifically focuses on instance termination in **exam scenarios**. It checks the Instance's `spec.statusCheckURL`: an HTTP `200` means termination is not required, while an HTTP `404` triggers termination. Other unexpected responses or request errors are reported as reconciliation errors.

## Instance Submission Controller

This controller automates **exam submission** workflows by creating a ZIP archive of the instance’s persistent volume, which contains the VM disk.
Once the archive is created, it is uploaded to a configured submission endpoint.
This process is used during exams to collect student submissions in a reproducible and traceable way, ensuring consistency and accountability.

## Helm Chart

The Instance Automation Controller is deployed together with the the Instance Operator as a secondary deployment. The Helm chart for the Instance Operator has been updated to include the deployment of the new Instance Automation controller.

Main controller parameters:

- **mailTemplateDir**: path to the directory containing the crownmail templates.
- **mailConfigDir**: path to the directory containing the crownmail configuration files.

Main automation parameters:

- **enableInstanceSubmission**: flag to enable the Instance Submission controller.
- **enableInstanceTermination**: flag to enable the Instance Termination controller.
- **enableInstanceInactiveTermination**: flag to enable the Instance Inactive Termination controller.
- **enableInstanceExpiration**: flag to enable the Instance Expiration controller.
- **inactiveTerminationMaxNumberOfAlerts**: maximum number of email notifications to send to the Tenant before deleting/pausing the Instance.
- **enableInactivityNotifications**: flag to enable the notification for the Instance Inactive Termination controller.
- **enableExpirationNotifications**: flag to enable the notification for the Instance Expiration Termination controller.
- **inactiveTerminationNotificationInterval**: time interval between two consecutive email notifications.
- **inactiveDestructionNotificationInterval**: time interval between destruction warning notifications for powered-off persistent instances.
- **expirationNotificationInterval**: time interval between the warning notification and the Instance deletion.
- **marginTime**: margin time (in minutes) added when calculating the remaining time for inactivity and expiration checks.
- **minLastActivityRequeueTime**: minimum randomized requeue interval for periodic last-activity refreshes.
- **maxLastActivityRequeueTime**: maximum randomized requeue interval for periodic last-activity refreshes, also used as the Prometheus lookback window for activity queries.
- **lastActivityCheckThreshold**: minimum interval before querying Prometheus again for the same instance.

Main monitoring parameters:

- **prometheusURL**: URL of the Prometheus service in the cluster.
- **queryNginxAvailable**: query to verify that Nginx Ingress Controller metrics are available in Prometheus.
- **queryNginxData**: query to retrieve frontend access metrics for an Instance.
- **queryBastionSSHAvailable**: query to verify if the custom SSH bastion tracker is available and is correctly collecting metrics.
- **queryWebSSHAvailable**: query to verify if the WebSSH (SSH through a new browser terminal) metrics are available.
- **queryBastionSSHData**: query to retrieve info about an Instance access through SSH.
- **queryWebSSHData**: query to retrieve info about an Instance access through WebSSH.
- **queryStep**: step to use in the Prometheus range query to retrieve activity data. The default is `30s`; with the default `maxLastActivityRequeueTime` of `6h`, this stays well below the 11000 samples per query limit.
