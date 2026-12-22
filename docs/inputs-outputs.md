# Inputs and outputs

Generated with terraform-docs from the module's code.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| terraform | >= 1.10 |
| aws | >= 6.59 |
| helm | >= 3.0 |
| local | >= 2.6 |
| random | >= 3.6 |
| time | >= 0.9 |

## Providers

| Name | Version |
| ---- | ------- |
| aws | >= 6.59 |

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| addons | ./modules/addons | n/a |
| cluster | ./modules/cluster | n/a |
| data | ./modules/data | n/a |
| edge | ./modules/edge | n/a |
| network | ./modules/network | n/a |
| plane | ./modules/plane | n/a |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_availability_zones.available](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones) | data source |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| domain | FQDN Plane is served on. It is also the licence domain and part of the instance identity, so it must never change after install. | `string` | n/a | yes |
| name | Prefix for every resource the module creates. Lowercase letters, digits and hyphens, at most 20 characters. | `string` | n/a | yes |
| acme\_email | Path A (ingress.mode = "automated"), variant A.1: the Let's Encrypt account email. cert-manager issues the web<br/>certificate with HTTP-01 through Traefik: Plane must be public on port 80, and the certificate is issued once your<br/>DNS record for domain points at load\_balancer\_dns\_name. Leave null for your own certificates<br/>(ingress.tls\_certificate\_secret\_arn, variant A.2) or for path B. | `string` | `null` | no |
| acme\_server | ACME directory URL. Use the Let's Encrypt staging URL for tests to avoid rate limits. | `string` | `"https://acme-v02.api.letsencrypt.org/directory"` | no |
| addon\_versions | EKS managed add-on versions. The defaults are builds for Kubernetes 1.36: set them together with kubernetes\_version. An add-on left out or null keeps the default. | <pre>object({<br/>    vpc_cni                = optional(string, "v1.23.2-eksbuild.8")<br/>    coredns                = optional(string, "v1.14.7-eksbuild.22")<br/>    kube_proxy             = optional(string, "v1.36.0-eksbuild.58")<br/>    eks_pod_identity_agent = optional(string, "v1.4.1-eksbuild.3")<br/>    aws_ebs_csi_driver     = optional(string, "v1.67.2-eksbuild.1")<br/>  })</pre> | `{}` | no |
| az\_count | Availability zones to use. The RDS Multi-AZ DB cluster needs at least 3. | `number` | `3` | no |
| bucket\_force\_destroy | Allow terraform destroy to delete the uploads bucket even when it holds objects. | `bool` | `false` | no |
| chart\_name | Chart name in `chart_repository`. | `string` | `"plane-enterprise"` | no |
| chart\_repository | Helm repository of the plane-enterprise chart. Override to use a mirror or private copy of the chart repository. | `string` | `"https://helm.plane.so/"` | no |
| chart\_version | plane-enterprise Helm chart version. Needs 3.11.3 or later (configurable email Service). | `string` | `"4.0.3"` | no |
| cluster\_admin\_principal\_arns | IAM role or user ARNs granted cluster-admin through EKS access entries (not STS assumed-role session ARNs). The identity running Terraform is added automatically: don't list it again. | `list(string)` | `[]` | no |
| cluster\_endpoint\_public\_access\_cidrs | CIDRs allowed to reach the public EKS API endpoint. The private endpoint is always on. Restrict this to your office, VPN or CI ranges. | `list(string)` | <pre>[<br/>  "0.0.0.0/0"<br/>]</pre> | no |
| deployment\_mode | How Plane runs. Only "eks" is supported. | `string` | `"eks"` | no |
| email | Plane's email service (inbound email to work items). On by default with its own internet-facing NLB (ports 25 SMTP,<br/>465 SMTPS, 587 submission), the sender's IP preserved. smtp\_domain is the domain that receives mail (default<br/>"intake.<domain>"): create its MX record pointing at the email\_load\_balancer\_dns\_name output (see dns\_records).<br/>Certificate: your own via certificate\_secret\_arn (a Secrets Manager secret like ingress.tls\_certificate\_secret\_arn),<br/>else the email app's own self-signed certificate (fine for receiving mail). load\_balancer = false keeps the<br/>service running with no load balancer (not reachable from the internet); enabled = false turns the service and<br/>its load balancer off. Needs plane-enterprise chart 3.11.3+. | <pre>object({<br/>    enabled                = optional(bool, true)<br/>    smtp_domain            = optional(string)<br/>    load_balancer          = optional(bool, true)<br/>    certificate_secret_arn = optional(string)<br/>  })</pre> | `{}` | no |
| enable\_components | Optional Plane workloads. pi is Plane AI (off by default); its models are set with the pi input: OpenAI and Cohere API keys from Secrets Manager by default, or Amazon Bedrock (keyless). | <pre>object({<br/>    silo   = optional(bool, true)<br/>    drawio = optional(bool, true)<br/>    pi     = optional(bool, false)<br/>  })</pre> | `{}` | no |
| helm\_timeout | Seconds to wait for the Plane Helm release. A fresh install's migrations take about 20 minutes. | `number` | `3600` | no |
| ingress | How traffic reaches Plane. mode = "automated" (path A): the module installs Traefik behind an NLB, Plane's routes and<br/>the certificates (Let's Encrypt via acme\_email, or your own via tls\_certificate\_secret\_arn). mode = "none" (path B,<br/>default): the module installs no ingress controller or routes; you bring your controller, routes, certificate and<br/>DNS after the apply. The module configures no DNS: the records are yours in both paths (see the dns\_records output).<br/>Path A only: allowed\_cidrs (who can reach Plane), scheme (internet-facing or internal) and<br/>tls\_certificate\_secret\_arn (the full ARN of a Secrets Manager secret in this account and region, with JSON keys<br/>"tls.crt" and "tls.key", full chain, encrypted with the default aws/secretsmanager key or this module's KMS key). | <pre>object({<br/>    mode                       = optional(string, "none")<br/>    allowed_cidrs              = optional(list(string), ["0.0.0.0/0"])<br/>    scheme                     = optional(string, "internet-facing")<br/>    tls_certificate_secret_arn = optional(string)<br/>  })</pre> | `{}` | no |
| kubernetes\_version | EKS Kubernetes version. | `string` | `"1.36"` | no |
| node\_group | The managed node group: starts at desired\_size nodes and can range from min\_size to max\_size (2 to 4 by default).<br/>No node autoscaler in this release, so it stays at desired\_size until scaled by hand (aws eks<br/>update-nodegroup-config --scaling-config desiredSize=N). Terraform sets desired\_size<br/>only at creation and leaves later changes alone. Node images don't change on their own: null ami\_release\_version<br/>keeps the group's current EKS-optimized AL2023 release (AWS's latest when the group is created). Set it to a release<br/>of kubernetes\_version, e.g. "1.36.5-20261119" (see docs/operations.md for how to find the latest release), to update the<br/>nodes, which replaces them one at a time. | <pre>object({<br/>    instance_types      = optional(list(string), ["m7a.xlarge"])<br/>    min_size            = optional(number, 2)<br/>    max_size            = optional(number, 4)<br/>    desired_size        = optional(number, 2)<br/>    disk_size_gb        = optional(number, 50)<br/>    ami_release_version = optional(string)<br/>  })</pre> | `{}` | no |
| opensearch | Amazon OpenSearch Service for Plane's search, on by default: a private domain in the VPC<br/>(HTTPS only, KMS, node-to-node encryption), reached by Plane with its Pod Identity role (SigV4, no passwords). The<br/>chart's Job creates the search indexes after every install and upgrade. enabled = false: Plane runs with search<br/>indexing off. | <pre>object({<br/>    enabled        = optional(bool, true)<br/>    engine_version = optional(string, "OpenSearch_2.19")<br/>    instance_type  = optional(string, "r7g.large.search")<br/>    instance_count = optional(number, 2)<br/>    volume_size_gb = optional(number, 10)<br/>    # Index names are "<index_prefix>_<name>" (default "plane"). Changing it on a running install<br/>    # needs the indexes created again and re-filled (manage_search_index index create + document index).<br/>    index_prefix = optional(string, "plane")<br/>  })</pre> | `{}` | no |
| pi | Plane AI's models, used when enable\_components.pi = true (needs OpenSearch). The module sets up semantic search<br/>(pi creates the embedding model in OpenSearch at startup) and a chat model. provider = "api\_keys" (default): one<br/>chat key and embeddings on Cohere (api\_keys.embedding\_model, cohere/embed-v4.0). api\_keys.chat\_provider picks the<br/>chat key: a vendor ("openai", default; "anthropic", "xai", "baseten" or "meta"; Plane AI offers that vendor's<br/>built-in models) or "custom": your own model on any OpenAI-compatible API (pi's custom LLM). custom requires the<br/>OpenAI Chat Completions API at api\_keys.chat\_base\_url (e.g. https://host/v1 serving /chat/completions, bearer<br/>key) and api\_keys.chat\_model (the model ID it expects); optional chat\_model\_name and chat\_max\_tokens (default<br/>128000). These four are only for custom. Both keys are required, each a Secrets Manager secret in this account<br/>and region (full ARN; encrypted with aws/secretsmanager or this module's KMS key). The Cohere key must be a JSON<br/>field (embedding\_key\_json\_field): Amazon OpenSearch Service reads it from the secret itself, through a role the<br/>module creates. The chat key is plain text, or a JSON field (chat\_key\_json\_field); one JSON secret can hold both.<br/>provider = "bedrock" (alternative): keyless Amazon Bedrock through Plane's Pod Identity role; the module creates<br/>an application inference profile for each model from bedrock.embedding\_model (one of Plane AI's Bedrock embedding<br/>models) and bedrock.chat\_model\_id (an Anthropic Claude cross-Region inference profile ID, global. or a geography<br/>prefix such as us. or eu.; Plane AI calls it with the Anthropic API). The models must be available to the account<br/>in this region (Anthropic: submit the use case form once). Choose the provider and embedding model before the<br/>first install, even if Plane AI is turned on later: Plane's search indexes are created with its dimension, so<br/>changing it afterwards needs Plane's search indexes and Plane AI's indexes recreated. | <pre>object({<br/>    provider = optional(string, "api_keys")<br/>    api_keys = optional(object({<br/>      chat_provider            = optional(string, "openai")<br/>      chat_key_secret_arn      = optional(string)<br/>      chat_key_json_field      = optional(string)<br/>      chat_base_url            = optional(string)<br/>      chat_model               = optional(string)<br/>      chat_model_name          = optional(string)<br/>      chat_max_tokens          = optional(number)<br/>      embedding_model          = optional(string, "cohere/embed-v4.0")<br/>      embedding_key_secret_arn = optional(string)<br/>      embedding_key_json_field = optional(string)<br/>    }), {})<br/>    bedrock = optional(object({<br/>      embedding_model = optional(string, "bedrock/amazon.titan-embed-text-v2")<br/>      chat_model_id   = optional(string, "global.anthropic.claude-sonnet-4-6")<br/>      chat_model_name = optional(string, "Claude (Amazon Bedrock)")<br/>      chat_max_tokens = optional(number, 64000)<br/>    }), {})<br/>  })</pre> | `{}` | no |
| plane\_values | Extra plane-enterprise chart values (YAML string), merged last. Never put secrets here: they end up in Terraform state and the Helm release. | `string` | `""` | no |
| plane\_version | Plane release to install (chart planeVersion). Plane AI (enable\_components.pi, either pi.provider) isn't available in this version of the module, which refuses it at plan with a Plane release tag. Release tags are checked against the minimum versions; other tags aren't checked. | `string` | `"v4.2.1"` | no |
| postgres | RDS PostgreSQL Multi-AZ DB cluster (1 writer + 2 readable standbys). storage\_type: io1<br/>(default), io2 or gp3. iops: io1/io2 default 1000 (1000-256000); gp3 leaves it unset below 400 GiB (a fixed 3000),<br/>12000-64000 from 400 GiB. apply\_immediately: false (default) leaves database changes to the maintenance window;<br/>set it true for a major version upgrade (engine\_version 15.x to 16.x, see docs/operations.md) and any change you want now.<br/>password\_version (default 1): Bump to rotate the database password on the next apply: Plane has a short, planned<br/>interruption while its pods pick up the new password. There is no automatic rotation. log\_retention\_days (default<br/>90, as the EKS control-plane logs): how long CloudWatch Logs keeps the database log, in a log group the module owns. | <pre>object({<br/>    engine_version        = optional(string, "15.19")<br/>    instance_class        = optional(string, "db.m6gd.large")<br/>    allocated_storage_gb  = optional(number, 100)<br/>    storage_type          = optional(string, "io1")<br/>    iops                  = optional(number)<br/>    backup_retention_days = optional(number, 14)<br/>    deletion_protection   = optional(bool, true)<br/>    apply_immediately     = optional(bool, false)<br/>    password_version      = optional(number, 1)<br/>    log_retention_days    = optional(number, 90)<br/>  })</pre> | `{}` | no |
| rabbitmq | Amazon MQ for RabbitMQ. | <pre>object({<br/>    engine_version  = optional(string, "3.13")<br/>    instance_type   = optional(string, "mq.m7g.medium")<br/>    deployment_mode = optional(string, "CLUSTER_MULTI_AZ")<br/>  })</pre> | `{}` | no |
| redis | ElastiCache Valkey with TLS, an AUTH token and at-rest encryption. replicas = 1 (default) adds a replica in another AZ with automatic failover; 0 is a single node. | <pre>object({<br/>    engine_version = optional(string, "8.2")<br/>    node_type      = optional(string, "cache.t3.medium")<br/>    replicas       = optional(number, 1)<br/>  })</pre> | `{}` | no |
| single\_nat\_gateway | One shared NAT gateway (cheaper) instead of one per AZ. | `bool` | `true` | no |
| tags | Tags applied to every AWS resource. | `map(string)` | `{}` | no |
| tls\_secret\_name | Path A: name of the Kubernetes TLS Secret in the plane namespace that Traefik serves. Written by cert-manager (acme\_email) or by External Secrets from ingress.tls\_certificate\_secret\_arn. | `string` | `"plane-tls"` | no |
| use\_storage\_proxy | How browsers reach files in the uploads bucket. false (default): they upload and download directly from the bucket<br/>with signed URLs, and the bucket allows CORS from domain. true: work item attachments, editor images and similar go<br/>through Plane's api (Plane v4.0.1 or later), which reaches the bucket with its own IAM role. This adds load on the<br/>api and is subject to the ingress body limit, so size both for large files. silo, live and pi don't read this<br/>setting, and Plane AI keeps direct signed URLs in both modes, so the bucket keeps its CORS configuration either way. | `bool` | `false` | no |
| vpc\_cidr | CIDR of the VPC the module creates. Must not overlap networks you will peer or VPN with. The default avoids 10.0.0.0/16, the default of most VPC tooling. | `string` | `"10.60.0.0/16"` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| cluster\_certificate\_authority\_data | EKS cluster CA (base64). |
| cluster\_endpoint | EKS API endpoint. |
| cluster\_name | EKS cluster name. |
| configure\_kubectl | Command to point kubectl at the cluster. |
| deployment\_mode | Deployment mode in use. |
| dns\_records | The DNS records to create (the module creates none), with the same keys on every cloud. web: path A only; in path B, point domain at your own ingress load balancer. email\_host is always null on AWS: the MX record (email\_mx) names the email NLB's hostname directly, so no A record is needed. |
| email\_load\_balancer\_dns\_name | Hostname of the email NLB (null without email.load\_balancer). email.smtp\_domain's MX record points here. |
| kms\_key\_arn | KMS key encrypting RDS, ElastiCache, S3 and the secrets. |
| load\_balancer\_dns\_name | Path A: hostname of the Traefik NLB (null in path B). Point domain here with a CNAME (or an alias record in Route 53), never A records to its current IPs: AWS assigns them and they can change. |
| plane\_helm\_values | The plane-enterprise chart values the module generates from the infrastructure (YAML): endpoints, bucket, region, domain, load balancer and Secret names; no secret values. Excludes plane\_values. For support, debugging and reading what was installed. |
| plane\_iam\_role\_arn | IAM role Plane's pods use through EKS Pod Identity. |
| plane\_url | URL Plane is served on. |
| private\_subnet\_ids | Private subnet IDs. |
| rabbitmq\_endpoint | Amazon MQ AMQPS host. |
| rds\_endpoint | RDS cluster writer endpoint. |
| redis\_endpoint | ElastiCache primary endpoint (host:port, TLS). |
| s3\_bucket\_name | Uploads bucket. |
| secret\_arns | Secrets Manager ARNs the deployment uses (ARNs only, never values). |
| vpc\_id | VPC ID. |
<!-- END_TF_DOCS -->
