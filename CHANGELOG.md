# Changelog

## 0.1.0-rc.1 (unreleased)

First release candidate.

### Requirements
- plane-enterprise chart 3.11.3 or later (configurable email Service). The defaults are chart 4.0.0 and Plane v4.2.0.
- Plane AI needs a Plane release that supports it on Amazon OpenSearch Service (its Plane AI keeps Cohere's
  `Authorization` header when OpenSearch reads the key from Secrets Manager). This version of the module refuses
  `enable_components.pi` at plan, with either provider, until that release is out.
- Terraform 1.10 or later and the AWS CLI v2 on `PATH` (Helm gets its EKS token from `aws eks get-token`; the plan
  stops with an error naming it when it's missing).

### Features
- `deployment_mode = "eks"`: VPC with private and public subnets, NAT, S3 gateway endpoint and flow logs.
- EKS cluster with access entries, secrets encryption, control-plane logs, managed add-ons and one managed node group
  (2 nodes, range 2-4; `node_group.ami_release_version` updates node images on purpose, one node at a time).
- RDS PostgreSQL Multi-AZ DB cluster (1 writer + 2 readable standbys) with KMS, TLS, a module-generated password
  (`postgres.password_version` rotates it) and a database log group the module owns (`postgres.log_retention_days`).
- PostgreSQL major version upgrades in one apply (`postgres.engine_version`, `postgres.apply_immediately`).
- ElastiCache Valkey with TLS, an AUTH token and at-rest encryption; a replica in another AZ with automatic failover by
  default (`redis.replicas`).
- Amazon MQ for RabbitMQ (multi-AZ cluster, AMQPS only), S3 uploads bucket (SSE-KMS, versioning, CORS), KMS and
  Secrets Manager.
- Amazon OpenSearch Service on by default (`opensearch.enabled`): private, KMS-encrypted, HTTPS only, keyless access
  from Plane through Pod Identity; the chart's Job creates the search indexes.
- In-cluster add-ons as Helm releases: AWS Load Balancer Controller, External Secrets, Reloader, metrics-server.
- Plane (plane-enterprise chart) with secrets from Secrets Manager through External Secrets and keyless S3 through EKS
  Pod Identity; `plane_values` for extra chart values and the `plane_helm_values` output.
- Plane's background services for paid features on by default; api, worker, web and live run 2 replicas spread across
  nodes, with PodDisruptionBudgets.
- Two edge paths (`ingress.mode`): **automated** (Traefik behind an NLB, Plane's routes, Let's Encrypt or your own
  certificate from Secrets Manager) or **none** (default: bring your own ingress). Traefik drops client-sent
  `CF-Connecting-IP` and `True-Client-IP` headers, and the api trusts forwarded client IPs only from `vpc_cidr`.
- The module configures no DNS: the `dns_records` output lists the records to create.
- Email service on by default with its own internet-facing NLB (ports 25/465/587, sender IP preserved), receiving mail
  for `intake.<domain>`; `email.load_balancer = false` or `email.enabled = false` to change that.
- Plane AI (`enable_components.pi`, `pi`): chat and semantic search with one chat key (OpenAI by default, other
  vendors, or your own OpenAI-compatible model) and Cohere embeddings from Secrets Manager, or keyless on Amazon
  Bedrock through application inference profiles.
- `use_storage_proxy` sends attachments and images through Plane's api instead of direct signed URLs.
- Every Secrets Manager ARN you pass and most other inputs are checked at plan.
- `examples/complete`: one `terraform.tfvars` configures everything; the example declares every module input under the
  same name, and CI checks the names.
