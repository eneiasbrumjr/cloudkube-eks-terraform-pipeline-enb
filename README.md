# CloudKube EKS Terraform Pipeline

[![Pipeline](https://github.com/eneiasbrumjr/cloudkube-eks-terraform-pipeline-enb/actions/workflows/terraform-eks-pipeline.yml/badge.svg?branch=main)](https://github.com/eneiasbrumjr/cloudkube-eks-terraform-pipeline-enb/actions/workflows/terraform-eks-pipeline.yml)
[![Terraform](https://img.shields.io/badge/Terraform-1.11%2B-623CE4?logo=terraform)](https://developer.hashicorp.com/terraform)
[![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazon-aws)](https://aws.amazon.com/eks/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Terraform configuration for provisioning a baseline AWS EKS environment with a custom VPC, managed node group, core EKS add-ons, IRSA support, VPC Flow Logs, and GitHub Actions automation.

This repository is intended as a credible starting point for an EKS foundation, not a complete platform. It favors readable Terraform, explicit inputs, and practical defaults over large abstractions.

## Architecture

```mermaid
flowchart LR
  subgraph GH["GitHub Actions"]
    CI["Format, validate, mocked tests, Trivy<br/>no AWS credentials"]
    MAN["Manual plan / apply<br/>main branch only"]
  end

  subgraph BOOT["bootstrap/ - operator-run"]
    ROLES["GitHub OIDC provider<br/>separate plan and apply roles"]
    STATE["S3 state bucket<br/>KMS key"]
  end

  subgraph VPC["infra/ - VPC across multiple AZs"]
    subgraph PUB["Public subnets"]
      NAT["NAT gateway<br/>optional, off by default"]
    end
    subgraph PRIV["Private subnets"]
      CP["EKS control plane<br/>private API endpoint"]
      NODES["Managed node group<br/>AL2023, launch template, node SG"]
      VPCE["Interface endpoints<br/>EC2, ECR API, ECR registry, STS"]
    end
    S3GW["S3 gateway endpoint"]
  end

  CWL["CloudWatch Logs<br/>control plane logs, VPC Flow Logs"]

  MAN -->|assumes via OIDC| ROLES
  MAN -->|remote state| STATE
  MAN -->|terraform plan / apply| VPC
  NODES -->|private API| CP
  NODES --> VPCE
  NODES -->|image layers| S3GW
  NODES -.->|explicit HTTPS CIDRs only| NAT
  CP --> CWL
  VPC -.->|flow logs| CWL
```

Nodes and the control plane sit in private subnets and reach AWS services through private endpoints. There is no general internet egress by default. Remote state and the GitHub identities live in a separate Terraform root that an operator applies; the pipeline never applies it.

## Status

| Area | State | Evidence |
| --- | --- | --- |
| Static validation | Passing | `fmt`, `validate`, 32 workload and 26 bootstrap plan tests with mocked providers, 16 offline guard tests. The pipeline reruns them on pull requests that touch Terraform, the scripts or the workflow. |
| Security scan | 0 findings at medium or above | Trivy 0.76.1 on the example inputs. The scan is advisory and covers one static scenario. |
| Live AWS deployment | Not validated | No AWS authentication, plan, apply, bootstrap provisioning or state migration has been run. |
| Runtime behavior | Not validated | Node bootstrap, add-on operation, security-group attachments and private-endpoint connectivity are unproven. |

Results were recorded on 2026-10-23. See [TEST_RESULTS.md](docs/TEST_RESULTS.md) for commands and limits, and [PROJECT_STATUS.md](docs/PROJECT_STATUS.md) for the backlog.

## What This Repository Includes

- Custom VPC with public and private subnets across multiple availability zones
- Internet gateway, optional NAT gateways, and subnet tags for Kubernetes load balancers
- EKS cluster with a managed node group in private subnets, using an explicit launch template and node security group
- Private EC2, ECR API, ECR registry and STS endpoints, plus an S3 gateway endpoint for image layers
- Configurable control plane logging
- Optional EKS secrets encryption with AWS KMS
- IAM OIDC provider and IRSA for the installed EBS CSI controller
- Managed EKS add-ons:
  `vpc-cni`, `kube-proxy`, `coredns`, `aws-ebs-csi-driver`
- VPC Flow Logs to CloudWatch Logs
- Separate operator-run bootstrap for S3 remote state, its KMS key, and GitHub OIDC plan/apply roles
- GitHub Actions workflow for `fmt`, `validate`, tests with mocked providers, Trivy reports, manual plan/apply, and generated documentation
- Pre-commit, TFLint, and terraform-docs configuration for contributor workflows

## What It Does Not Include

- Automatic bootstrap execution, state migration, or account-specific EKS deployment policies
- Workload add-ons such as AWS Load Balancer Controller, Cluster Autoscaler, ExternalDNS, or Metrics Server
- Helm releases, Argo CD, Flux, or application deployment manifests
- Opinionated RBAC, Pod Security Standards, network policies, or admission controllers
- GitHub environment protections or account settings configured on the user's behalf
- Cost automation such as scheduled scale-down or autoscaler policies beyond managed node group scaling

## Security Posture

Main controls implemented in code:

- Worker nodes run in private subnets
- Kubernetes API access is private by default; public access requires explicit, restricted IPv4 CIDRs
- IRSA supplies the EBS CSI controller role; node metadata requires IMDSv2 with hop limit 1
- The launch template attaches only the custom node security group and encrypts the gp3 root volume
- Node egress permits the private API, explicit AWS endpoints, the regional S3 prefix list, and internal node/pod traffic; external HTTPS destinations are an empty opt-in list

Main limitations:

- Administration of the private API requires VPC-connected routing, DNS, authorized Kubernetes credentials, and security-group rules allowing HTTPS from the administration host or network. This repository does not provision that access path.
- The custom network ACL is permissive and should not be treated as a hardened network boundary.
- Backend blocks remain commented. The separate `bootstrap/` root defines backing resources and identity controls, but an operator must review, provision and migrate state before use. Its roles have backend access only until resource API policies are deliberately supplied.

The complete list of controls and limitations is in [SECURITY_POSTURE.md](docs/SECURITY_POSTURE.md).

## Terraform Layout

`infra/` defines the workload. [`bootstrap/`](bootstrap/README.md) has its own provider lockfile, tests and state; its bucket/key and identity resources are administered separately from the EKS workflow.

```text
.
├── .github/workflows/terraform-eks-pipeline.yml
├── bootstrap
│   ├── identity.tf
│   ├── state.tf
│   └── tests
├── docs
├── infra
│   ├── backend.tf
│   ├── main.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── terraform.tfvars.example
│   ├── tests
│   ├── variables.tf
│   └── modules
│       ├── eks
│       └── vpc
├── scripts
│   ├── check-cloud-config.py
│   ├── scan-terraform.sh
│   └── tests
├── .pre-commit-config.yaml
├── .terraform-docs.yml
├── .tflint.hcl
└── README.md
```

## Prerequisites

- Terraform `>= 1.11, < 2.0` (`1.12.2` is used in CI)
- AWS CLI v2
- AWS credentials with permission to manage VPC, IAM, CloudWatch, KMS, and EKS resources
- Optional:
  `kubectl`, `pre-commit >= 4.4.0`, `tflint`, `Trivy 0.76.1`, `terraform-docs`

## Quick Start

These defaults target a new cluster. Review the [compatibility and migration notes](docs/COMPATIBILITY.md) before changing an existing environment: replacement nodes need temporary communication with the old group, and private endpoint DNS changes can affect other VPC clients. Configure remote state and an administration access path before applying. Review [network behavior and costs](docs/NETWORK_SECURITY.md): the default has no general internet egress, and private endpoints incur hourly charges.

```bash
git clone https://github.com/eneiasbrumjr/cloudkube-eks-terraform-pipeline-enb.git
cd cloudkube-eks-terraform-pipeline-enb/infra
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
terraform apply
```

After apply, run these commands from a host with access to the private endpoint:

```bash
aws eks update-kubeconfig --region us-east-1 --name cloudkube-eks-dev
kubectl get nodes
```

`update-kubeconfig` configures credentials and the endpoint address; it does not create network connectivity. For an intentional public-access setup, set `cluster_endpoint_public_access = true` and supply your real trusted IPv4 egress CIDRs in `cluster_endpoint_public_access_cidrs`. Keep private access enabled so nodes can use the private API. An example documentation address such as `203.0.113.10/32` must be replaced before use. See the [AWS endpoint access requirements](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html).

Read the [deployment notes](docs/DEPLOYMENT.md) before a first apply. They cover the Kubernetes version, endpoint and NAT behavior, remote state and the hourly cost of the private endpoints.

## CI/CD

The workflow checks both Terraform roots without AWS credentials. Manual cloud operations remain limited to `infra/`; the bootstrap is never automatically applied.

| Trigger | Behavior |
| --- | --- |
| Pull request targeting `main`, or push to `main`, matching the workflow path filters | Format/init/validate/mock tests for `infra` and `bootstrap`, cloud-guard tests, combined advisory security report, and separate documentation artifacts |
| Manual run with `operation: validate` (default) | The same checks, without cloud authentication |
| Manual run on `main` with `operation: plan` | Checks, AWS authentication, remote-state verification, and Terraform plan |
| Manual run on `main` with `operation: apply` | Checks, AWS authentication, remote-state verification, plan, and apply through the `production` environment |

A push or pull request never starts a cloud plan or apply. Test runs explicitly use `command = plan` with mocked AWS and TLS providers; they evaluate configuration without querying an AWS account. Format failures, initialization errors, validation errors, failed tests, and cloud plan errors fail their jobs.

Scan reports, generated documentation, the manual plan/apply procedure and the required OIDC variables are described in [PIPELINE.md](docs/PIPELINE.md).

## Contributing

Local setup and the checks to run before a pull request are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Included vs. Claimed Features

This repository intentionally does not claim the following as fully implemented:

- "Enterprise-grade" or "production-ready" as a blanket guarantee
- Full AWS Well-Architected alignment
- Comprehensive observability
- Comprehensive security controls
- Self-managing remote state
- Cost optimization automation

What it does provide is a solid, reviewable EKS infrastructure baseline that can be extended for a real platform.

## Documentation

| Document | What it covers |
| --- | --- |
| [SECURITY_POSTURE.md](docs/SECURITY_POSTURE.md) | Controls implemented in code and their known limitations |
| [NETWORK_SECURITY.md](docs/NETWORK_SECURITY.md) | Traffic paths, security-group ownership and migration of an existing cluster |
| [SECURITY_AUDIT.md](docs/SECURITY_AUDIT.md) | Review of the Trivy baseline, node-network hardening and the bootstrap |
| [FINOPS_SECURITY.md](docs/FINOPS_SECURITY.md) | Cost and security trade-offs of private endpoints versus NAT |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Defaults and costs to review before a first apply |
| [PIPELINE.md](docs/PIPELINE.md) | Pipeline triggers, reports and manual cloud operations |
| [OIDC.md](docs/OIDC.md) | GitHub Actions variables and OIDC trust conditions |
| [REMOTE_STATE.md](docs/REMOTE_STATE.md) | Operator runbook for remote state, migration and recovery |
| [Bootstrap runbook](bootstrap/README.md) | State bucket, KMS key and GitHub plan/apply roles |
| [COMPATIBILITY.md](docs/COMPATIBILITY.md) | Kubernetes and EKS version baseline and support dates |
| [TEST_RESULTS.md](docs/TEST_RESULTS.md) | Checks that were run, their results and their limits |
| [PROJECT_STATUS.md](docs/PROJECT_STATUS.md) | Current status and prioritized backlog |
| [IMPROVEMENTS.md](docs/IMPROVEMENTS.md) | Changes applied during the repository review |
| [ARCHITECTURE_IMPROVEMENTS.md](docs/ARCHITECTURE_IMPROVEMENTS.md) | Earlier audit with five proposed architectural improvements |
| [CHANGELOG.md](CHANGELOG.md) | Change history |

## License

MIT. See [LICENSE](LICENSE).

## Terraform Documentation

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->
