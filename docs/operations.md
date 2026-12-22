# Operations

Change the installation through your Terraform settings, then plan and apply. Upgrades, backups and certificate renewal
are in the [deployment guide](deployment-guide.md#10-day-2-operations), and so is
[removing the installation](deployment-guide.md#11-removing-the-installation).

## Things to know

- **Never change `domain`.** Plane's licence is bound to it. The release and namespace are fixed to `plane`; the chart
  also derives `MACHINE_SIGNATURE` from the licence server, domain, namespace and release, which Plane v4 only uses to
  carry over an older install's licence identity (new installs get a key pair stored in the database).
- **App keys are generated once and never rotated** (`plane/<name>/app-keys`). Changing them makes stored encrypted
  data unreadable.
- **Cache:** Valkey runs a primary and a replica in another AZ with automatic failover (`redis.replicas = 1`), like the
  Multi-AZ database and queue. `redis = { replicas = 0 }` gives a single node for test installs.

## Scaling

- **Nodes:** 2 by default, range 2–4 (`node_group.min_size` / `max_size` / `desired_size`). There's no node autoscaler,
  and Terraform sets the node count only when it creates the group. Scale by hand with
  `aws eks update-nodegroup-config --cluster-name <name> --nodegroup-name <group> --scaling-config desiredSize=3`
  (`aws eks list-nodegroups --cluster-name <name>` gives the group name); the next apply leaves it alone. Raising
  `min_size` above the current count makes AWS reject the change.
- **Scaling Plane:** api, worker, web and live run 2 replicas. For more capacity, raise replicas through `plane_values`, e.g.
  `services: { api: { replicas: 4 }, worker: { replicas: 4 } }`, and add nodes to match. There are no autoscalers.

## Rotating the database password

The module generates the RDS master password (user `plane`, which Plane connects as) once; nothing rotates it
automatically. To rotate it, raise `postgres.password_version` (default 1: set 2, later 3, and so on) and apply.
Terraform sets the new password on the cluster in place (RDS applies it at once, even with `apply_immediately = false`)
and adds it to the secret `plane/<name>/postgres` as a new version; the cluster and databases are not replaced. Plane
has a short, planned interruption: new database connections fail until External Secrets syncs the new password (it
re-reads this secret every minute) and Reloader restarts the apps. Any change of the number rotates the password,
including setting it back.

## Updating node images

The nodes run the EKS-optimized Amazon Linux 2023 image, and it doesn't change on its own: an apply never replaces the
nodes because AWS published a newer image. To update them, find the latest release for your Kubernetes version:

```bash
aws ssm get-parameter --region <region> \
  --name /aws/service/eks/optimized-ami/<kubernetes_version>/amazon-linux-2023/x86_64/standard/recommended/release_version \
  --query Parameter.Value --output text
```

Set it as `node_group = { ami_release_version = "<release>" }` (e.g. `"1.36.5-20261119"`) and apply. EKS replaces the
nodes one at a time, draining each first. A node update can't drain nodes while Plane pods are crash-looping (their
PodDisruptionBudgets block eviction), so fix the crash first. When you raise `kubernetes_version`, set a release of the
new version or remove `ami_release_version` (the nodes then get AWS's latest release for that version). If you forget,
the plan fails on `node_group`, before anything changes: a release of the old version would otherwise fail the apply
halfway, after the control plane is upgraded.

Set `addon_versions` together with `kubernetes_version`: the defaults are builds for Kubernetes 1.36, and an add-on left
out or `null` keeps its default. The plan fails on `addon_versions` if `kube_proxy` is a build for another version; check
the others yourself. To list an add-on's versions for a Kubernetes version (`True` marks AWS's default):

```bash
aws eks describe-addon-versions --region <region> --addon-name kube-proxy --kubernetes-version <kubernetes_version> \
  --query 'addons[].addonVersions[].[addonVersion, compatibilities[0].defaultVersion]' --output text
```

## Upgrading PostgreSQL to a new major version

For example 15 to 16: check that Plane supports the new version and that RDS offers the
upgrade (`aws rds describe-db-engine-versions --engine postgres --engine-version <current>`), take a manual snapshot,
then set `postgres = { engine_version = "<new major.minor>", apply_immediately = true }` and apply. The plan adds a
cluster parameter group for the new family (`<name>-pg<major>`), upgrades the cluster in place (minutes of downtime)
and then deletes the old group. Without `apply_immediately`, RDS waits for the maintenance window and the old
group's deletion fails because the cluster still uses it. Minor versions need no flag.
