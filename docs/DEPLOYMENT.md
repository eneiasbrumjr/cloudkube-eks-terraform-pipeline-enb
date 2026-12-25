# Deployment Notes

Defaults, network behavior and costs to review before a first apply. Start from the Quick Start in the [README](../README.md#quick-start).

- The root module defaults to Kubernetes `1.36`, reviewed against the AWS support calendar on 2026-10-23. The managed node group explicitly uses `AL2023_x86_64_STANDARD`; select compatible x86_64 instance types. See [COMPATIBILITY.md](COMPATIBILITY.md) for support dates, provider evidence, and existing-cluster migration limits.
- The EKS control plane is attached to private subnets only.
- The managed node group also uses private subnets only.
- Public subnets retain their internet-gateway route and load-balancer discovery tags. No NAT or Elastic IP is created by default.
- Four interface services are provisioned in every private subnet/AZ, plus an S3 gateway endpoint. Use regional private ECR images; public registries and first-time pull-through cache downloads need additional reviewed connectivity.
- To allow a required external HTTPS destination, set both `enable_nat_gateway = true` and explicit `eks_external_https_cidrs`. NAT does not bypass security-group or S3 endpoint policy restrictions.
- `eks_enable_ssm` adds SSM/SSM Messages endpoints and the node IAM attachment. Extra endpoints, private API administration sources, webhook ports and S3 object-read buckets are explicit inputs. See [NETWORK_SECURITY.md](NETWORK_SECURITY.md).
- For production use, prepare remote state and identity first through the reviewed [bootstrap runbook](../bootstrap/README.md) or equivalent existing resources. Then configure the commented backend in `infra/backend.tf`; [REMOTE_STATE.md](REMOTE_STATE.md) covers migration and recovery.
- Review `infra/terraform.tfvars.example` before first apply. The interface-endpoint hourly component alone is approximately USD 58.40 for four services, two AZs and 730 hours if the regional rate is USD 0.01 per endpoint ENI-hour. This excludes EKS, nodes, storage, data processing and other services; see [FINOPS_SECURITY.md](FINOPS_SECURITY.md).
