<p align="center">
  <a href="https://plane.so">
    <img src="https://media.docs.plane.so/logo/plane_github_readme.png" alt="Plane Logo" width="400">
  </a>
</p>

# Plane on AWS

Terraform module that deploys [Plane](https://plane.so) Commercial on AWS with one `terraform apply`: the network, an
EKS cluster, managed data services (RDS for PostgreSQL, ElastiCache, Amazon MQ, OpenSearch, S3) and Plane itself.

## Installation

You need Terraform 1.10 or later, the AWS CLI v2, an administrator role in the AWS account, a domain and a Plane
Commercial licence key.

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "helm" {
  kubernetes = {
    host                   = module.plane.cluster_endpoint
    cluster_ca_certificate = base64decode(module.plane.cluster_certificate_authority_data)
    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args        = ["eks", "get-token", "--cluster-name", module.plane.cluster_name, "--region", "us-east-1"]
    }
  }
}

module "plane" {
  source  = "makeplane/plane/aws"
  version = "1.0.0-rc.1" # a release candidate needs its exact version

  name       = "plane"
  domain     = "plane.example.com"    # can't change after the install
  ingress    = { mode = "automated" } # omit to bring your own ingress
  acme_email = "ops@example.com"      # Let's Encrypt for the web certificate
}
```

Terraform state holds generated passwords and keys, so keep it in a private, encrypted backend. After the apply
(45 to 75 minutes), create the DNS records from the module's `dns_records` output, then open `https://<domain>`.

The [deployment guide](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/deployment-guide.md) covers every
step. This version installs Plane v4.2.1 by default.

## Documentation

| | |
|---|---|
| [Deployment guide](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/deployment-guide.md) | Step-by-step installation, ingress and certificates, DNS, removal, troubleshooting |
| [Architecture](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/architecture.md) | What the module creates and its defaults; search, email and file storage |
| [Operations](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/operations.md) | Scaling, password rotation, node images, PostgreSQL upgrades |
| [Plane AI](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/plane-ai.md) | Models and keys (not available in this version) |
| [Inputs and outputs](https://github.com/makeplane/terraform-aws-plane/blob/main/docs/inputs-outputs.md) | Every setting, with its type and default |
| [Complete example](https://github.com/makeplane/terraform-aws-plane/tree/main/examples/complete) | A ready-to-use configuration with every input |

To use Plane itself, see the [product documentation](https://docs.plane.so/) and
[developer documentation](https://developers.plane.so/).

## Community

Ask questions on the [Forum](https://forum.plane.so), and use
[GitHub issues](https://github.com/makeplane/terraform-aws-plane/issues) for bugs and feature requests in this module.

## Security

Report vulnerabilities privately, not in a public issue: see the
[security policy](https://github.com/makeplane/terraform-aws-plane/blob/main/SECURITY.md).

## Contributing

See [CONTRIBUTING](https://github.com/makeplane/terraform-aws-plane/blob/main/CONTRIBUTING.md).

## License

This project is licensed under the
[GNU Affero General Public License v3.0](https://github.com/makeplane/terraform-aws-plane/blob/main/LICENSE).
